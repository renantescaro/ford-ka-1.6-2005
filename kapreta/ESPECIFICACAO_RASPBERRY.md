# Especificação: aplicação do Raspberry Pi (`kapreta-logger`)

Versão 1.9, 28/12/2026. Par deste documento: `ESPECIFICACAO_SERVIDOR.md`. A ligação elétrica está em `../Central de logs Ford Ka - kapreta.pdf`.

## 1. Objetivo

Ao ligar o carro, o Raspberry Pi grava sozinho tudo que passa na rede CAN da FuelTech. Ao chegar em casa, o motorista aperta um botão e os dados vão para o servidor. Nenhum dado é apagado do Pi antes de o servidor confirmar que recebeu.

### Princípios

1. **Gravar vem primeiro.** Nenhuma falha de Wi-Fi, envio, LED ou botão pode parar a gravação.
2. **O Pi é simples, o servidor é esperto.** O Pi guarda os quadros CAN brutos. Quem transforma em RPM, lambda e pressão é o servidor. Um erro de decodificação se corrige no servidor e se reprocessa, sem perder nada.
3. **O Pi nunca transmite na CAN da injeção.** A interface roda em `listen-only`.
4. **Cortar a energia a qualquer momento custa no máximo alguns segundos de dados.**
5. **Poucas dependências.** Python do sistema, biblioteca padrão e pacotes do `apt`. Sem `pip`, sem Docker no Pi.

### Fora do escopo

Decodificar sinais no Pi, tela ou painel, controlar a injeção, receber conexões de fora (exceto SSH na rede local).

## 2. Ambiente

| Item | Definição |
|---|---|
| Placa | Raspberry Pi 3B+ |
| CAN | Waveshare RS485 CAN HAT (B), MCP2515, SPI0 |
| Sistema | Raspberry Pi OS Lite 64 bits |
| Python | O que vem no sistema. Código compatível com 3.11 ou mais novo |
| Banco | SQLite, módulo `sqlite3` da biblioteca padrão |
| Leitura da CAN | `socket.AF_CAN` (SocketCAN), biblioteca padrão |
| HTTP | `http.client` e `ssl`, biblioteca padrão |
| GPIO | `gpiozero` com `lgpio`, do `apt` |
| Serviços | `systemd` |

Pacotes: `sudo apt install python3-gpiozero python3-lgpio can-utils git`

### Relógio (RTC)

O Pi 3B+ não tem relógio com bateria. Na rua, sem internet, ele acorda com a hora errada. Recomendado: módulo **DS3231** nos pinos I2C (GPIO 2 e 3). A aplicação funciona sem ele, mas a data das viagens só fica certa quando o Pi pega internet antes de ser desligado (seção 7).

## 3. Pinos

| GPIO (BCM) | Função | Detalhe |
|---|---|---|
| 8, 9, 10, 11, 25 | CAN do HAT | Não usar |
| 18, 19, 20, 21, 24 | RS485 do HAT | Não usar |
| 2, 3 | RTC DS3231 | Opcional, I2C |
| 17 | Chave do carro | Entrada com pull-up. **Baixo = chave ligada** (optoacoplador) |
| 16 | Segura energia | Controlado pelo kernel. Alto = Pi segura o relé |
| 22 | LED verde | Resistor de 330 Ω, ativo em alto |
| 23 | LED amarelo | Resistor de 330 Ω, ativo em alto |
| 27 | LED vermelho | Resistor de 330 Ω, ativo em alto |
| 26 | Botão | Entre o pino e o GND, pull-up interno |

O HAT cobre os 40 pinos. Antes de montar, confira se ele dá acesso aos GPIOs livres; se não der, use um extensor de pinos (stacking header).

### Fim do arquivo `/boot/firmware/config.txt`

```ini
dtparam=spi=on
dtoverlay=mcp2515-can0,oscillator=16000000,interrupt=25,spimaxfrequency=1000000
dtoverlay=gpio-poweroff,gpiopin=16,active_low=1
dtparam=watchdog=on
# somente com o DS3231 instalado:
# dtparam=i2c_arm=on
# dtoverlay=i2c-rtc,ds3231
```

