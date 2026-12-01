# THREE TEN — Linda Raschke

Projeto de estudo e desenvolvimento do oscilador 3-10 associado a Linda Bradford Raschke, com implementação em NTSL para Profit One.

> Estado: V1.0 é o protótipo de cálculo contínuo, preservado como baseline. V1.1 é um protótipo com reinício por data do pregão, ainda não compilado nem homologado.

## Especificação matemática

- Oscilador principal: O(t) = SMA3(Close) - SMA10(Close).
- Linha de sinal: S(t) = SMA16(O).

As médias são aritméticas simples. A linha de sinal é calculada sobre 16 valores do oscilador, não sobre o fechamento.

## Regra de sessão — V1.1

A V1.1 reinicia o aquecimento a cada mudança da data do candle (Date), sem utilizar candles da data anterior:

- Linha principal só é exibida após 10 candles da mesma data.
- Linha de sinal só é exibida após 25 candles da mesma data.
- Antes de completar as janelas, os plots correspondentes são ocultados com NoPlot.

A regra usa a data atribuída ao candle pelo Profit. Deve ser conferida no ativo e no template de sessão utilizados, especialmente se houver sessão estendida/overnight.

## Contexto de gráfico

O usuário utiliza gráficos de 60K negócios. Nesse contexto, os períodos 3, 10 e 16 representam candles do gráfico de 60K negócios, não minutos.

## Estrutura

- docs/SPECIFICATION.md: especificação funcional e matemática.
- docs/VALIDATION.md: procedimento e matriz de validação.
- CHANGELOG.md: histórico de versões.
- src/ntsl/LBR_310_OSCILLATOR_V1_0.src: protótipo original contínuo, preservado.
- src/ntsl/LBR_310_OSCILLATOR_V1_1.src: protótipo com reinício por data do pregão.

## Estado de validação

| Etapa | Situação |
|---|---|
| V1.0 — plotagem no Profit One | Observada pelo usuário |
| V1.0 — matemática independente | Pendente |
| V1.1 — fonte registrada | Concluído |
| V1.1 — compilação no Profit One | Pendente |
| V1.1 — reinício entre pregões | Pendente |
| Homologação | Pendente |

## Regras de desenvolvimento

1. Preservar versões anteriores como referência histórica.
2. Não alterar a matemática 3-10-16 sem criar versão distinta e documentar a alteração.
3. Não incluir filtros, sinais operacionais ou automação de ordens no núcleo original.
4. Não declarar compilação ou homologação sem evidência do Profit One.
5. Toda correção deve ter justificativa, versão e teste correspondente.

## Próximo marco

Compilar a V1.1 no Profit One e verificar se os plots ficam ocultos no início do pregão, se a linha principal surge após a 10ª barra e se a linha de sinal surge após a 25ª barra.
