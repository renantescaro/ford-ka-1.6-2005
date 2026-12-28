# Especificação: aplicação do servidor (`kapreta-api`)

Versão 1.7, 28/12/2026. Par deste documento: `ESPECIFICACAO_RASPBERRY.md`.

## 1. Objetivo

Receber com segurança os logs do Ford Ka, guardar o original, transformar em medições organizadas no MariaDB/MySQL e permitir consulta por viagem.

### Princípios

1. **O arquivo bruto é a verdade.** O banco pode ser refeito a partir dele a qualquer momento.
2. **Repetir uma requisição nunca duplica nem estraga dados.**
3. **Receber é rápido, processar é depois.** A API guarda e confirma; outro processo decodifica.
4. **Só confirmar o que já está gravado em disco e no banco.**

## 2. Ambiente

| Item | Definição |
|---|---|
| Hospedagem | Servidor próprio, Linux, Docker, Portainer |
| Entrada | Domínio próprio, por Cloudflare Tunnel, sem porta aberta |
| Linguagem | Python 3.13 |
| API | FastAPI com Uvicorn |
| Banco | MariaDB 10.6+ ou MySQL 8+, já existente em contêiner, usado também por outras aplicações |
| Acesso ao banco | SQLAlchemy 2 com PyMySQL, migrações com Alembic |
| Arquivos brutos | Volume Docker |

```
Raspberry ──HTTPS──> Cloudflare ──> Tunnel (cloudflared) ──> api ──> volume bruto
                                                                  │          │
                                                                  v          v
                                                               MariaDB <── worker
```

### Repositório (separado do repositório do carro)

```
kapreta-api/
├── README.md
├── docker-compose.yml
├── Dockerfile
├── requirements.txt        # versões fixas
├── alembic.ini
├── migrations/
├── app/
│   ├── main.py             # rotas
│   ├── config.py           # variáveis de ambiente
│   ├── seguranca.py        # tokens
│   ├── db.py
│   ├── modelos.py
│   ├── armazenamento.py    # gravação atômica do bruto
│   ├── consultas.py
│   ├── panel/              # painel do navegador, em /panel
│   ├── worker.py
│   ├── ftcan.py            # decodificador, sem dependência do resto
│   └── cli.py
└── tests/
```

## 3. Stack do Portainer

Criar a Stack pela opção **Repository**, apontando para o repositório `kapreta-api`. Se ele for privado, informar um token do GitHub com acesso só de leitura. Docker comum, não Swarm.

A imagem vem pronta do GHCR (`ghcr.io/renantescaro/kapreta-api`). O GitHub Actions a publica depois de cada merge na `main`, se os testes passarem, com as tags `latest` e o hash do commit. O Portainer não constrói nada: atualizar a Stack baixa a `latest`. O pacote precisa ser público no GitHub; se for privado, cadastrar o GHCR em **Registries**, no Portainer, com um token só de leitura (`read:packages`).

```yaml
# Stack kapreta-api (Portainer, Docker standalone)

x-app: &app
  image: ${IMAGEM:-ghcr.io/renantescaro/kapreta-api:latest}
  pull_policy: always
  restart: unless-stopped
  init: true
  security_opt:
    - no-new-privileges:true
  cap_drop:
    - ALL
  networks:
    - apps-network
  volumes:
    - dados_brutos:/dados
  environment: &env
    DB_HOST: ${DB_HOST:?informe o host do banco}
    DB_PORT: ${DB_PORT:-3306}
    DB_NAME: ${DB_NAME:-kapreta}
    DB_USER: ${DB_USER:-kapreta_api}
    DB_PASSWORD: ${DB_PASSWORD:?informe a senha do banco}
    DEVICE_TOKEN_SHA256: ${DEVICE_TOKEN_SHA256:?informe o hash do token do Pi}
    READ_TOKEN_SHA256: ${READ_TOKEN_SHA256:?informe o hash do token de leitura}
    MAX_SEGMENT_MB: ${MAX_SEGMENT_MB:-20}
    SAMPLE_MS: ${SAMPLE_MS:-50}
    LOG_LEVEL: ${LOG_LEVEL:-INFO}
    TZ: ${TZ:-America/Sao_Paulo}
  logging:
    driver: json-file
    options:
      max-size: "10m"
      max-file: "3"

# Nomes completos porque a rede é dividida: um serviço chamado só "api" receberia
# chamadas destinadas à "api" de outra Stack.
services:
  kapreta-api:
    <<: *app
    command: ["sh", "-c", "alembic upgrade head && exec uvicorn app.main:app --host 0.0.0.0 --port 8000 --no-server-header"]
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request as u; u.urlopen('http://127.0.0.1:8000/saude', timeout=3)"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 40s

  kapreta-worker:
    <<: *app
    command: ["python", "-m", "app.worker"]
    depends_on:
      kapreta-api:
        condition: service_healthy

networks:
  apps-network:
    external: true

volumes:
  dados_brutos:
    name: kapreta_dados_brutos
```