- `oscillator` tem que ser igual ao cristal ao lado do MCP2515. **Com cristal de 8 MHz a placa não chega a 1 Mbps e não serve.**
- `spimaxfrequency` começa em 1 MHz. Se houver perda de quadros (seção 6.5), subir aos poucos: 2, 4, 8, até 10 MHz.
- `gpio-poweroff` com `active_low=1` mantém o GPIO 16 alto enquanto o Linux roda e o derruba só no fim do desligamento, com os discos já fechados. Isso solta o relé.
- Com esse overlay, um `reboot` com a chave desligada corta a energia. É esperado.

## 4. Arquitetura

Dois serviços independentes, mais uma proteção. Se o de controle cair, a gravação continua.

```
 CAN ──> kapreta-gravador ──> segmentos .log ──┐
              │                           │
              └──> /run/kapreta/gravador.json  │
                          │               v
 botão, chave ──> kapreta-controle <──> SQLite + segmentos .log.gz
                          │
                          ├──> LEDs
                          ├──> servidor (HTTPS)
                          └──> desligamento
 kapreta-guardiao (timer): desliga o Pi se tudo mais falhar
```

| Serviço | Responsabilidade |
|---|---|
| `kapreta-can0.service` | Sobe a interface `can0` |
| `kapreta-gravador.service` | Lê a CAN e grava segmentos. Não usa rede nem GPIO de LED |
| `kapreta-controle.service` | Compactação, SQLite, LEDs, botão, conectividade, envio, desligamento, limpeza |
| `kapreta-guardiao.timer` | A cada minuto, desliga o Pi esquecido ligado |

### Repositório (separado do repositório do carro)

```
kapreta-logger/
├── README.md
├── kapreta_logger/
│   ├── __init__.py
│   ├── config.py          # leitura e validação do TOML
│   ├── gravador.py        # serviço de gravação
│   ├── controle.py        # laço principal do controle
│   ├── segmentos.py       # formato, compactação, recuperação
│   ├── banco.py           # SQLite e migrações
│   ├── relogio.py         # âncoras de tempo
│   ├── leds.py            # máquina de estados dos LEDs
│   ├── envio.py           # cliente da API
│   ├── energia.py         # chave e desligamento
│   └── cli.py             # comando "kapreta"
├── simulador/             # Raspberry simulado, com janela
├── systemd/               # arquivos .service e .timer
├── scripts/
│   ├── instalar.sh        # idempotente: usuário, pastas, serviços
│   ├── guardiao.sh
│   └── simulador.py       # gera quadros FTCAN em vcan0
├── config.exemplo.toml
└── tests/
```

Nunca versionar: `config.toml`, token, segmentos, banco.

## 5. Conceitos

- **Boot:** identificado por `/proc/sys/kernel/random/boot_id`.
- **Viagem:** começa quando a chave está ligada e termina quando ela desliga. Se a chave voltar a ligar com o Pi ainda ligado, começa outra viagem. Identificada por UUID v4 gerado no Pi.
- **Segmento:** pedaço de até 60 segundos de uma viagem, em um arquivo.
- **Marcação:** momento que o motorista destacou com o botão.
- **Âncora:** par "tempo do Pi, hora real", usado para corrigir o relógio.

## 6. Gravação

### 6.1 Interface CAN

`kapreta-can0.service`, `Type=oneshot`, `RemainAfterExit=yes`:

```bash
ip link set can0 down || true
ip link set can0 up type can bitrate 1000000 listen-only on
```

O modo `listen-only` pode ser desligado na configuração **só** para o teste com a WB-O2 Nano sozinha, sem a FT450, porque aí alguém precisa confirmar as mensagens. Com a FT450 instalada, é sempre `on`. Configuração inválida também sobe em `listen-only`.

Se a placa demorar a aparecer, o serviço tenta de novo a cada segundo e liga o gravador assim que a interface sobe.

### 6.2 Tempo de cada quadro

Usar `time.monotonic_ns()` no momento da leitura, nunca a hora do relógio. A hora do relógio pode pular quando a internet chega; o monotônico não.

