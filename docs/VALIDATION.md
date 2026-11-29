# Procedimento de validação — V1.0

## Estado

**PENDENTE.** O indicador ainda não foi compilado no Profit One. Nenhum teste de plataforma foi aprovado.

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
| T01 | Compilação NTSL | Sem erros | Pendente |
| T02 | Media sobre variável calculada | Compila e calcula como série | Pendente |
| T03 | Linha principal | SMA(3) menos SMA(10) | Pendente |
| T04 | Linha de sinal | SMA(16) do oscilador | Pendente |
| T05 | Referência zero | Visível no painel | Pendente |
| T06 | Inicialização | Sem valores prematuros ou distorcidos | Pendente |
| T07 | Atualização de candle | Séries atualizam corretamente | Pendente |
| T08 | Comparação independente | Valores coincidentes dentro da tolerância | Pendente |
| T09 | Persistência visual | Indicador mantém plotagem no gráfico | Pendente |

## 6. Evidências a guardar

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

A compilação local no Profit One depende da execução pelo usuário. A documentação e o repositório não substituem essa evidência.
