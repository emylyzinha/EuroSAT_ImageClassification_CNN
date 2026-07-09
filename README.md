# 🛰️ EuroSAT Image Classification using CNN

Projeto de **classificação de imagens de sensoriamento remoto** utilizando **Redes Neurais Convolucionais (CNNs)** para identificar diferentes tipos de cobertura terrestre a partir de imagens de satélite.

O projeto explora um pipeline completo de **Processamento Digital de Imagens + Deep Learning**, incluindo técnicas de melhoria visual, construção de arquiteturas CNN e avaliação comparativa entre modelos.

---

## 📌 Objetivo

Desenvolver um modelo capaz de classificar imagens do dataset **EuroSAT** em diferentes categorias de uso e cobertura do solo, analisando o impacto de técnicas de pré-processamento e melhorias arquiteturais no desempenho da rede neural.

---

# 🗂️ Dataset

Foi utilizado o dataset **EuroSAT**, criado a partir de imagens RGB do satélite Sentinel-2.

O conjunto possui:

- **27.000 imagens**
- Resolução: **64x64 pixels**
- **10 classes de cobertura terrestre**

Classes utilizadas:

```
AnnualCrop
Forest
HerbaceousVegetation
Highway
Industrial
Pasture
PermanentCrop
Residential
River
SeaLake
```

Dataset disponível em:

https://github.com/phelber/eurosat

---

# 🔬 Pipeline Desenvolvido

O projeto foi dividido nas seguintes etapas:

```
Dataset EuroSAT
        |
        ↓
Carregamento e normalização das imagens
        |
        ↓
Divisão dos dados
(70% treino | 15% validação | 15% teste)
        |
        ↓
Pré-processamento das imagens
        |
        ↓
Treinamento das CNNs
        |
        ↓
Avaliação e comparação dos modelos
```

---

# 🖼️ Pré-processamento das Imagens

Para melhorar a qualidade das imagens e simular condições reais de aquisição por sensores, foi desenvolvido um pipeline de processamento:

## 1. Salt & Pepper Noise

Adição artificial de ruído para simular possíveis degradações durante a captura.

## 2. Gaussian Blur

Aplicação de filtro espacial para redução de ruídos mantendo características importantes.

## 3. CLAHE (Contrast Limited Adaptive Histogram Equalization)

Realce adaptativo de contraste para melhorar detalhes locais das imagens.

## 4. Top-Hat Morphological Filtering

Operação morfológica utilizada para destacar estruturas finas e bordas.

Pipeline final:

```
Imagem Original
        ↓
Salt & Pepper Noise
        ↓
Gaussian Blur
        ↓
CLAHE
        ↓
Top-Hat
        ↓
Entrada da CNN
```

---

# 🧠 Arquiteturas CNN Desenvolvidas

Foram implementadas duas versões de Redes Neurais Convolucionais.

---

# Modelo CNN v1 — Arquitetura Inicial

Primeira abordagem utilizando camadas convolucionais tradicionais.

Características:

- 3 blocos convolucionais
- Conv2D
- Batch Normalization
- MaxPooling
- Dropout
- Global Average Pooling
- Dense + Softmax

### Resultado:

| Modelo | Acurácia | F1-Macro |
|---|---:|---:|
| CNN v1 | 49,85% | 46,73% |

### Observações:

O modelo apresentou overfitting, indicando dificuldade de generalização para imagens não vistas durante o treinamento.

---

# Modelo CNN v2 — Arquitetura Melhorada

Segunda versão desenvolvida aplicando melhorias para aumentar a capacidade de generalização.

Melhorias implementadas:

✅ Data Augmentation  
✅ Arquitetura com 4 blocos convolucionais  
✅ SeparableConv2D para redução de parâmetros  
✅ Regularização L2  
✅ Ajuste dinâmico da taxa de aprendizado  
✅ Maior capacidade de extração de características  

### Resultado:

| Modelo | Acurácia | F1-Macro |
|---|---:|---:|
| CNN v2 | 76,32% | 76,06% |

---

# 📊 Comparação dos Modelos

| Modelo | Parâmetros | Accuracy | F1-Macro |
|---|---:|---:|---:|
| CNN v1 | 323.498 | 49,85% | 46,73% |
| CNN v2 | 207.402 | 76,32% | 76,06% |

A CNN v2 apresentou:

- 📈 aumento de aproximadamente **26 pontos percentuais na acurácia**
- 📉 redução no número de parâmetros
- ✅ melhor capacidade de generalização

---

# 📈 Métricas de Avaliação

Os modelos foram avaliados utilizando:

- Accuracy
- F1-Score Macro
- Classification Report
- Matriz de Confusão

O **F1-Score Macro** foi utilizado por considerar igualmente o desempenho de todas as classes, evitando que classes com maior quantidade de exemplos dominassem a avaliação.

---

# 🖼️ Resultados Visuais

O projeto gera:

- Curvas de treinamento e validação
- Matrizes de confusão
- Exemplos de classificações corretas
- Exemplos de classificações incorretas
- Visualização de mapas de características (*feature maps*)

Exemplo de saída:

```
Predição:
Real: Residential
Predito: Residential

Real: Forest
Predito: SeaLake
```

---

# 🛠️ Tecnologias Utilizadas

- Python
- TensorFlow / Keras
- OpenCV
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

---

# 📁 Estrutura do Projeto

```
EuroSAT_ImageClassification_CNN
│
├── EuroSAT_ImageClassification.ipynb
│
├── README.md
│
├── results/
│   ├── pipeline_preprocessamento.png
│   ├── confusion_matrix_v1.png
│   ├── confusion_matrix_v2.png
│   ├── curvas_CNN_v1.png
│   └── curvas_CNN_v2.png
│
└── models/
    └── best_model_v2.keras
```

---

# 🚀 Como Executar

## 1. Clonar o repositório

```bash
git clone https://github.com/emylyzinha/EuroSAT_ImageClassification_CNN.git
```

## 2. Instalar dependências

```bash
pip install tensorflow opencv-python numpy matplotlib scikit-learn
```

## 3. Executar o notebook

Abra:

```
EuroSAT_ImageClassification.ipynb
```

O notebook realiza todo o pipeline:

- Download do dataset
- Pré-processamento
- Treinamento
- Avaliação
- Visualização dos resultados

---

# 📚 Referência

Helber, P., Bischke, B., Dengel, A., & Borth, D.

**EuroSAT: A Novel Dataset and Deep Learning Benchmark for Land Use and Land Cover Classification**

IEEE International Geoscience and Remote Sensing Symposium (IGARSS), 2019.