### 6.3 Formato do segmento

Texto, uma linha por quadro, no formato do `candump -L`:

```
(segundos.microssegundos) can0 ID#DADOS
(000123.456789) can0 14080600#01C5073A01810399
```

- O tempo é o monotônico desde o boot.
- ID estendido com 8 dígitos hexadecimais, dados em hexadecimal maiúsculo.
- Vantagem: dá para abrir no editor e reproduzir com `canplayer`.

Nome: `/var/lib/kapreta/segmentos/<uuid-da-viagem>/<numero-6-digitos>.log`

A pasta de cada viagem tem também o `viagem.json`, escrito pelo gravador no início e no fim. É por ele que o controle conhece a viagem e que a recuperação sabe onde ela começou:

```json
{"uuid":"...","boot_id":"...","mono_ini_ms":21500,"mono_fim_ms":null,"motivo_fim":null,"versao_app":"1.0.0"}
```

Motivos de fim: `chave`, `queda_de_energia`, `reinicio_do_gravador` (o processo caiu, mas o boot é o mesmo) e `parada` (serviço desligado em ordem).

### 6.4 Regras de gravação

1. Escrever em memória e passar para o arquivo a cada 1 segundo; `fsync` a cada 5 segundos.
2. Trocar de segmento a cada 60 segundos, no fim da viagem, ou quando o controle pedir (botão).
3. **Todo corte acontece em um segundo inteiro contado do início da viagem.** O servidor depende disso para não dividir uma média entre dois segmentos.
4. Segmento sem nenhum quadro não gera arquivo, e o número não é consumido.
5. Ao fechar: `fsync`, renomear de `.log.parcial` para `.log`, `fsync` da pasta.
6. O gravador não compacta e não fala com o SQLite.
7. Buffer do socket (`SO_RCVBUF`) de pelo menos 4 MB. Ajustar `net.core.rmem_max` no `instalar.sh`.

### 6.5 Perda de quadros

No fechamento de cada segmento, ler de `/sys/class/net/can0/statistics/` os contadores `rx_dropped`, `rx_over_errors` e `rx_errors`, e guardar a diferença no arquivo `<numero>.json` ao lado do segmento, junto com:

```json
{"viagem":"uuid","numero":12,"mono_ini_ms":720000,"mono_fim_ms":780000,"quadros":118200,"perdidos":0,"erros":0}
```

`perdidos` soma `rx_dropped`, `rx_over_errors` e os quadros que o kernel descarta quando a aplicação demora a ler o soquete (`SO_RXQ_OVFL`), que a interface não conta. `erros` é o `rx_errors`.

### 6.6 Estado do gravador

A cada 1 segundo, escrita atômica em `/run/kapreta/gravador.json`:

```json
{"mono_ms":123456,"viagem":"uuid","segmento":2,"ultimo_quadro_ms":123450,"quadros_s":1970,"gravando":true,"erro":null,"seq":7}
```

`seq` é o número do último comando cumprido. O `cortar` só conta como cumprido quando o segmento fecha.

O controle considera o gravador travado se esse arquivo ficar mais de 5 segundos sem mudar.

O controle avisa o gravador por `/run/kapreta/comando.json` (`iniciar`, `encerrar`, `cortar`, com número sequencial para não repetir):

```json
{"seq":7,"comando":"iniciar","mono_ms":123456}
```

O controle reescreve esse arquivo a cada segundo, com o mesmo `seq` e o `mono_ms` novo. Depois de 5 segundos sem mudança, o gravador dá o controle como parado, lê o nível do GPIO 17 com `pinctrl get 17` e segue sozinho: com chave ligada, cria a viagem e grava; com chave desligada por 3 segundos e sem quadros há 5, encerra. Se não der para ler a chave, grava enquanto chegarem quadros.

### 6.7 Recuperação depois de corte de energia

Na partida, antes de gravar:

