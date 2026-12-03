# Detecção de áudios falsos com Machine Learning

## O projeto

O objetivo é classificar gravações de voz como **legítimas** (`bonafide`) ou
**falsas** (`spoof`) a partir de características acústicas extraídas do áudio,
usando algoritmos clássicos de Machine Learning.

## Por que isso importa

Ferramentas de síntese de fala (TTS) e de conversão de voz já conseguem imitar
a voz de uma pessoa a partir de poucos minutos de gravação. Com isso, um
golpista pode **se passar por outra pessoa**:

- ligar para um familiar pedindo dinheiro;
- autorizar transações em nome de um executivo;
- enganar sistemas de autenticação por voz;
- espalhar declarações falsas atribuídas a figuras públicas.

Detectores automáticos ajudam a identificar esses áudios antes que causem dano.

## Dataset e ferramentas

- **Dataset:** ASVspoof 5, referência acadêmica em detecção de voz falsificada
  ([fonte original](https://zenodo.org/records/14498691), cópia no
  [Kaggle](https://www.kaggle.com/datasets/ulianazb/asvspoof-2024)). Usamos
  uma amostra balanceada do conjunto `dev`:
  - 200 áudios a 16 kHz: 100 legítimos e 100 falsos;
  - os falsos vêm de 8 sistemas de geração (ataques A09–A16), cerca de 12 cada;
  - a amostra foi sorteada com semente 42.
- **Ferramentas:**
  - Python 3.11;
  - **librosa** para ler o áudio e extrair as features;
  - NumPy, pandas e SciPy para cálculo e organização dos dados;
  - **scikit-learn** para os modelos e a validação;
  - matplotlib para os gráficos;
  - Jupyter para o notebook.

## Features

As features foram escolhidas a partir de uma revisão da literatura de
anti-spoofing e calculadas **apenas nos trechos com fala**. Assim, as pausas
não distorcem as medidas.

| Família | Colunas | Por que usar |
| --- | --- | --- |
| Sinal e espectro básicos | 5 | Energia (RMS), cruzamentos por zero, centroide espectral (média e desvio) e largura de banda. A fala sintética tende a soar mais “abafada”, com menos agudos. |
| Dinâmica do pitch | 2 | Velocidade de variação do pitch, em semitons por segundo. Vozes sintéticas tendem a ter entonação mais “reta”. |
| Estatísticas de F0 | 4 | Desvio, faixa e inclinação do pitch, e fração de trechos com voz. Medem a variedade da entonação. |
| Espectrais extras | 6 | Rolloff, planicidade, contraste e fluxo espectral. Descrevem a forma do espectro e como ela muda ao longo do tempo. |
| Energia por sub-banda | 10 | Energia relativa em 5 faixas, de 0 a 8 kHz. Os geradores costumam deixar artefatos nas frequências altas. |
| LFCC | 39 | Coeficientes cepstrais em escala linear, com seus deltas. É a feature clássica mais forte da literatura de detecção de voz falsificada. |

Duração, amplitude máxima e medidas de silêncio ficaram **fora** dos modelos.
São “atalhos” do dataset, não sinais de falsificação, e foram usadas apenas
como controle.

As features foram agrupadas em conjuntos crescentes para medir quanto cada
família acrescenta:

- **A:** as 9 features originais;
- **B:** as 7 features corrigidas;
- **C:** B + espectrais extras, sub-bandas e F0, com 27 colunas;
- **D:** C + LFCC, com 66 colunas.

## Algoritmos

- Regressão logística
- SVM com kernel RBF
- Random Forest
- GMM por classe

## Avaliação

- **Validação cruzada** estratificada, com 5 partes, **agrupada por falante**
  (o mesmo falante nunca fica no treino e no teste ao mesmo tempo). Ela foi
  repetida 10 vezes, somando 50 testes por combinação.
- **Métricas:**
  - **EER (taxa de erro igual):** a taxa de erro no limite de decisão em que
    os falsos alarmes se igualam aos falsos aceites. Menor é melhor; 50%
    equivale ao acaso.
  - **ROC-AUC:** a probabilidade de um áudio falso receber uma nota de
    suspeita maior que a de um legítimo. Maior é melhor; 0,5 equivale ao acaso.
  - **Acurácia balanceada:** a média dos acertos em cada classe.

## Melhores resultados (top 3)

Valores em média ± desvio padrão nos 50 testes, ordenados pela ROC-AUC:

| # | Features | Modelo | EER | ROC-AUC | Acurácia balanceada |
| --- | --- | --- | --- | --- | --- |
| 1 | D (66 colunas, com LFCC) | SVM RBF | **12,0% ± 5,6** | **0,921 ± 0,042** | 86,6% ± 7,4 |
| 2 | D (66 colunas, com LFCC) | Regressão logística | 13,6% ± 7,2 | 0,910 ± 0,054 | 85,0% ± 5,0 |
| 3 | D (66 colunas, com LFCC) | Random Forest | 13,5% ± 6,4 | 0,907 ± 0,053 | 87,0% ± 4,9 |

Para comparação, as 9 features originais (A) ficaram entre 36% e 46% de EER,
conforme o modelo. O conjunto **C**, sem LFCC, chegou a 27% com o SVM. O LFCC
foi, de longe, a família mais importante.

**Limitação:** os mesmos sistemas de geração aparecem no treino e no teste, e
a amostra é pequena. Por isso, os resultados indicam bom desempenho contra
geradores **conhecidos**, mas não garantem o mesmo contra geradores novos.

Detalhes completos estão no notebook `asvspoof_extracao_features.ipynb`.