### Rede

- `apps-network`: rede Docker que já existe no servidor. O contêiner do banco e o `cloudflared` precisam estar nela. A Stack só entra; não muda nada no banco nem nas outras aplicações.
- Nenhuma porta é publicada no servidor. De fora, a API só é alcançada pelo Tunnel.
- Os serviços se chamam `kapreta-api` e `kapreta-worker` porque o Docker registra o nome do serviço na rede. Um serviço chamado só `api` receberia chamadas destinadas à `api` de outra Stack.

Conferir quem está na rede:

```bash
docker ps --filter network=apps-network --format '{{.Names}}\t{{.Image}}'
```

**Se o `cloudflared` está instalado direto no servidor, fora do Docker:** publicar `127.0.0.1:8091:8000` na `kapreta-api` e apontar o Tunnel para `http://localhost:8091`.

### Dockerfile

```dockerfile
FROM python:3.13-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /srv
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
RUN useradd --uid 10001 --no-create-home kapreta \
    && mkdir -p /dados && chown kapreta:kapreta /dados
USER kapreta
EXPOSE 8000
```

## 4. Variáveis de ambiente

### Obrigatórias

| Variável | O que colocar |
|---|---|
| `DB_HOST` | Nome do contêiner do banco, o mesmo que as outras aplicações usam |
| `DB_PASSWORD` | Senha do usuário `kapreta_api` |
| `DEVICE_TOKEN_SHA256` | Hash do token do Raspberry |
| `READ_TOKEN_SHA256` | Hash do token de leitura |

### Opcionais

| Variável | Padrão | Função |
|---|---|---|
| `DB_PORT` | `3306` | Porta **interna** do contêiner, não a publicada no servidor |
| `DB_NAME` | `kapreta` | Nome do banco |
| `DB_USER` | `kapreta_api` | Usuário do banco |
| `MAX_SEGMENT_MB` | `20` | Tamanho máximo de um segmento |
| `SAMPLE_MS` | `50` | Intervalo das amostras no banco (50 ms = 20 por segundo) |
| `LOG_LEVEL` | `INFO` | Nível de log |
| `IMAGEM` | `ghcr.io/renantescaro/kapreta-api:latest` | Imagem usada. Trocar a tag pelo hash de um commit volta para aquela versão |
| `TZ` | `America/Sao_Paulo` | Fuso dos logs. O banco usa sempre UTC |
| `PASTA_DADOS` | `/dados` | Pasta dos arquivos brutos. Só para rodar fora do Docker; não entra na Stack |

### Gerar tokens e senha

```bash
# rode uma vez para cada token
TOKEN=$(openssl rand -hex 32)
echo "Token (guarde):       $TOKEN"
echo "Hash (Portainer):     $(printf %s "$TOKEN" | sha256sum | cut -d' ' -f1)"

# senha do banco
openssl rand -hex 24
```

O token do Pi vai para `/etc/kapreta/token`, no Raspberry. No Portainer entra **só o hash**. `DEVICE_TOKEN_SHA256` aceita dois hashes separados por vírgula, para trocar o token sem parar.

### Preparar o banco

```sql
CREATE DATABASE kapreta CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'kapreta_api'@'%' IDENTIFIED BY 'SENHA_GERADA';
GRANT ALL PRIVILEGES ON kapreta.* TO 'kapreta_api'@'%';
```

O acesso fica restrito a esse banco, separado das outras aplicações. Não usar o usuário `root` nem o usuário de outra aplicação.

## 5. Cloudflare

1. No Tunnel existente, adicionar um *public hostname*: `kapreta.seudominio.com`, tipo **HTTP**, endereço `kapreta-api:8000`. O registro DNS é criado junto.
2. O trecho do Raspberry ao Cloudflare usa HTTPS, e o do Cloudflare ao servidor vai criptografado dentro do Tunnel. O HTTP só existe entre contêineres, dentro do servidor.
3. Ligar **Always Use HTTPS** no domínio.
4. Regra de cache: **Bypass** para todo o hostname.
5. O Raspberry não é um navegador. Desafios (Bot Fight Mode, "Under Attack") bloqueiam o envio com 403. Criar exceção para esse hostname; se o plano não permitir exceção ao Bot Fight Mode, desligá-lo.
6. O corpo da requisição é limitado a 100 MB nos planos Free e Pro. Cada segmento tem 60 segundos e fica muito abaixo disso.
7. O Cloudflare encerra a conexão se o servidor demorar cerca de 2 minutos para responder. Por isso o processamento fica fora da requisição.
8. Camada extra, opcional: Cloudflare Access com *service token*. Não usar login por navegador nesse hostname, porque o Pi não consegue passar por ele.