1. Localizar arquivos `.log.parcial`.
2. Remover a última linha se estiver incompleta.
3. Recriar o `.json` a partir do conteúdo, com `"recuperado": true`.
4. Renomear para `.log` e encerrar a viagem antiga com motivo `queda_de_energia`, ou `reinicio_do_gravador` se o boot for o mesmo.
5. Arquivo com conteúdo, mas sem nenhuma linha válida: renomear para `.log.parcial.corrompido`. Nunca apagar.

## 7. Correção do relógio

O controle registra âncoras: `(boot_id, mono_ms, utc, fonte)`.

| Fonte | Quando | Confiança |
|---|---|---|
| `ntp` | `timedatectl show -p NTPSynchronized` retorna `yes` | Alta |
| `rtc` | Na partida, se `/dev/rtc0` for o DS3231 | Média |
| `sistema` | Na partida, sem RTC nem internet | Baixa, só estimativa |

- Registrar uma âncora na partida, outra quando o NTP sincronizar, e uma a cada 10 minutos enquanto sincronizado. Se só o controle reiniciar, no mesmo boot, a da partida não se repete.
- Se a hora do sistema e a do DS3231 diferem mais de 2 segundos, vale a do DS3231. Data anterior a 2026 é RTC sem bateria: ignorar e usar `sistema`.
- Hora real de um quadro = `ancora.utc + (quadro.mono - ancora.mono)`, com a melhor âncora **do mesmo boot**.
- Quando surgir âncora de fonte melhor (`sistema`, depois `rtc`, depois `ntp`), marcar as viagens daquele boot para reenviar os metadados. O servidor corrige só a hora de início; as medições não mudam. Âncora de rotina, da mesma fonte, não marca nada: segue junto no próximo envio.

## 8. Banco SQLite

Arquivo `/var/lib/kapreta/kapreta.db`. Somente o `kapreta-controle` escreve.

```sql
PRAGMA journal_mode = WAL;
PRAGMA synchronous = FULL;
PRAGMA foreign_keys = ON;
PRAGMA busy_timeout = 5000;

CREATE TABLE versao_esquema (versao INTEGER NOT NULL);

CREATE TABLE viagem (
  uuid           TEXT PRIMARY KEY,
  boot_id        TEXT NOT NULL,
  mono_ini_ms    INTEGER NOT NULL,
  mono_fim_ms    INTEGER,
  estado         TEXT NOT NULL DEFAULT 'aberta'
                 CHECK (estado IN ('aberta','encerrada')),
  motivo_fim     TEXT,
  versao_app     TEXT NOT NULL,
  meta_versao    INTEGER NOT NULL DEFAULT 1,
  meta_enviada   INTEGER NOT NULL DEFAULT 0,
  confirmada_em  TEXT
);

CREATE TABLE segmento (
  viagem_uuid    TEXT NOT NULL REFERENCES viagem(uuid),
  numero         INTEGER NOT NULL,
  mono_ini_ms    INTEGER NOT NULL,
  mono_fim_ms    INTEGER NOT NULL,
  quadros        INTEGER NOT NULL,
  perdidos       INTEGER NOT NULL DEFAULT 0,
  erros          INTEGER NOT NULL DEFAULT 0,
  recuperado     INTEGER NOT NULL DEFAULT 0,
  arquivo        TEXT NOT NULL,
  bytes          INTEGER NOT NULL,
  sha256         TEXT NOT NULL,
  estado         TEXT NOT NULL DEFAULT 'pendente'
                 CHECK (estado IN ('pendente','confirmado','rejeitado','apagado')),
  tentativas     INTEGER NOT NULL DEFAULT 0,
  ultimo_erro    TEXT,
  confirmado_em  TEXT,
  PRIMARY KEY (viagem_uuid, numero)
);
CREATE INDEX ix_segmento_estado ON segmento (estado);

CREATE TABLE evento (
  uuid           TEXT PRIMARY KEY,
  viagem_uuid    TEXT REFERENCES viagem(uuid),
  boot_id        TEXT NOT NULL,
  mono_ms        INTEGER NOT NULL,
  tipo           TEXT NOT NULL,
  detalhe        TEXT,
  confirmado     INTEGER NOT NULL DEFAULT 0
);

CREATE TABLE ancora (
  boot_id        TEXT NOT NULL,
  mono_ms        INTEGER NOT NULL,
  utc            TEXT NOT NULL,
  fonte          TEXT NOT NULL CHECK (fonte IN ('ntp','rtc','sistema')),
  PRIMARY KEY (boot_id, mono_ms)
);
```

