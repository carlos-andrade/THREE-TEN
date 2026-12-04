# Especificação — THREE TEN

## 1. Identificação
- Plataforma: Profit One
- Linguagem: NTSL
- Gráfico: 60K negócios
- Mercado de referência: WINFUT / WDOFUT
- Abertura configurada: 09:00, horário da bolsa (BRT)

## 2. Fórmulas do núcleo
O(t) = SMA3(Close) - SMA10(Close)

Signal(t) = SMA16(O)

Todas as médias são simples/aritméticas. A linha de sinal usa 16 valores válidos do oscilador.

## 3. Histograma — V1.3
H(t) = O(t) - Signal(t)

- Plot 3 representa a diferença entre a linha principal e a linha de sinal.
- Histograma positivo ou igual a zero: verde.
- Histograma negativo: vermelho.
- O histograma começa a ser exibido quando a linha de sinal estiver válida, a partir do 25º candle da sessão.
- O histograma é uma visualização derivada; não altera as fórmulas originais 3-10-16.
- Não é, nesta etapa, um sinal automático de compra ou venda.

## 4. Regra de sessão
- Parâmetro: HoraAbertura(900).
- TimeExchange() retorna a hora do candle no fuso da bolsa no formato HHMM.
- A abertura é identificada quando a hora do candle é igual ou posterior à referência e a barra anterior está antes da referência ou pertence a outra data.
- A contagem de candles é reconstruída retrospectivamente em cada candle avaliado.
- As somas de fechamento são limitadas aos candles da sessão atual.
- A cada nova data de pregão, a contagem reinicia no primeiro candle com horário de abertura igual ou posterior a 09:00.
- Todos os cálculos e todos os plots devem iniciar na sessão atual; nenhum plot deve ser exibido antes da abertura.
- A linha zero também é um plot condicionado à sessão, não uma linha horizontal global.
- É proibido utilizar fechamentos, valores do oscilador ou valores da linha de sinal do pregão anterior nas séries do dia atual.
- A linha principal, a linha de sinal e o histograma são reconstruídos exclusivamente com candles da sessão atual.
- A linha zero (Plot 4) só é exibida a partir do primeiro candle da sessão atual.
- A leitura de Date[] e TimeExchange[] de barras anteriores serve exclusivamente para localizar a fronteira temporal da sessão; preços e valores derivados anteriores nunca entram nos cálculos atuais.

### Aquecimento
- Candles 1 a 9: linha principal oculta.
- Candle 10: primeira linha principal válida.
- Candles 10 a 24: linha principal válida; sinal e histograma ocultos.
- Candle 25: primeiro sinal e histograma válidos.

## 5. Gráfico de 60K negócios
Os períodos 3, 10 e 16 representam candles de 60K negócios, não minutos. A contagem também é feita em candles.

## 6. Componentes e exclusões
- Linha principal: SMA(3) menos SMA(10).
- Linha de sinal: SMA(16) da linha principal.
- Histograma V1.3: oscilador menos sinal.
- Linha zero: referência visual.
- Não incluir filtros, sinais operacionais ou envio de ordens no núcleo.

## 7. Limitações e validação
- Busca retrospectiva limitada a 5.000 candles.
- A regra considera 09:00 como referência fixa; ajustes de sessão devem ser refletidos no parâmetro.
- A identificação depende de TimeExchange[] e Date[] coerentes no histórico.
- O carimbo temporal da primeira barra às 09:00 precisa ser confirmado no Profit One em gráfico atemporal de 60K.
- V1.2 foi compilada e teve verificação inicial aprovada pelo usuário.
- V1.3 é protótipo criado; ainda depende de compilação e teste visual no Profit One.
- A homologação matemática independente permanece pendente.

## 8. Critério de fidelidade
Comparar as séries com cálculo independente, usando os mesmos fechamentos, janelas e convenção de inicialização. A inclusão do histograma não pode alterar os valores das duas linhas originais.
