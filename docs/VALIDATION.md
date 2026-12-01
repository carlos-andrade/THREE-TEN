# Procedimento de validação — V1.0

## Estado

**VALIDAÇÃO PARCIAL.** Em 01/12/2026, o usuário informou que o indicador plotou no Profit One e forneceu captura do painel com as duas linhas e a referência zero. Isso comprova a aplicação visual e indica compilação bem-sucedida. A matemática ainda não foi confrontada com cálculo independente; portanto, a V1.0 continua sendo protótipo não homologado.

## 1. Preparação

1. Abrir o Profit One.
2. Abrir o editor de indicadores (não o editor de estratégias de execução).
3. Criar um indicador novo.
4. Nomear como `LBR_310_OSCILLATOR_V1_0`.
5. Colar o conteúdo de `src/ntsl/LBR_310_OSCILLATOR_V1_0.src`.
6. Antes da compilação, confirmar que o código está integralmente copiado.

## 2. Compilação

1. Acionar a compilação.
2. Registrar se houve sucesso ou erro.
3. Em caso de erro, guardar a mensagem integral e a linha indicada.
4. Não modificar a fórmula para contornar erro de sintaxe.

### Ponto técnico prioritário

Verificar a expressão:

```pascal
LinhaSinal := Media(16, Linha310);
```

É necessário confirmar se a NTSL aceita a variável calculada `Linha310` como série de entrada de `Media`. Se houver rejeição, pesquisar a representação correta de uma série derivada na NTSL. Não substituir por `Media(16, Close)`, pois isso seria matematicamente diferente.

## 3. Aplicação ao gráfico

Após compilação bem-sucedida:

1. Aplicar o indicador ao gráfico.
2. Testar no tipo de gráfico usado na operação; no contexto do projeto, gráfico de 60K negócios.
3. Confirmar a presença das duas linhas e da referência horizontal em zero.
4. Observar o comportamento com histórico curto e com histórico suficiente.

## 4. Verificação matemática independente

Para cada candle com janelas completas:

1. Calcular a média aritmética dos últimos 3 fechamentos.
2. Calcular a média aritmética dos últimos 10 fechamentos.
3. Subtrair SMA(10) de SMA(3).
4. Calcular a média aritmética dos últimos 16 valores válidos dessa diferença.
5. Comparar os resultados com as duas séries mostradas no Profit One.

Utilizar os mesmos dados, ordem temporal e convenção de inicialização da plataforma. Registrar tolerância numérica, se necessária.

## 5. Matriz de testes

| ID | Teste | Critério de aprovação | Estado |
|---|---|---|---|
| T01 | Compilação NTSL | Sem erros | Evidência indireta: indicador aplicado e plotado, conforme confirmação do usuário em 01/12/2026 |
| T02 | Media sobre variável calculada | Compila e calcula como série | Parcial: linha de sinal plotada; cálculo independente pendente |
| T03 | Linha principal | SMA(3) menos SMA(10) | Pendente |
| T04 | Linha de sinal | SMA(16) do oscilador | Pendente |
| T05 | Referência zero | Visível no painel | Aprovado visualmente pela captura de 01/12/2026 |
| T06 | Inicialização | Sem valores prematuros ou distorcidos | Pendente |
| T07 | Atualização de candle | Séries atualizam corretamente | Pendente |
| T08 | Comparação independente | Valores coincidentes dentro da tolerância | Pendente |
| T09 | Persistência visual | Indicador mantém plotagem no gráfico | Parcial: plotagem observada em uma captura; persistência ainda não testada |

## 6. Evidências a guardar

### Evidência registrada em 01/12/2026

O usuário confirmou que o indicador plotou no Profit One. A captura apresentada mostra a linha principal azul, a linha de sinal laranja e a linha horizontal zero. Esta evidência valida a exibição das séries, mas não demonstra, por si só, a exatidão numérica dos cálculos.


- Captura do editor com código e resultado da compilação.
- Mensagem de erro integral, quando aplicável.
- Captura do indicador aplicado ao gráfico.
- Dados de fechamento usados na comparação.
- Planilha ou script de cálculo independente.
- Resultado por teste, com data e versão.

## 7. Regras de decisão

- Erro de sintaxe: corrigir em nova versão técnica, preservando V1.0.
- Divergência matemática: investigar fórmula, série de entrada, janela e inicialização; não homologar.
- Falha visual: investigar plotagem e configuração, sem alterar o cálculo.
- Aprovação: todos os testes obrigatórios concluídos e evidências registradas.

A compilação foi indicada pelo usuário ao confirmar a plotagem no Profit One. A captura comprova o resultado visual observado, mas não substitui a comparação numérica independente nem a validação de atualização e inicialização.


## 8. Validação do reinício por pregão — V1.1

### Regra esperada

A V1.1 utiliza a data do candle como chave do pregão. O aquecimento é isolado por data:

- Barras 1 a 9: linha principal não deve ser exibida.
- Barra 10: primeira linha principal válida (SMA3 e SMA10 com dados da data atual).
- Barras 10 a 24: linha principal válida; linha de sinal ainda não deve ser exibida.
- Barra 25: primeira linha de sinal válida (16 valores do oscilador, cada um baseado em janelas válidas do pregão atual).

### Testes específicos

| ID | Teste | Critério | Estado |
|---|---|---|---|
| S01 | Início de nova data | Nenhuma linha herda dados da data anterior | Pendente |
| S02 | Aquecimento da linha principal | Surge na 10ª barra da data | Pendente |
| S03 | Aquecimento da linha de sinal | Surge na 25ª barra da data | Pendente |
| S04 | Pregão seguinte | Reinicia novamente o aquecimento | Pendente |
| S05 | Sessão do ativo | Date do Profit corresponde à fronteira do pregão desejado | Pendente |

### Observação técnica

O manual NTSL 4.4 descreve Date() como a data do candle analisado, acesso histórico por indexação e NoPlot() para remover um plot. A V1.1 utiliza essas capacidades. A compilação e o comportamento real precisam ser confirmados no Profit One.

A V1.1 foi criada como protótipo separado. A V1.0 não deve ser substituída.