Tipos de evento: `marcacao`, `erro`, `partida`, `desligamento`, `sem_can`.

### Compactação

Para cada `.log` fechado: gerar `.log.gz.tmp` (gzip nível 6), `fsync`, calcular SHA-256 **do arquivo compactado**, renomear para `.log.gz`, `fsync` da pasta, inserir no banco e só então apagar o `.log`. Repetir essa sequência depois de uma queda não pode duplicar nem perder nada.

## 9. LEDs

### Verde: gravação

| Estado | Padrão |
|---|---|
| Aceso | Gravando, com quadros chegando no último segundo |
| Piscando devagar (1 Hz) | Pi pronto, sem dados da CAN |
| 3 piscadas rápidas | Marcação registrada |
| Apagado | Aplicação parada ou desligando |

### Amarelo: comunicação

| Estado | Padrão |
|---|---|
| Apagado | Sem Wi-Fi ou servidor sem resposta |
| Aceso | Wi-Fi conectado **e** servidor respondeu: pode apertar |
| Piscando (2 Hz) | Enviando |
| Volta a ficar aceso | Terminou e o servidor confirmou tudo |

### Vermelho: problema

| Estado | Padrão |
|---|---|
| Aceso | Grave: gravador travado, disco cheio, erro ao gravar, banco corrompido |
| Piscando rápido (4 Hz) | Último envio falhou. Some em 30 s ou no próximo aperto |
| Piscando devagar (1 Hz) | Chave ligada há mais de 30 s sem dados da CAN, ou quadros perdidos |

Prioridade no vermelho: aceso, depois rápido, depois devagar. "Quadros perdidos" vale enquanto o último segmento compactado da viagem aberta tiver perdas. Na partida, os três acendem por 1 segundo, como teste de lâmpada. Nenhum LED aceso com o carro ligado significa Pi sem energia ou travado.

## 10. Botão

Um toque, com filtro de 50 ms. O efeito depende do momento:

| Situação | Efeito |
|---|---|
| Amarelo aceso | Inicia o envio de tudo que está pendente |
| Amarelo apagado, viagem aberta | Registra uma `marcacao` |
| Amarelo apagado, sem viagem | Ignora |
| Envio em andamento | Ignora |

**O envio nunca começa sozinho**, nem ao conectar no Wi-Fi.

## 11. Conectividade

- Wi-Fi pelo NetworkManager, com reconexão automática e economia de energia desligada (`wifi.powersave = 2`).
- Com Wi-Fi conectado, chamar `GET /v1/ping` a cada 5 segundos, limite de 3 segundos.
- Cada ping usa uma conexão nova, para uma conexão velha não contar como falha.
- Uma resposta 200 acende o amarelo. Duas falhas seguidas apagam.
- Resposta 401 ou 403: amarelo apagado e vermelho piscando rápido, com registro de "token recusado".
- Sem Wi-Fi, não tentar chamadas.

## 12. Envio

### 12.1 Sequência

1. Pedir ao gravador para cortar o segmento atual (no próximo segundo inteiro).
2. Fechar a lista do que será enviado: tudo que está `pendente` neste momento.
3. Para cada viagem, da mais antiga para a mais nova:
   1. `PUT /v1/viagens/{uuid}` com metadados e âncoras.
   2. `PUT /v1/viagens/{uuid}/segmentos/{numero}`, um por vez, em ordem.
   3. Marcar `confirmado` só com 200 ou 201 **e** `sha256` igual na resposta.
4. `POST /v1/eventos` com os eventos não confirmados, em lotes de até 500.
5. Reenviar o `PUT` das viagens encerradas e ler o campo `faltando`. Se vier vazio, gravar `confirmada_em`. Se vier algum número, voltar o segmento a `pendente` e enviar de novo, uma vez.
6. Tudo certo: amarelo volta a ficar aceso.

