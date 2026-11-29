# THREE TEN — Linda Raschke

Projeto de estudo, especificação e desenvolvimento do oscilador **3-10** associado a Linda Bradford Raschke, com implementação em NTSL para Profit One.

> **Estado atual:** V1.0 é um protótipo. Ainda não foi compilado nem homologado no Profit One.

## Objetivo

Construir uma implementação fiel do cálculo 3-10-16, validar sua matemática e seu comportamento no Profit One e manter o código-fonte e a documentação versionados.

## Especificação matemática

Seja (C_t) o preço de fechamento do candle (t):

- **Oscilador principal:** (O_t = SMA_3(C)_t - SMA_{10}(C)_t)
- **Linha de sinal:** (S_t = SMA_{16}(O)_t)

As médias utilizadas são aritméticas simples (SMA), aplicadas ao fechamento. A linha de sinal é a média simples de 16 valores da série do oscilador, não do preço de fechamento.

## Contexto de gráfico

O usuário utiliza gráficos de 60K negócios. Nesse contexto, os períodos 3, 10 e 16 representam candles do gráfico de 60K negócios, e não minutos ou outra unidade temporal fixa.

## Estrutura

- `docs/SPECIFICATION.md`: especificação funcional e matemática.
- `docs/VALIDATION.md`: procedimento e matriz de validação.
- `CHANGELOG.md`: histórico de versões.
- `src/ntsl/LBR_310_OSCILLATOR_V1_0.src`: protótipo NTSL V1.0.

## Estado de validação

| Etapa | Estado |
|---|---|
| Especificação matemática | Definida |
| Fonte NTSL V1.0 | Registrada como protótipo |
| Compilação no Profit One | Pendente |
| Validação numérica independente | Pendente |
| Validação visual no gráfico | Pendente |
| Homologação | Pendente |

## Regras de desenvolvimento

1. Preservar a V1.0 como referência histórica.
2. Não alterar a matemática do 3-10 original sem criar uma versão distinta e documentar a alteração.
3. Não incluir filtros, sinais operacionais, automação de ordens ou indicadores adicionais no núcleo original.
4. Não declarar compilação ou homologação sem evidência obtida no Profit One.
5. Toda correção deve ter justificativa, versão e teste correspondente.

## Próximo marco

Compilar a V1.0 no Profit One e registrar integralmente o resultado, inclusive mensagens de erro. A primeira questão técnica a observar é a aceitação de `Media(16, Linha310)`, isto é, uma variável calculada usada como série de entrada da média.
