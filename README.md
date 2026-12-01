# THREE TEN — Linda Raschke

Projeto de estudo e desenvolvimento do oscilador 3-10 associado a Linda Bradford Raschke, com implementação em NTSL para Profit One.

> Estado: V1.0 baseline com plotagem observada; V1.1 protótipo histórico com reinício incompleto; V1.2 candidata a teste, com contagem a partir das 09:00 e cálculo isolado por sessão. Nenhuma versão está homologada matematicamente.

## Especificação matemática
- Oscilador: O(t) = SMA3(Close) - SMA10(Close).
- Sinal: S(t) = SMA16(O).
- Médias simples/aritméticas.
- O sinal usa 16 valores válidos do oscilador.

## Regra de sessão — V1.2
- Mercado: WINFUT / WDOFUT.
- Abertura: 09:00 (BRT / horário da bolsa).
- Parâmetro: HoraAbertura(900).
- A contagem começa no primeiro candle cuja hora de abertura seja igual ou posterior a 09:00, identificado em conjunto com a barra anterior e a data.
- Linha principal no 10º candle; linha de sinal no 25º.
- As janelas são limitadas aos candles da sessão atual.

## Contexto de gráfico
No gráfico de 60K negócios, os períodos 3, 10 e 16 representam candles de 60K negócios, não minutos.

## Estrutura
- docs/SPECIFICATION.md: especificação funcional e matemática.
- docs/VALIDATION.md: procedimento e matriz de validação.
- CHANGELOG.md: histórico de versões.
- src/ntsl/LBR_310_OSCILLATOR_V1_0.src: baseline contínua.
- src/ntsl/LBR_310_OSCILLATOR_V1_1.src: protótipo histórico com reinício por data.
- src/ntsl/LBR_310_OSCILLATOR_V1_2.src: candidata com reinício às 09:00.

## Estado de validação
| Versão | Estado |
|---|---|
| V1.0 | Plotagem observada; matemática independente pendente |
| V1.1 | Limitação lógica conhecida; não homologada |
| V1.2 | Fonte registrada; aguarda compilação e testes no Profit One |

## Regras
1. Preservar versões anteriores.
2. Não alterar a matemática 3-10-16 sem nova versão.
3. Não incluir filtros, sinais operacionais ou automação de ordens no núcleo.
4. Não declarar compilação ou homologação sem evidência do Profit One.
5. Documentar toda correção e teste.

## Próximo marco
Compilar a V1.2 e validar abertura às 09:00, linha principal no 10º candle e sinal no 25º, primeiro em WINFUT e depois em WDOFUT.