### 12.2 Requisição do segmento

```
PUT /v1/viagens/{uuid}/segmentos/{numero}
Authorization: Bearer <token>
Content-Type: application/gzip
Content-Length: <bytes>
X-Conteudo-SHA256: <hash do .gz>
X-Mono-Ini-Ms / X-Mono-Fim-Ms / X-Quadros / X-Perdidos / X-Erros / X-Recuperado
User-Agent: kapreta-logger/<versao>
```

Não usar `Content-Encoding: gzip`: o corpo é um arquivo, e um intermediário poderia descompactar e mudar o hash.

### 12.3 Falhas

| Resposta | Ação |
|---|---|
| Sem resposta, 408, 429, 5xx | Repetir até 5 vezes, com espera de 1, 2, 4, 8 e 16 s. Respeitar `Retry-After`; acima de 2 minutos, parar o envio |
| Esgotou as repetições, mas o servidor responde | Deixar o item pendente e seguir para o próximo. No segundo item seguido, parar. Um item problemático não bloqueia os outros |
| Esgotou as repetições sem resposta | Parar. O próximo aperto continua do que falta |
| Certificado recusado ou redirecionamento | Parar na hora, sem repetir. Com o relógio muito errado, o certificado também é recusado, até o NTP acertar a hora |
| 401, 403 | Parar tudo. Token inválido ou bloqueio no Cloudflare |
| 409 no segmento | Número já existe com conteúdo diferente. Marcar `rejeitado`, manter o arquivo, seguir |
| 409 na viagem (`viagem_diferente`) | A viagem já existe com outro `boot_id` ou `mono_ini_ms`. Registrar o erro, manter os arquivos e os segmentos como estão, seguir para a próxima viagem |
| Evento fora de `confirmados` | O servidor não conhece a viagem dele. Manter o evento pendente para o próximo envio |
| 413, 422 | Marcar `rejeitado`, guardar o erro, manter o arquivo, seguir |
| Wi-Fi caiu | Parar. O próximo aperto continua do que falta |

Limite por requisição: 60 segundos. Qualquer item não confirmado deixa o vermelho piscando rápido no fim. Segmento `rejeitado` não é enviado de novo, e a viagem dele não recebe `confirmada_em`.

### 12.4 Segurança

- Somente HTTPS, com verificação de certificado sempre ligada, TLS 1.2 ou mais novo.
- Não seguir redirecionamento, para não mandar o token a outro endereço.
- Token só em `/etc/kapreta/token`, dono `kapreta`, permissão `0600`. Nunca em log.
- SSH só com chave, senha desabilitada. Nenhuma outra porta aberta.
- Se o Pi for roubado, trocar o token no servidor.
- Opcional: cabeçalhos `CF-Access-Client-Id` e `CF-Access-Client-Secret`, se o Cloudflare Access for usado.

## 13. Energia

### 13.1 Circuito

- O relé K1 liga a energia do Pi. A bobina recebe 12 V por dois caminhos, cada um com um diodo: a **chave do carro** e o **módulo de relé** comandado pelo GPIO 16.
- O diodo do lado da chave é obrigatório: sem ele, o Pi manteria a linha pós-chave energizada com o carro desligado.
- O módulo de relé precisa aceitar sinal de 3,3 V e acionar em nível **alto**.

### 13.2 Sequência ao desligar a chave

1. Chave desligada por 3 segundos seguidos (filtra a partida do motor) e nenhum quadro CAN nos últimos 5 segundos: encerrar a viagem. Se ainda chegam quadros, tratar como chave ligada e registrar um erro: o fio do sinal pode ter soltado.
2. Compactar o que falta. Isso segura o desligamento por até 20 segundos: compactação interrompida não perde nada e continua na próxima partida.
3. Servidor acessível **e** há pendências: esperar o botão por até **2 minutos**, com o amarelo aceso. Contam como pendência os segmentos, metadados e eventos de viagens. Segmento `rejeitado` e evento sem viagem não contam, senão o Pi esperaria toda vez.
4. Envio em andamento: deixar terminar, até o limite de **15 minutos** com a chave desligada. No limite, o envio recebe ordem de parar; 30 segundos depois, o Pi desliga de qualquer jeito. Se o envio falhar antes disso, abrem-se mais 2 minutos para apertar de novo.
5. Chave ligou de novo: cancelar o desligamento e abrir nova viagem.
6. Conferir a chave uma última vez, registrar o evento e executar `systemctl poweroff`.
7. O kernel solta o GPIO 16, o relé abre e o consumo vai a zero.

