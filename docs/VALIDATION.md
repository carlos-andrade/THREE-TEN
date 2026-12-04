# Procedimento de validação — THREE TEN

## Estado geral
V1.0: plotagem observada; matemática independente pendente.
V1.1: protótipo histórico; ocultava plots, mas não isolava os cálculos da sessão.
V1.2: **compilada com sucesso pelo usuário no Profit One; usuário confirmou que está tudo certo na verificação inicial.** A validação matemática independente e a documentação de testes específicos por ativo permanecem pendentes.

## Evidência registrada
- Em 04/12/2026, o usuário informou: "JÁ COMPILEI. ESTÁ TUDO CERTO."
- Esta confirmação é evidência de compilação bem-sucedida e de verificação inicial satisfatória pelo usuário.
- Não foram fornecidos nesta etapa captura do editor, exportação de valores ou relatório de testes separados para WINFUT e WDOFUT. Não declarar esses ensaios individuais como documentados.

## Parâmetros V1.2
- Mercado de referência: WINFUT / WDOFUT.
- Abertura: 09:00 (horário da bolsa).
- Gráfico: 60K negócios.
- Input: HoraAbertura(900).

## Matriz de validação
| ID | Teste | Critério | Estado |
|---|---|---|---|
| V12-S00 | Compilação NTSL | Compilação concluída sem erro no Profit One, conforme confirmação do usuário | **Aprovado pelo usuário** |
| V12-S01 | Abertura | Regra de início de sessão às 09:00 | Verificação inicial confirmada pelo usuário; evidência detalhada pendente |
| V12-S02 | Isolamento SMA10 | Nenhum fechamento anterior à abertura entra na janela | Verificação inicial confirmada pelo usuário; auditoria numérica pendente |
| V12-S03 | Linha principal | Surge no 10º candle da sessão | Verificação inicial confirmada pelo usuário; evidência detalhada pendente |
| V12-S04 | Linha de sinal | Surge no 25º candle da sessão | Verificação inicial confirmada pelo usuário; evidência detalhada pendente |
| V12-S05 | Pregão seguinte | Contagem reinicia na nova abertura, inclusive após sessão estendida | Pendente de evidência específica |
| V12-S06 | Histórico longo | Busca identifica abertura dentro do limite de 5.000 candles | Pendente |
| V12-S07 | Replay | Valores permanecem estáveis no reprocessamento | Pendente |
| V12-S08 | WINFUT | Teste documentado em gráfico 60K | Pendente de evidência individual |
| V12-S09 | WDOFUT | Teste documentado em gráfico 60K | Pendente de evidência individual |

## Testes matemáticos independentes
1. Registrar pelo menos 30 fechamentos desde a abertura.
2. Calcular SMA(3) e SMA(10) usando apenas candles da sessão.
3. Subtrair SMA(10) de SMA(3).
4. A partir do 25º candle, calcular a média simples dos 16 valores válidos do oscilador.
5. Comparar com as linhas no Profit One.

## Critérios restantes para homologação matemática completa
A compilação e a verificação inicial visual foram aprovadas pelo usuário. A homologação matemática completa ainda requer comparação numérica independente, teste do reinício em pregões subsequentes e evidências individualizadas de WINFUT e WDOFUT.