Teste, depois da Stack no ar: `curl https://kapreta.seudominio.com/saude`

## 6. Protocolo FTCAN 2.0

CAN 2.0B, identificador de 29 bits, 1 Mbps, valores em **big-endian**.

### 6.1 Identificador

```
produto  = id >> 14            # 15 bits
campo    = (id >> 11) & 0x07   # 3 bits
mensagem = id & 0x7FF          # 11 bits
```

| Produto | Faixa |
|---|---|
| WB-O2 Nano | `0x4800` a `0x481F` |
| ECU FT500 | `0x5000` a `0x501F` |
| ECU FT600 (a FT450 usa os mesmos IDs nos pacotes simplificados) | `0x5020` a `0x503F` |

### 6.2 Pacotes simplificados da ECU

Quatro valores de 16 bits por quadro, **na ordem abaixo**. O PDF do protocolo lista os campos, mas o texto não traz a posição dos bytes: confirmar com dados reais antes de confiar (seção 14).

| ID | Valor 1 | Valor 2 | Valor 3 | Valor 4 |
|---|---|---|---|---|
| `0x14080600` | TPS | MAP | Temp. do ar | Temp. do motor |
| `0x14080601` | Pressão de óleo | Pressão de combustível | Pressão de água | Marcha |
| `0x14080602` | Lambda do escape | RPM | Temp. do óleo | Pit limit |
| `0x14080603` | Roda DD | Roda DE | Roda TD | Roda TE |
| `0x14080604` | Slip | Retardo | Corte | Direção (heading) |
| `0x14080605` | Amortecedor DD | Amortecedor DE | Amortecedor TD | Amortecedor TE |
| `0x14080606` | G longitudinal | G lateral | Yaw frontal | Yaw lateral |
| `0x14080607` | Correção de lambda | Vazão | Tempos de injeção | ver nota |
| `0x14080608` | Temp. do óleo | Temp. do câmbio | Consumo | Pressão de freio |

Nota: a documentação lista **cinco** campos para `0x14080607`, que não cabem em 8 bytes como quatro valores. Guardar só no bruto até confirmar o formato.

### 6.3 Pacotes padrão (campo 2)

Mensagens em tempo real: `0x0FF` (crítica), `0x1FF` (alta), `0x2FF` (média), `0x3FF` (baixa).

- **Primeiro byte `0xFF`:** pacote único, até 7 bytes de conteúdo.
- **Primeiro byte `0x00`:** início de pacote segmentado. Seguem 2 bytes com o tamanho total e o começo do conteúdo. Os próximos quadros têm primeiro byte `0x01`, `0x02` e assim por diante.
- **Conteúdo:** sequência de medidas de 4 bytes: `MeasureID` (2 bytes) e valor (2 bytes, com sinal).
- `DataID = MeasureID >> 1`. Bit 0 em `0` é valor; em `1` é status, e não entra nas medições.
- Remontar por ID de origem. Segmento fora de ordem descarta o pacote e soma no contador de erros.
- Um pacote pode continuar no arquivo seguinte. Aceitar a perda dessa única medida na virada.

### 6.4 Medidas

| DataID | Sinal | Unidade | Multiplicador |
|---|---|---|---|
| `0x0001` | TPS | % | 0,1 |
| `0x0002` | MAP | bar | 0,001 |
| `0x0003` | Temp. do ar | °C | 0,1 |
| `0x0004` | Temp. do motor | °C | 0,1 |
| `0x0005` a `0x0007` | Pressão de óleo, combustível, água | bar | 0,001 |
| `0x0009` | Tensão da bateria | V | 0,01 |
| `0x0011` | Marcha | ver protocolo | |
| `0x0012` a `0x0027` | Lambda (desabilitada, cilindros 1 a 18, bancos, escape) | λ | 0,001 |
| `0x0028` a `0x003D` | EGT, na mesma ordem | °C | 0,1 |
| `0x0042` | RPM | rpm | 1 |
| `0x0043`, `0x0044` | Tempo de injeção, bancos A e B | ms | 0,01 |
| `0x0045`, `0x0046` | Abertura dos bicos (duty), bancos A e B | % | 0,1 |
| `0x0047` | Avanço de ignição | graus | 0,1 |
| `0x004E` | Corte | % | 1 |

