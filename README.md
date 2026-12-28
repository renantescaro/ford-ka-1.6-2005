# Ford Ka 1.6 Rocam 2005

Documentação do projeto de troca da central original (Ford EEC-V) por uma FuelTech FT450, preparando o carro para turbo, com uma wideband FuelTech WB-O2 Nano para medir a mistura.

| Item | Dado |
| --- | --- |
| Motor | Zetec Rocam 1.6 8V, gasolina, taxa 9,5:1, 95 cv de fábrica |
| Central original | Ford EEC-V, 60 pinos, 3S55-12A650-BA, calibração AGP0 |
| Imobilizador | Sem PATS (confirmado no chicote) |
| Ordem de ignição | 1-3-4-2 |
| Rotação | Roda fônica 36-1 |
| Ignição | Bobina dupla sem módulo, centelha perdida (pares 1-4 e 2-3) |

## Documentos

### [Guia: testar a central EEC-V e instalar a wideband](guia%20como%20instalar%20wideband%20e%20verificar%20chicote.pdf)

O guia que foi seguido antes dos testes, para conferir o chicote pino a pino com o multímetro.

- Como soltar o conector da central e a vista frontal do conector de 60 pinos
- Teste de continuidade, das massas e da alimentação
- Tabela de pinos para conferir, com as colunas "com PATS" e "sem PATS"
- Funções que a EEC-V também comanda (ventoinhas, conta-giros, A/C, painel) e que precisam de um plano com a FT450
- Valores de resistência de referência dos componentes e a curva dos sensores de temperatura
- Ligação da WB-O2 Nano, instalação da sonda no escape e primeira partida
- Checklist final e próximos passos

### [Relatório após verificação do chicote](relatório%20após%20verificação%20do%20chicote.pdf)

O resultado dos testes feitos em 24/12/2026, com a central desconectada.

- Confirma que o carro é **sem PATS** e que a pinagem do diagrama do Ka 1.0 Rocam vale para o 1.6
- Tabela com todos os pinos verificados (injetores 51/52/33/34, bobina 58/59, rotação 56/55, fase 24/30, T-MAP, TPS, temperatura da água, sonda, motor de passo, cânister, relé da bomba e massas)
- Sensor de rotação medido pela central: 397 ohms (referência de 300 a 800)
- Problemas encontrados: encaixe de fusível derretido no circuito da luz do painel (curto) e conexão em V do cânister rachada
- Pendências e próximos passos da Fase 0

### Documentos de referência (`documentos internet/`)

Diagramas de terceiros, baixados da internet, que serviram de fonte para a pinagem.

- [**Injeção eletrônica 1**](documentos%20internet/injeção%20eletronica%201.pdf): diagrama Ciclo "FIC: EEC V - S.F.I. - 60 pins" (Fiesta, Ka e Courier Endura/Zetec), em espanhol. Traz a marcação dos pinos com e sem PATS e uma página com valores de teste dos sensores e atuadores.
- [**Injeção eletrônica 2**](documentos%20internet/injeção%20eletronica%202.pdf): diagrama SETE do Fiesta e Ka 1999 a 2005, motor 1.0 Rocam, sistema EEC-V. É a principal fonte da pinagem usada no guia e no relatório.

## Próximos passos

1. Soldar a bucha M18x1,5 e instalar a sonda da wideband
2. Anotar o lambda com a EEC-V original (lenta, cruzeiro e plena carga)
3. Fazer o teste de compressão dos 4 cilindros
4. Comprar o material da Fase 1: FT450, SparkPRO-2, relés, conector macho da EEC-V, lâmpada de ponto e mangueira para o MAP interno
