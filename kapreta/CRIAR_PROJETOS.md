# KaPreta: criação dos projetos

Instruções para o Claude Code. KaPreta é a central de logs do Ford Ka: um Raspberry Pi grava a rede CAN da injeção FuelTech, e um servidor recebe, organiza e disponibiliza os dados.

## 1. Pastas e repositórios

Tudo fica em `C:\Users\VM\Documents\developer\personal\`:

| Pasta | Repositório | Conteúdo |
|---|---|---|
| `ka\` | repositório do carro | Documentação do Ford Ka e PDFs |
| `ka\kapreta\` | (mesmo do carro) | Este arquivo e as duas especificações |
| `kapreta-logger\` | https://github.com/renantescaro/kapreta-logger | Aplicação do Raspberry Pi |
| `kapreta-api\` | https://github.com/renantescaro/kapreta-api | Aplicação do servidor |

As pastas `kapreta-logger` e `kapreta-api` ficam **ao lado** de `ka`, nunca dentro dela.

### Documentos

| Arquivo | Para que serve |
|---|---|
| `ka\kapreta\ESPECIFICACAO_RASPBERRY.md` | Fonte da verdade do `kapreta-logger` |
| `ka\kapreta\ESPECIFICACAO_SERVIDOR.md` | Fonte da verdade do `kapreta-api`, incluindo a API e o protocolo FTCAN |
| `ka\Central de logs Ford Ka - kapreta.pdf` | Ligação elétrica, pinagem e diagramas |

Ler as duas especificações inteiras antes de escrever código. A comunicação entre os projetos está descrita nas duas, e precisa bater.

## 2. Preparar as pastas

Para cada um dos dois projetos:

1. **A pasta não existe:** clonar o repositório.
2. **A pasta existe e é o repositório certo** (`git remote get-url origin`): rodar `git status`. Sem alterações locais, `git pull --ff-only`. Com alterações, não mexer e avisar.
3. **A pasta existe, mas não é o repositório certo:** parar e perguntar. Não apagar nem sobrescrever nada.

```powershell
cd C:\Users\VM\Documents\developer\personal
git clone https://github.com/renantescaro/kapreta-logger.git
git clone https://github.com/renantescaro/kapreta-api.git
```

Repositório recém-criado pode vir vazio, e o aviso do git é normal. Nesse caso, usar a branch `main`. Se já houver arquivos, aproveitar o que existe.

Se a autenticação falhar, parar e pedir para o usuário entrar na conta do GitHub. Não pedir senha nem token no chat.

## 3. Arquivos iniciais dos dois repositórios

- `CLAUDE.md`, com o conteúdo das seções 4 e 5
- `README.md`, curto: o que é, como rodar, como testar, como instalar
- `.gitignore`: Python, ambientes virtuais, `.env`, `config.toml`, `token`, `*.db`, `*.log`, `*.log.gz`, `*.log.parcial`
- `.gitattributes`: o desenvolvimento é no Windows e a execução é no Linux

```gitattributes
* text=auto eol=lf
*.gz binary
```

## 4. `CLAUDE.md` do `kapreta-logger`

````markdown
# kapreta-logger

Aplicação do Raspberry Pi 3B+ do projeto KaPreta. Grava todos os quadros da rede CAN da FuelTech FT450 de um Ford Ka e envia ao servidor quando o motorista aperta um botão.

## Leia antes de mudar qualquer coisa

- Especificação: `../ka/kapreta/ESPECIFICACAO_RASPBERRY.md`
- API que este projeto consome: `../ka/kapreta/ESPECIFICACAO_SERVIDOR.md`, seção 7
- Ligação elétrica: `../ka/Central de logs Ford Ka - kapreta.pdf`

A especificação manda. Se o código precisar ser diferente dela, avise e proponha a mudança no documento.

## Regras que não podem ser quebradas

1. Nunca transmitir na CAN. A interface usa `listen-only`, e o código não envia quadros em `can0`. Só o simulador envia, e só em `vcan0`.
2. Gravar vem primeiro. Falha de rede, LED, botão ou envio não pode parar o `kapreta-gravador`.
3. Nunca apagar um segmento que o servidor não confirmou.
4. O envio só começa pelo botão ou por `kapreta enviar`. Nunca sozinho.
5. O tempo dos quadros é `time.monotonic_ns()`, nunca a hora do relógio.
6. Todo corte de segmento cai em segundo inteiro da viagem.
7. Verificação de certificado HTTPS sempre ligada. Token nunca aparece em log nem no git.
8. O Pi não decodifica sinais. Isso é do servidor.

## Tecnologia

- Python 3.11 ou mais novo, só biblioteca padrão e pacotes do `apt` (`gpiozero`, `lgpio`). Não adicionar dependência de `pip` em produção.
- SQLite, systemd, SocketCAN.
- `pytest` só para desenvolvimento.

## Desenvolvimento no Windows

- `socket.AF_CAN`, systemd e GPIO não existem no Windows. Isolar cada um atrás de uma interface pequena, com versão falsa para os testes.
- Importar `gpiozero` só dentro do módulo de hardware. Nos testes, usar o `MockFactory` dele ou a versão falsa.
- `fsync` de pasta falha no Windows: ignorar só lá.
- Os testes comuns rodam no Windows. Os que precisam de `vcan0` recebem o marcador `linux` e são pulados fora dele.
- Scripts `.sh` e arquivos do systemd sempre com fim de linha LF.

## Comandos

```bash
python -m pytest                 # testes
python -m pytest -m linux        # testes com vcan0, só no Linux
python scripts/simulador.py --interface vcan0 --perfil volta
sudo scripts/instalar.sh         # no Raspberry Pi
```

## Estilo

- Nomes, comentários e mensagens em português, sem acento nos identificadores.
- Código simples e direto. Sem abstração que só tenha um uso, exceto as de hardware.
- Commits pequenos, em português, no imperativo.
- Mudou o formato de arquivo, de banco ou de requisição: atualizar a especificação e o `kapreta-api`.
````

## 5. `CLAUDE.md` do `kapreta-api`

````markdown
# kapreta-api

Servidor do projeto KaPreta. Recebe os logs CAN de um Ford Ka enviados pelo Raspberry Pi, guarda o arquivo bruto, decodifica o protocolo FTCAN 2.0 e grava as medições no MariaDB/MySQL.

## Leia antes de mudar qualquer coisa

- Especificação: `../ka/kapreta/ESPECIFICACAO_SERVIDOR.md`
- Cliente desta API: `../ka/kapreta/ESPECIFICACAO_RASPBERRY.md`, seções 6, 7 e 12

A especificação manda. Se o código precisar ser diferente dela, avise e proponha a mudança no documento.

## Regras que não podem ser quebradas

1. O arquivo bruto é a verdade. A aplicação nunca apaga nem altera um arquivo bruto confirmado.
2. Repetir qualquer requisição do Pi não duplica nem altera dados.
3. Só responder 200 ou 201 depois de `fsync` do arquivo e commit no banco.
4. A decodificação roda no worker, nunca dentro da requisição.
5. Token do Pi só escreve; token de leitura só lê. Comparar com `hmac.compare_digest`. Nunca registrar o cabeçalho `Authorization`.
6. Nome de coluna ou de sinal vindo da requisição é conferido no catálogo antes de entrar no SQL.
7. Sinal sem dado é `NULL`, nunca zero nem repetição do valor anterior.
8. A Stack não publica portas. O acesso é só pelo Cloudflare Tunnel.
9. O contêiner do banco é compartilhado com outras aplicações. Mexer só no banco `kapreta`.

## Tecnologia

- Python 3.13, FastAPI, Uvicorn, SQLAlchemy 2, PyMySQL, Alembic.
- MariaDB 10.6+ ou MySQL 8+.
- Docker Compose, publicado como Stack do Portainer a partir deste repositório.
- Versões fixas no `requirements.txt`. Dependências de teste no `requirements-dev.txt`.

## Ainda não confirmado

Marcar no código com `CONFIRMAR:` e não esconder:

- posição dos valores nos pacotes `0x14080600` a `0x14080608`
- formato do pacote `0x14080607` (guardar só no bruto)
- multiplicadores de slip, G, yaw, amortecedores, consumo e freio

## Comandos

```bash
docker compose -f docker-compose.teste.yml up -d   # MariaDB descartável
python -m pytest
alembic revision -m "descricao"
alembic upgrade head
python -m app.cli status
```

Os testes usam MariaDB de verdade, nunca SQLite. Nunca apontar os testes para o banco de produção.

## Estilo

- Nomes, comentários e mensagens em português, sem acento nos identificadores.
- `app/ftcan.py` não importa nada do resto da aplicação.
- Mudou o decodificador ou a tabela de sinais: aumentar a versão dele.
- Commits pequenos, em português, no imperativo.
- Mudou rota, cabeçalho ou resposta: atualizar a especificação e o `kapreta-logger`.
````

## 6. Ordem de construção

Ao fim de cada etapa: rodar os testes, fazer commit local e mostrar um resumo curto.

### `kapreta-api`

1. Estrutura, configuração, `Dockerfile`, `docker-compose.yml` (o da especificação, seção 3), `docker-compose.teste.yml`, `/saude`, `/v1/ping`, tokens e primeira migração.
2. Recebimento de viagens, segmentos e eventos.
3. `ftcan.py`, com os vetores de teste da seção 6.5, e o worker.
4. Rotas de leitura, exportação e linha de comando.

### `kapreta-logger`

1. Configuração, SQLite, formato do segmento, recuperação e gravador.
2. Simulador e âncoras de tempo.
3. Cliente da API, testado contra o `kapreta-api` rodando na máquina.
4. LEDs, botão, energia e máquina de estados, com hardware simulado.
5. Serviços do systemd, `guardiao.sh` e `instalar.sh`.

### Teste dos dois juntos

Gerar uma viagem simulada, enviar, interromper no meio, enviar de novo e conferir: nada duplicado, nada faltando, e valores do banco iguais aos do simulador.

## 7. Limites

- **Não fazer `git push`** sem o usuário pedir. Commit local pode.
- Não criar nem alterar nada no Portainer, no Cloudflare ou no banco de produção.
- Não inventar o que está em "A confirmar" nas especificações. Deixar configurável ou marcado.
- Não dar como testado o que depende do Raspberry Pi, da CAN real ou do carro. Listar no fim o que falta testar no hardware.
- Não alterar as especificações sem avisar o que mudou e por quê.

## 8. Pronto quando

- [ ] As duas pastas existem, ligadas ao repositório certo
- [ ] Os dois `CLAUDE.md` estão criados
- [ ] Todos os testes passam
- [ ] `docker compose config` aceita o yml da Stack
- [ ] O teste dos dois juntos passou
- [ ] Nenhum segredo no git
- [ ] Lista do que falta testar no hardware entregue ao usuário