Pi ligado sem que a chave tenha sido ligada naquele boot (bancada): o controle não desliga. Fica para o `kapreta-guardiao`.

Caso raro: chave ligada no instante exato do desligamento. O Pi para, mas continua energizado, com os LEDs apagados. Desligar a chave e ligar de novo resolve.

### 13.3 Proteções

- `kapreta-guardiao`: a cada minuto, se a chave está desligada, o contador `rx_packets` da `can0` não muda e isso já dura **20 minutos**, executa `poweroff`. É um script de shell, sem depender do Python. Se não conseguir ler a chave, não desliga.
- Watchdog de hardware: `RuntimeWatchdogSec=15` em `/etc/systemd/system.conf.d/kapreta.conf`. Pi travado reinicia; sem o Linux, o GPIO 16 cai e solta o relé se a chave estiver desligada.

## 14. Espaço em disco

- Segmentos confirmados ficam no Pi por 30 dias, como segunda cópia.
- Com menos de 20% livre, apagar os confirmados mais antigos.
- **Nunca apagar segmento pendente ou rejeitado.**
- Com menos de 500 MB livres e nada confirmado para apagar: parar de gravar e acender o vermelho.
- `journald` limitado a 100 MB.
- Usar cartão de 32 GB ou mais, de linha "high endurance".

## 15. Configuração

`/etc/kapreta/config.toml`, lido com `tomllib`:

```toml
[servidor]
url = "https://kapreta.seudominio.com"
arquivo_token = "/etc/kapreta/token"

[can]
interface = "can0"
listen_only = true

[gravacao]
pasta = "/var/lib/kapreta"
segmento_s = 60
fsync_s = 5
min_livre_mb = 500
reter_confirmados_dias = 30

[gpio]
chave = 17
led_verde = 22
led_amarelo = 23
led_vermelho = 27
botao = 26

[energia]
espera_botao_s = 120
limite_envio_s = 900
```

Configuração inválida: o serviço não sobe, registra o motivo e acende o vermelho, no pino padrão. Tenta de novo a cada minuto.

## 16. Serviços systemd

Pontos obrigatórios:

- `kapreta-gravador`: `Requires=kapreta-can0.service`, `Restart=always`, `RestartSec=1`, `Nice=-10`, `StartLimitIntervalSec=0`.
- `kapreta-controle`: `Restart=always`, `RestartSec=2`, `Type=notify` com `WatchdogSec=30`. Sem dependência de `network-online`, para não atrasar a partida.
- Ambos com usuário `kapreta`, nos grupos `gpio` e `i2c`. Para desligar, regra do `polkit` liberando só o desligamento: `power-off` e `power-off-multiple-sessions`, que é o mesmo quando há alguém conectado por SSH.
- `RuntimeDirectory=kapreta`, `RuntimeDirectoryPreserve=yes` e `StateDirectory=kapreta`.
- Desabilitar serviços desnecessários (Bluetooth, `ModemManager`) para acelerar a partida.

`instalar.sh` pode ser repetido para atualizar: não mexe em configuração, token nem gravações. Também não altera o `config.txt`, só lista as linhas que faltam, nem o SSH, que fica por conta de quem instala (seção 12.4).

Meta: gravar em até 30 segundos depois de virar a chave. O que passar na CAN antes disso não é gravado.

## 17. Comando `kapreta`

