# Procedimento de validação — THREE TEN

## Estado geral
V1.0: plotagem observada; matemática independente pendente.
V1.1: protótipo histórico; ocultava plots, mas não isolava os cálculos da sessão.
V1.2: candidata a teste de reinício às 09:00 em WINFUT/WDOFUT; ainda não compilada nem homologada.

## Parâmetros V1.2
- Mercado: WINFUT / WDOFUT.
- Abertura: 09:00 (BRT / horário da bolsa).
- Gráfico: 60K negócios.
- Input: HoraAbertura(900).

## Testes de sessão
| ID | Teste | Critério | Estado |
|---|---|---|---|
| V12-S01 | Abertura | Contagem inicia no primeiro candle com abertura às 09:00 ou posterior, conforme carimbo do Profit | Pendente |
| V12-S02 | Isolamento SMA10 | Nenhum fechamento anterior à abertura entra na janela | Pendente |
| V12-S03 | Linha principal | Surge no 10º candle da sessão | Pendente |
| V12-S04 | Linha de sinal | Surge no 25º candle da sessão | Pendente |
| V12-S05 | Pregão seguinte | Contagem reinicia na nova abertura, inclusive após sessão estendida | Pendente |
| V12-S06 | Histórico longo | Busca identifica abertura dentro do limite de 5.000 candles | Pendente |
| V12-S07 | Replay | Valores permanecem estáveis no reprocessamento | Pendente |
| V12-S08 | WINFUT | Teste em gráfico 60K | Pendente |
| V12-S09 | WDOFUT | Teste em gráfico 60K | Pendente |

## Testes matemáticos
1. Registrar pelo menos 30 fechamentos desde a abertura.
2. Calcular SMA(3) e SMA(10) usando apenas candles da sessão.
3. Subtrair SMA(10) de SMA(3).
4. A partir do 25º candle, calcular a média simples dos 16 valores válidos do oscilador.
5. Comparar com as linhas no Profit One.

## Evidências necessárias
- Captura do editor com compilação bem-sucedida.
- Captura do gráfico no início do pregão.
- Dados de pelo menos 30 candles, com data, hora de abertura e fechamento.
- Comparação independente das duas séries.
- Repetição em WINFUT e WDOFUT.

## Critérios de homologação
Compilação sem erros; fronteira das 09:00 confirmada; ausência de candles anteriores nas janelas; primeira linha principal no 10º candle; sinal no 25º; comparação numérica independente; testes nos dois ativos.

## Limitação histórica
V1.1 usava Date para ocultar os plots, mas Media() continuava calculando sobre a série contínua. Não atende ao isolamento real da sessão. V1.2 foi escrita para limitar as somas à sessão, mas depende de compilação e testes no Profit One.
