# Especificação — THREE TEN

## 1. Identificação
- Plataforma: Profit One
- Linguagem: NTSL
- Gráfico: 60K negócios
- Mercado de referência: WINFUT / WDOFUT
- Abertura configurada: 09:00, horário da bolsa (BRT)

## 2. Fórmulas
O(t) = SMA3(Close) - SMA10(Close)
Signal(t) = SMA16(O)
Todas as médias são simples/aritméticas. A linha de sinal usa 16 valores válidos do oscilador.

## 3. Regra de sessão — V1.2
- Parâmetro: HoraAbertura(900).
- TimeExchange() retorna a hora do candle no fuso da bolsa no formato HHMM.
- A abertura é identificada quando a hora do candle é igual ou posterior à referência e a barra anterior está antes da referência ou pertence a outra data.
- A contagem de candles é reconstruída retrospectivamente em cada candle avaliado.
- As somas de fechamento são limitadas aos candles da sessão atual; não se utiliza Media() contínua nas janelas principais.

### Aquecimento
- Candles 1 a 9: linha principal oculta.
- Candle 10: primeira linha principal válida.
- Candles 10 a 24: linha principal válida; sinal oculto.
- Candle 25: primeiro sinal válido, média simples dos 16 osciladores válidos.

## 4. Gráfico de 60K negócios
Os períodos 3, 10 e 16 representam candles de 60K negócios, não minutos. A contagem também é feita em candles.

## 5. Componentes e exclusões
- Linha principal: SMA(3) menos SMA(10).
- Linha de sinal: SMA(16) da linha principal.
- Linha zero: referência visual.
- Não incluir filtros, sinais operacionais ou envio de ordens no núcleo.

## 6. Limitações e validação
- Busca retrospectiva limitada a 5.000 candles.
- A regra considera 09:00 como referência fixa; ajustes de sessão devem ser refletidos no parâmetro.
- A identificação depende de TimeExchange[] e Date[] coerentes no histórico.
- Manual NTSL 4.4: TimeExchange() retorna a hora do candle no fuso da bolsa; séries aceitam indexação histórica; FOR e WHILE são estruturas suportadas.
- O carimbo temporal da primeira barra às 09:00 precisa ser confirmado no Profit One em gráfico atemporal de 60K.
- Fonte não compilada nem homologada nesta etapa.

## 7. Critério de fidelidade
Comparar as duas séries com cálculo independente, usando os mesmos fechamentos, janelas e convenção de inicialização.