| Comando | Função |
|---|---|
| `kapreta status` | Viagem, quadros por segundo, pendências, disco, relógio, servidor |
| `kapreta viagens` | Lista de viagens e situação do envio |
| `kapreta enviar` | O mesmo que apertar o botão |
| `kapreta testar-leds` | Percorre todos os padrões |
| `kapreta testar-servidor` | Mostra DNS, TLS, ping e token |
| `kapreta verificar` | Confere hash e integridade de todos os arquivos |

Usar com `sudo`: o comando passa a rodar como o usuário `kapreta`. `enviar` e `testar-leds` são pedidos ao controle, em `/run/kapreta/pedido.json`:

```json
{"id":"uuid","tipo":"enviar","mono_ms":123456}
```

O controle apaga o pedido ao ler e responde em `controle.json`, que publica a cada segundo. Pedido com mais de 5 segundos é ignorado: um arquivo esquecido não pode iniciar um envio.

## 18. Simulador

`scripts/simulador.py` publica quadros em `vcan0`, para desenvolver sem o carro:

```bash
sudo modprobe vcan
sudo ip link add vcan0 type vcan && sudo ip link set vcan0 up
python3 scripts/simulador.py --interface vcan0 --perfil volta
```

- IDs `0x14080600` a `0x14080608`, 100 Hz cada, valores em big-endian.
- Lambda da Nano no ID `0x120011FF`, a 100 Hz.
- `--duracao` limita o tempo, em segundos. Sem ele, envia até Ctrl+C.
- `0x14080607` vai com zeros, porque o formato é desconhecido.
- Só transmite em `vcan0`. Recusa qualquer outra interface.
- Perfis: `marcha-lenta`, `volta`, `rajada` (3.000 quadros por segundo, teste de carga).
- Os vetores de teste da seção 6 de `ESPECIFICACAO_SERVIDOR.md` valem aqui.

`python -m simulador` abre um Raspberry simulado, com janela, no Windows ou no Linux:

- Mostra os três LEDs e tem chave, botão, Wi-Fi, fio da CAN e corte de energia.
- O gravador, o controle e o envio são os mesmos do Pi. Só GPIO, CAN, energia e Wi-Fi são simulados, e nada é transmitido em CAN.
- Na primeira execução, pede o endereço do servidor e o token do dispositivo, e testa os dois. Ficam na pasta do usuário, fora do repositório.
- As viagens enviadas chegam com `versao_app` terminada em `-simulado`.
- Não substitui os testes no Pi e no carro.

## 19. Critérios de aceite

1. Com `rajada` por 30 minutos no Pi 3B+, nenhum quadro perdido pela aplicação.
2. Cortar a energia 20 vezes durante a gravação: o Pi volta sozinho e cada corte perde no máximo 6 segundos.
3. Derrubar o `kapreta-controle` não interrompe a gravação.
4. Desligar o Wi-Fi no meio do envio e apertar de novo: envia só o que falta, sem duplicar.
5. Conectar no Wi-Fi sem apertar o botão não envia nenhum segmento.
6. Apertar o botão com o carro ligado envia sem parar de gravar.
7. Chave desligada durante o envio: termina, desliga e corta a energia.
8. Chave desligada sem Wi-Fi: Pi desligado em até 30 segundos.
9. Viagem gravada com relógio errado fica com a hora certa depois do NTP no mesmo boot.
10. Contador de transmissão da `can0` permanece em zero com `listen-only`.
11. Consumo com tudo desligado medido em zero no fio do Pi.

## 20. Fases

1. **Bancada:** configuração, gravador, SQLite, simulador, testes 1 a 3.
2. **Envio:** cliente da API contra o servidor real, testes 4 a 6.
3. **Energia e painel:** LEDs, botão, relé com fonte de 12 V, testes 7, 8 e 11.
4. **Nano:** teste no carro só com a wideband.
5. **FT450:** `listen-only`, conferência dos sinais contra a tela da FT, teste 10.

## 21. A confirmar

- [ ] Cristal do MCP2515: precisa ser de 16 MHz.
- [ ] Acesso aos GPIOs livres com o HAT encaixado.
- [ ] Se a versão da WB-O2 Nano transmite sem a FT450.
- [ ] Quantidade real de quadros por segundo no carro.
- [ ] Endereço definitivo do servidor.