DataID desconhecido não é erro: vai para `amostra_extra` com o valor inteiro e entra no catálogo como não identificado, com o nome `data_id_XXXX`.

Sinal com multiplicador ainda não confirmado (seção 14) é gravado como veio, com a unidade `bruto`. A temperatura do câmbio usa 0,1, como as outras temperaturas, até ser confirmada.

### 6.5 Vetores de teste

| Quadro | Resultado esperado |
|---|---|
| `14080600#01C5073A01810399` | TPS 45,3 %; MAP 1,850 bar; ar 38,5 °C; motor 92,1 °C |
| `14080602#0352189C03840000` | Lambda 0,850; RPM 6300; óleo 90,0 °C; pit limit 0 |
| `120011FF#FF004E0352` | Nano, DataID `0x0027`, lambda 0,850 |

## 7. API

Base: `https://kapreta.seudominio.com`. Respostas em JSON. Datas em ISO 8601 UTC. Documentação automática (`/docs`) desligada em produção.

### 7.1 Autenticação

`Authorization: Bearer <token>` em tudo, menos `/saude` e o painel (seção 7.5).

- Calcular SHA-256 do token recebido e comparar com `hmac.compare_digest`.
- Token do **dispositivo**: só escreve. Token de **leitura**: só lê. `/v1/ping` aceita os dois.
- Falha: 401, sem dizer o motivo. Token certo na rota errada: 403.
- Limitar tentativas erradas por IP: 10 por minuto, depois 429. O IP real vem em `CF-Connecting-IP`, confiável aqui porque a API só recebe pelo Tunnel.
- Nunca registrar o cabeçalho `Authorization`.

### 7.2 Rotas do Raspberry

| Método e rota | Função |
|---|---|
| `GET /saude` | Processo e banco respondem. Sem token, sem detalhes |
| `GET /v1/ping` | Valida o token: `{"ok":true,"hora":"..."}` |
| `PUT /v1/viagens/{uuid}` | Cria ou atualiza a viagem |
| `PUT /v1/viagens/{uuid}/segmentos/{numero}` | Recebe o arquivo |
| `POST /v1/eventos` | Recebe até 500 eventos |

**`PUT /v1/viagens/{uuid}`**

```json
{
  "boot_id": "b1f0...",
  "mono_ini_ms": 21500,
  "mono_fim_ms": 1821500,
  "estado": "encerrada",
  "motivo_fim": "chave",
  "versao_app": "1.0.0",
  "meta_versao": 3,
  "segmentos": [0, 1, 2, 3],
  "ancoras": [
    {"mono_ms": 20000, "utc": "2026-12-28T15:00:00.000Z", "fonte": "rtc"},
    {"mono_ms": 1790000, "utc": "2026-12-28T15:29:31.250Z", "fonte": "ntp"}
  ]
}
```

Resposta 200:

```json
{"uuid": "...", "recebidos": 4, "faltando": []}
```

- `meta_versao` menor que a gravada: ignorar os dados e responder com o estado atual.
- `faltando`: números que o Pi listou e o servidor não tem.
- Hora de início: melhor âncora (`ntp`, depois `rtc`, depois `sistema`; entre iguais, a mais recente), com `inicio_utc = ancora.utc - (ancora.mono - mono_ini)`. Atualizar também `hora_confiavel`, que só é verdadeira quando a melhor âncora é `ntp`. Com `rtc` ou `sistema`, a hora aparece, mas como não confiável.
- `boot_id` e `mono_ini_ms` não mudam depois que a viagem existe, porque todas as medições contam a partir do início. Se vierem diferentes: 409 `viagem_diferente`, sem alterar nada.

**`PUT /v1/viagens/{uuid}/segmentos/{numero}`**

Cabeçalhos `X-Conteudo-SHA256`, `X-Mono-Ini-Ms`, `X-Mono-Fim-Ms`, `X-Quadros`, `X-Perdidos`, `X-Erros`, `X-Recuperado`. Corpo: arquivo `.log.gz`. Todos os cabeçalhos são obrigatórios. `X-Recuperado` aceita `0`/`1` ou `true`/`false`.

Passos, nesta ordem:

