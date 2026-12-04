# THREE TEN — Linda Raschke

Projeto de estudo e desenvolvimento do oscilador 3-10 associado a Linda Bradford Raschke, com implementação em NTSL para Profit One.

> Estado: V1.2 compilada com sucesso pelo usuário e com verificação inicial aprovada em 04/12/2026. V1.3 criada como protótipo com histograma; compilação e validação no Profit One ainda pendentes. A homologação matemática independente da V1.2 permanece em aberto.

## Especificação matemática
- Oscilador: O(t) = SMA3(Close) - SMA10(Close).
- Sinal: S(t) = SMA16(O).
- Histograma V1.3: H(t) = O(t) - S(t).
- Todas as médias são simples/aritméticas.

## Regra de sessão
- Mercado de referência: WINFUT / WDOFUT.
- Abertura: 09:00 (horário da bolsa).
- Parâmetro: HoraAbertura(900).
- A contagem começa no primeiro candle cuja hora de abertura seja igual ou posterior a 09:00, identificado em conjunto com a barra anterior e a data.
- Linha principal no 10º candle; linha de sinal e histograma no 25º.
- As janelas são limitadas aos candles da sessão atual.

## Contexto de gráfico
No gráfico de 60K negócios, os períodos 3, 10 e 16 representam candles de 60K negócios, não minutos.

## Estrutura
- docs/SPECIFICATION.md: especificação funcional e matemática.
- docs/VALIDATION.md: procedimento e matriz de validação.
- CHANGELOG.md: histórico de versões.
- src/ntsl/LBR_310_OSCILLATOR_V1_0.src: baseline contínua.
- src/ntsl/LBR_310_OSCILLATOR_V1_1.src: protótipo histórico com reinício por data.
- src/ntsl/LBR_310_OSCILLATOR_V1_2.src: versão compilada, com abertura de sessão às 09:00.
- src/ntsl/LBR_310_OSCILLATOR_V1_3.src: protótipo com histograma.

## Estado de validação
| Versão | Estado |
|---|---|
| V1.0 | Plotagem observada; matemática independente pendente |
| V1.1 | Limitação lógica conhecida; não homologada |
| V1.2 | Compilada e verificação inicial aprovada pelo usuário; homologação matemática independente pendente |
| V1.3 | Protótipo criado; compilação e teste visual pendentes |

## Regras
1. Preservar versões anteriores.
2. Não alterar a matemática 3-10-16 sem nova versão.
3. Não incluir filtros, sinais operacionais ou automação de ordens no núcleo.
4. Não declarar testes independentes sem evidência.
5. Documentar toda correção e teste.

## Próximo marco
Testar V1.3 no Profit One, confirmar histograma, coloração, nível zero e preservação das linhas originais. Depois realizar comparação numérica independente e testes de reinício em pregões subsequentes, WINFUT e WDOFUT.
