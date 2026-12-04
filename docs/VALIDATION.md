# Procedimento de validação — THREE TEN

## Estado geral
V1.0: plotagem observada; matemática independente pendente.
V1.1: protótipo histórico; ocultava plots, mas não isolava os cálculos da sessão.
V1.2: compilada com sucesso pelo usuário no Profit One; verificação inicial aprovada pelo usuário.
V1.3: protótipo com histograma criado; compilação e teste visual ainda pendentes.

## Evidência registrada da V1.2
- Em 04/12/2026, o usuário informou: "JÁ COMPILEI. ESTÁ TUDO CERTO."
- Esta confirmação é evidência de compilação bem-sucedida e de verificação inicial satisfatória pelo usuário.
- Não foram fornecidos nesta etapa captura do editor, exportação de valores ou relatório de testes separados para WINFUT e WDOFUT.

## Parâmetros
- Mercado de referência: WINFUT / WDOFUT.
- Abertura: 09:00 (horário da bolsa).
- Gráfico: 60K negócios.
- Input: HoraAbertura(900).

## Matriz V1.2
| ID | Teste | Critério | Estado |
|---|---|---|---|
| V12-S00 | Compilação NTSL | Compilação concluída sem erro no Profit One | Aprovado pelo usuário |
| V12-S01 | Abertura | Regra de início de sessão às 09:00 | Verificação inicial confirmada; evidência detalhada pendente |
| V12-S02 | Isolamento SMA10 | Nenhum fechamento anterior à abertura entra na janela | Verificação inicial confirmada; auditoria numérica pendente |
| V12-S03 | Linha principal | Surge no 10º candle da sessão | Verificação inicial confirmada; evidência detalhada pendente |
| V12-S04 | Linha de sinal | Surge no 25º candle da sessão | Verificação inicial confirmada; evidência detalhada pendente |
| V12-S05 | Pregão seguinte | Contagem reinicia na nova abertura | Pendente |
| V12-S06 | Histórico longo | Busca identifica abertura dentro de 5.000 candles | Pendente |
| V12-S07 | Replay | Valores permanecem estáveis no reprocessamento | Pendente |
| V12-S08 | WINFUT | Teste documentado em gráfico 60K | Pendente de evidência individual |
| V12-S09 | WDOFUT | Teste documentado em gráfico 60K | Pendente de evidência individual |

## Matriz V1.3 — histograma
| ID | Teste | Critério | Estado |
|---|---|---|---|
| V13-H01 | Compilação | Código compila sem erro no Profit One | Aguardando usuário |
| V13-H02 | Tipo do Plot 3 | Plot 3 aparece como histograma | Aguardando usuário |
| V13-H03 | Fórmula | Histograma = Linha310 - LinhaSinal | Aguardando comparação numérica |
| V13-H04 | Cor positiva | Histograma >= 0 aparece verde | Aguardando usuário |
| V13-H05 | Cor negativa | Histograma < 0 aparece vermelho | Aguardando usuário |
| V13-H06 | Aquecimento | Histograma só aparece a partir do candle 25 | Aguardando usuário |
| V13-H07 | Núcleo preservado | Linhas 1 e 2 mantêm os valores da V1.2 | Aguardando comparação |
| V13-H08 | Nível zero | Histograma oscila em torno do nível zero | Aguardando usuário |

## Testes matemáticos independentes
1. Registrar pelo menos 30 fechamentos desde a abertura.
2. Calcular SMA(3) e SMA(10) usando apenas candles da sessão.
3. Subtrair SMA(10) de SMA(3).
4. A partir do 25º candle, calcular a média simples dos 16 valores válidos do oscilador.
5. Calcular H(t) = O(t) - Signal(t).
6. Comparar as três séries com os valores no Profit One.

## Critério de homologação
A V1.3 só será considerada aprovada após compilação, inspeção visual e confirmação de que o histograma não altera as duas linhas originais. A homologação matemática completa ainda requer comparação numérica independente e testes de sessão em WINFUT e WDOFUT.