1. Viagem precisa existir: senão, 404.
2. Já existe com o mesmo hash: 200, sem regravar. Com hash diferente: 409.
3. Receber em partes para arquivo temporário no mesmo volume, calculando o hash. Passou de `MAX_SEGMENT_MB`: 413.
4. Hash não confere: apagar o temporário e responder 422.
5. `fsync` do arquivo, renomear, `fsync` da pasta.
6. Inserir no banco com estado `recebido` e fazer commit.
7. Responder 201: `{"numero": 12, "sha256": "...", "bytes": 812345}`.

Se cair entre os passos 5 e 6, o arquivo fica sem registro; o Pi reenvia e o passo 5 o substitui.

**`POST /v1/eventos`**

```json
{"eventos": [{"uuid":"...","viagem":"...","boot_id":"...","mono_ms":90500,"tipo":"marcacao","detalhe":null}]}
```

Resposta: `{"confirmados": ["uuid", "..."]}`. UUID repetido conta como confirmado. Evento de viagem que o servidor não conhece fica fora de `confirmados`, sem derrubar os outros: o Pi guarda e manda de novo depois de enviar a viagem.

### 7.3 Rotas de leitura

| Rota | Função |
|---|---|
| `GET /v1/viagens?de=&ate=&pagina=` | Lista com duração, RPM máximo, MAP máximo, lambda, temperatura máxima |
| `GET /v1/viagens/{uuid}` | Detalhes, segmentos, qualidade dos dados |
| `GET /v1/viagens/{uuid}/resumo?sinais=rpm,map` | Mínimo, máximo e média por segundo |
| `GET /v1/viagens/{uuid}/amostras?sinais=&de_ms=&ate_ms=` | Amostras, até 50.000 linhas por resposta |
| `GET /v1/viagens/{uuid}/eventos` | Marcações e erros |
| `GET /v1/viagens/{uuid}/exportar.csv?sinais=` | CSV em streaming |
| `GET /v1/viagens/{uuid}/bruto.zip` | Arquivos originais |
| `GET /v1/sinais` | Catálogo com unidade e descrição |

- `de` e `ate`: data (`2026-12-28`) ou data e hora ISO 8601, em UTC se não disser o fuso. Só a data em `ate` inclui o dia inteiro. Viagem sem hora de início entra pela data de recebimento. São 50 viagens por página, da mais nova para a mais antiga.
- `resumo` e `amostras` respondem em tabela: `{"uuid":"...","colunas":["t_ms","rpm"],"linhas":[[0,900],[50,910]]}`. No `resumo`, a primeira coluna é `segundo` e cada sinal vira `_min`, `_max` e `_media`.
- `amostras` traz também `continua_em_ms`: o próximo `de_ms`, ou `null` se acabou. `ate_ms` não é incluído.
- Sem `sinais`, vêm todos os que têm coluna em `amostra`. Os outros precisam ser pedidos pelo nome e só têm valor nos instantes em que mudaram. Linha sem nenhum dos sinais pedidos não aparece.
- `exportar.csv` traz as amostras do banco. A resolução total sai pela linha de comando (seção 11).

Os nomes em `sinais` são comparados com o catálogo antes de montar a consulta. Nunca colocar texto recebido dentro do SQL.

### 7.4 Formato de erro

```json
{"erro": "hash_invalido", "mensagem": "O conteúdo não confere com X-Conteudo-SHA256."}
```

### 7.5 Painel

Interface para o navegador, no computador e no celular. Todas as telas ficam em `/panel`, e só leem.

| Rota | Função |
|---|---|
| `/panel/login` | Entrada, com o token de leitura |
| `/panel` | Lista de viagens, com filtro por período |
| `/panel/viagens/{uuid}` | Gráficos, valores, marcações e exportação |
| `/panel/viagens/{uuid}/exportar.csv?sinais=&formato=` | CSV. `formato`: `padrao` ou `excel` (ponto e vírgula e vírgula decimal) |
| `/panel/viagens/{uuid}/bruto.zip` | Arquivos originais |
| `/panel/api/...` | Consultas usadas pelas telas |

- Sem sessão, qualquer tela de `/panel` leva ao login, e `/panel/api` responde 401. Só o login e `/panel/estatico` abrem sem sessão.
- Sessão de 30 dias em cookie `HttpOnly`, `Secure` e `SameSite=Lax`, que só vale em `/panel`. O token não abre o painel direto, e o cookie não abre `/v1`.
- O cookie é assinado com um segredo criado em `/dados/panel.chave`, junto com o hash do token de leitura. Quem só conhece o hash não forja uma sessão, e trocar o token encerra todas. **Sair** apaga o cookie daquele navegador.
- As tentativas erradas do login contam no mesmo limite da seção 7.1.
- Pedido que chegou ao Cloudflare por HTTP é levado para HTTPS, para o token nunca ser digitado sem criptografia.
- Gráfico: `/panel/api/viagens/{uuid}/grafico?sinais=&de_ms=&ate_ms=&pontos=` devolve o mínimo e o máximo de cada trecho, para um pico curto não sumir. Trecho de 1 segundo ou mais sai de `resumo_segundo`; menor, de `amostra`. Sinal sem coluna própria tem detalhe de 1 segundo. Trecho sem dado é `null`, e a linha é interrompida.
- Viagem com `versao_app` terminada em `-simulado` aparece marcada como simulada.

## 8. Arquivos brutos

`/dados/<ano>/<uuid-da-viagem>/<numero-6-digitos>.log.gz`

- Ano da **data de recebimento**, porque a hora da viagem pode ser corrigida depois. O caminho fica gravado no banco.
- O nome é montado só com UUID validado e número inteiro, nunca com texto livre.
- A API nunca apaga arquivos brutos.

## 9. Banco de dados

Os nomes de coluna são os nomes dos sinais na API.

```sql
CREATE TABLE viagem (
  id               BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  uuid             CHAR(36) CHARACTER SET ascii NOT NULL,
  boot_id          CHAR(36) CHARACTER SET ascii NOT NULL,
  inicio_utc       DATETIME(3) NULL,
  hora_confiavel   BOOLEAN NOT NULL DEFAULT FALSE,
  duracao_ms       BIGINT UNSIGNED NULL,
  mono_ini_ms      BIGINT UNSIGNED NOT NULL,
  mono_fim_ms      BIGINT UNSIGNED NULL,
  estado           ENUM('aberta','encerrada') NOT NULL,
  motivo_fim       VARCHAR(40) NULL,
  versao_app       VARCHAR(20) NOT NULL,
  meta_versao      INT UNSIGNED NOT NULL,
  observacao       TEXT NULL,
  criada_em        DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  UNIQUE KEY uq_viagem_uuid (uuid),
  KEY ix_viagem_inicio (inicio_utc)
) ENGINE=InnoDB;

CREATE TABLE ancora (
  viagem_id        BIGINT UNSIGNED NOT NULL,
  mono_ms          BIGINT UNSIGNED NOT NULL,
  utc              DATETIME(3) NOT NULL,
  fonte            ENUM('ntp','rtc','sistema') NOT NULL,
  PRIMARY KEY (viagem_id, mono_ms),
  CONSTRAINT fk_ancora_viagem FOREIGN KEY (viagem_id) REFERENCES viagem (id)
) ENGINE=InnoDB;

CREATE TABLE segmento (
  id               BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  viagem_id        BIGINT UNSIGNED NOT NULL,
  numero           INT UNSIGNED NOT NULL,
  mono_ini_ms      BIGINT UNSIGNED NOT NULL,
  mono_fim_ms      BIGINT UNSIGNED NOT NULL,
  quadros          INT UNSIGNED NOT NULL,
  perdidos         INT UNSIGNED NOT NULL DEFAULT 0,
  erros            INT UNSIGNED NOT NULL DEFAULT 0,
  recuperado       BOOLEAN NOT NULL DEFAULT FALSE,
  arquivo          VARCHAR(255) NOT NULL,
  bytes            INT UNSIGNED NOT NULL,
  sha256           CHAR(64) CHARACTER SET ascii NOT NULL,
  estado           ENUM('recebido','processando','processado','erro') NOT NULL DEFAULT 'recebido',
  versao_decoder   INT UNSIGNED NULL,
  tentativas       INT UNSIGNED NOT NULL DEFAULT 0,
  ultimo_erro      TEXT NULL,
  recebido_em      DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  processando_em   DATETIME(3) NULL,
  processado_em    DATETIME(3) NULL,
  linhas_invalidas INT UNSIGNED NULL,      -- NULL: ainda não contado pelo worker
  pacotes_invalidos INT UNSIGNED NULL,
  UNIQUE KEY uq_segmento (viagem_id, numero),
  KEY ix_segmento_estado (estado, id),
  CONSTRAINT fk_segmento_viagem FOREIGN KEY (viagem_id) REFERENCES viagem (id)
) ENGINE=InnoDB;

CREATE TABLE evento (
  uuid             CHAR(36) CHARACTER SET ascii PRIMARY KEY,
  viagem_id        BIGINT UNSIGNED NULL,
  boot_id          CHAR(36) CHARACTER SET ascii NOT NULL,
  mono_ms          BIGINT UNSIGNED NOT NULL,
  tipo             VARCHAR(30) NOT NULL,
  detalhe          TEXT NULL,
  KEY ix_evento_viagem (viagem_id, mono_ms),
  CONSTRAINT fk_evento_viagem FOREIGN KEY (viagem_id) REFERENCES viagem (id)
) ENGINE=InnoDB;

CREATE TABLE sinal (
  id               SMALLINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  nome             VARCHAR(40) CHARACTER SET ascii NOT NULL,
  descricao        VARCHAR(120) NOT NULL,
  unidade          VARCHAR(15) NOT NULL DEFAULT '',
  data_id          SMALLINT UNSIGNED NULL,
  em_coluna        BOOLEAN NOT NULL DEFAULT FALSE,
  identificado     BOOLEAN NOT NULL DEFAULT TRUE,
  UNIQUE KEY uq_sinal_nome (nome)
) ENGINE=InnoDB;

-- uma linha a cada SAMPLE_MS, com o último valor do intervalo
CREATE TABLE amostra (
  viagem_id        BIGINT UNSIGNED NOT NULL,
  t_ms             INT UNSIGNED NOT NULL,
  rpm              SMALLINT UNSIGNED NULL,
  tps              FLOAT NULL,
  map              FLOAT NULL,
  lambda           FLOAT NULL,
  temp_ar          FLOAT NULL,
  temp_motor       FLOAT NULL,
  temp_oleo        FLOAT NULL,
  pressao_oleo     FLOAT NULL,
  pressao_comb     FLOAT NULL,
  pressao_agua     FLOAT NULL,
  bateria          FLOAT NULL,
  avanco           FLOAT NULL,
  injecao_a        FLOAT NULL,
  injecao_b        FLOAT NULL,
  duty_a           FLOAT NULL,
  duty_b           FLOAT NULL,
  corte            FLOAT NULL,
  marcha           TINYINT NULL,
  roda_dd          FLOAT NULL,
  roda_de          FLOAT NULL,
  roda_td          FLOAT NULL,
  roda_te          FLOAT NULL,
  PRIMARY KEY (viagem_id, t_ms),
  CONSTRAINT fk_amostra_viagem FOREIGN KEY (viagem_id) REFERENCES viagem (id)
) ENGINE=InnoDB;

-- todos os outros sinais, no máximo 5 por segundo e só quando mudam
CREATE TABLE amostra_extra (
  viagem_id        BIGINT UNSIGNED NOT NULL,
  sinal_id         SMALLINT UNSIGNED NOT NULL,
  t_ms             INT UNSIGNED NOT NULL,
  valor            FLOAT NOT NULL,
  PRIMARY KEY (viagem_id, sinal_id, t_ms),
  CONSTRAINT fk_extra_viagem FOREIGN KEY (viagem_id) REFERENCES viagem (id),
  CONSTRAINT fk_extra_sinal FOREIGN KEY (sinal_id) REFERENCES sinal (id)
) ENGINE=InnoDB;

-- calculado com TODOS os quadros: nenhum pico se perde
CREATE TABLE resumo_segundo (
  viagem_id        BIGINT UNSIGNED NOT NULL,
  sinal_id         SMALLINT UNSIGNED NOT NULL,
  segundo          INT UNSIGNED NOT NULL,
  minimo           FLOAT NOT NULL,
  maximo           FLOAT NOT NULL,
  media            FLOAT NOT NULL,
  PRIMARY KEY (viagem_id, sinal_id, segundo),
  CONSTRAINT fk_resumo_viagem FOREIGN KEY (viagem_id) REFERENCES viagem (id),
  CONSTRAINT fk_resumo_sinal FOREIGN KEY (sinal_id) REFERENCES sinal (id)
) ENGINE=InnoDB;
```

- `t_ms` e `segundo` contam do início da viagem. Corrigir o relógio muda só `viagem.inicio_utc`.
- Sinal sem dado no intervalo fica `NULL`. Nunca repetir o valor anterior nem usar zero.
- Com 50 ms, uma hora gera 72.000 linhas em `amostra`. A resolução total continua no bruto.
- `lambda` recebe o DataID `0x0027` ou o pacote `0x14080602`. Se os dois vierem, vale o pacote da ECU, e a leitura direta da Nano vai para `amostra_extra` como `lambda_nano`. A escolha vale para o segmento inteiro, para a coluna não misturar as duas fontes.
- `map` é a leitura como a FT envia. Confirmar no carro se é relativa ou absoluta e anotar em `sinal.descricao`.
- Conexão com fuso `+00:00`.

## 10. Worker

1. A cada 2 segundos, pegar o segmento `recebido` mais antigo, com `UPDATE ... SET estado='processando', processando_em=NOW(3) WHERE id=? AND estado='recebido'` e conferindo a contagem de linhas afetadas.
2. Conferir o hash do arquivo e ler o gzip em fluxo, com limite de 500 MB descompactados.
3. Decodificar. Linha inválida soma em `linhas_invalidas`, pacote FTCAN malformado ou incompleto soma em `pacotes_invalidos`, e nenhum dos dois derruba o segmento.
4. Em **uma transação**: apagar o que existe daquele intervalo em `amostra`, `amostra_extra` e `resumo_segundo`, inserir o novo em lotes e marcar `processado` com a versão do decodificador.
5. Falha: voltar a `recebido`, somar tentativa; na terceira, marcar `erro`.
6. Segmento em `processando` há mais de 10 minutos volta para `recebido`.

Os cortes do Pi caem sempre em segundo inteiro da viagem, então cada intervalo pertence a um único segmento. Se dois segmentos cobrirem o mesmo segundo, o de número maior vai para `erro`, porque um apagaria as medições do outro. `SAMPLE_MS` precisa dividir 1000.

## 11. Linha de comando

`docker exec -it <contêiner-api> python -m app.cli <comando>`

| Comando | Função |
|---|---|
| `status` | Fila, erros, espaço, última viagem |
| `reprocessar --viagem UUID` ou `--tudo` | Refaz o banco a partir do bruto |
| `verificar` | Confere o hash de todos os arquivos |
| `exportar --viagem UUID --saida arquivo.csv` | CSV em resolução total, direto do bruto: uma medida por linha (`t_ms,sinal,valor`). `--saida -` escreve na saída padrão |

Mudou a tabela de sinais ou o decodificador: aumentar a versão e rodar `reprocessar --tudo`.

## 12. Backup

- Prioridade 1: volume `kapreta_dados_brutos`. Sem ele não dá para reprocessar.
- Prioridade 2: `mysqldump` de `viagem`, `ancora`, `segmento`, `evento` e `sinal`. As medições podem ser refeitas.
- Cópia diária para outro disco ou máquina. Testar a restauração uma vez.
- O Pi ainda guarda os arquivos confirmados por 30 dias.

## 13. Critérios de aceite

1. Enviar o mesmo segmento três vezes gera um arquivo e um registro.
2. Mesmo número com conteúdo diferente responde 409 e mantém o original.
3. Arquivo corrompido no caminho responde 422 e não deixa resto.
4. Matar a API no meio do envio: depois do reenvio, tudo confere.
5. Matar o worker no meio do processamento: o resultado final é idêntico.
6. `reprocessar` duas vezes gera as mesmas linhas.
7. Token do Pi não lê dados; token de leitura não grava.
8. Sem token, só `/saude` responde.
9. Os vetores da seção 6.5 passam.
10. Uma viagem de 1 hora do simulador, enviada pelo Tunnel, chega completa.
11. Chega uma âncora `ntp` depois: só a hora de início muda.

Testes automáticos com banco real em contêiner (MariaDB), não SQLite.

## 14. A confirmar

- [ ] Versão do MariaDB/MySQL: `SELECT VERSION();`
- [ ] Banco e `cloudflared` estão na `apps-network`.
- [ ] Endereço definitivo.
- [ ] Posição dos valores nos pacotes simplificados, comparando com a tela da FT450.
- [ ] Formato do pacote `0x14080607`.
- [ ] Multiplicadores de slip, G, yaw, amortecedores, consumo, freio, rodas, retardo, direção, pit limit e temperatura do câmbio, na tabela do protocolo.
- [ ] Significado dos valores de marcha (neutro, ré).

## 15. Fases

1. Stack no ar com `/saude`, `/v1/ping`, migrações e tokens.
2. Recebimento de viagens, segmentos e eventos, testado com o simulador.
3. Worker e decodificador, com os vetores de teste.
4. Rotas de leitura e exportação.
5. Ajuste dos sinais com dados reais e reprocessamento.

## Referências

- Protocolo FTCAN 2.0: https://files.fueltech.net/manuals/Protocol_FTCAN20.pdf
- Limites de conexão do Cloudflare: https://developers.cloudflare.com/fundamentals/reference/connection-limits/
- Limite de upload do Cloudflare: https://developers.cloudflare.com/support/troubleshooting/http-status-codes/4xx-client-error/error-413
