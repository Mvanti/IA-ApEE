# Inteligência Artificial Aplicada à Engenharia Elétrica

Índice de consulta dos notebooks das aulas 1 a 24. Os links levam diretamente aos arquivos; utilize a busca do navegador (`Ctrl+F`) para localizar conceitos, algoritmos, funções e exemplos.

## Navegação

- [Sumário das aulas](#sumário-das-aulas)
- [Índice remissivo](#índice-remissivo)
- [Exemplos e bases de dados](#exemplos-e-bases-de-dados)
- [Bibliotecas Python](#bibliotecas-python)

## Sumário das aulas

### Fundamentos de Python, NumPy e regressão

| Aula | Tema | Conteúdos |
| --- | --- | --- |
| [01](IA_Aula_1.ipynb) | **Regressão linear — equação normal** | Aprendizado supervisionado; mínimos quadrados; equação normal; matriz de projeto; bias; transposição, produto e inversão de matrizes; exemplo numérico com três amostras. |
| [02](IA_Aula_2.ipynb) | **Regressão linear — implementação e R²** | Coeficiente de determinação R²; classe LinearRegression; métodos fit e predict; ajuste linear com ruído; visualização; limitações do modelo linear diante de dados quadráticos. |
| [03](IA_Aula_3.ipynb) | **Exercícios de Python e NumPy** | Listas, tuplas e arrays; arange, reshape, shape, dot, trace, eye, vstack, c_ e r_; máscaras booleanas; matrizes aleatórias; transposição e inversão. |
| [04](IA_Aula_4.ipynb) | **Python e NumPy — indexação e operações vetoriais** | Listas aninhadas, append, pop, del, list comprehension; comparação de desempenho entre listas e arrays; slicing, indexação avançada, máscaras booleanas; axis=0 e axis=1; soma, média, desvio padrão e padronização; análise matricial de medições. |

### Aprendizado de máquina clássico e tratamento de dados

| Aula | Tema | Conteúdos |
| --- | --- | --- |
| [05](IA_Aula_5.ipynb) | **KNN — K-Nearest Neighbors** | Classificação e regressão por vizinhos; distância euclidiana; escolha de k; ordenação com sort e lambda; Counter e most_common; implementação manual de knn_predict. |
| [06](IA_Aula_6.ipynb) | **K-means — agrupamento** | Aprendizado não supervisionado; centroides; inicialização, atribuição e atualização de clusters; distância euclidiana; StandardScaler; dados sintéticos e Iris; associação de clusters a classes por maioria. |
| [07](IA_Aula_7.ipynb) | **K-means — método do cotovelo** | Elbow method; distorção e inércia; escolha do número de clusters; KMeans e cdist; identificação dos níveis de amplitude de um sinal PAM-4. |
| [08](IA_Aula_8.ipynb) | **Árvore de decisão** | Pureza, entropia, ganho de informação e índice de Gini; Gini ponderado; escolha de atributos e limiares; exemplo jogar tênis; DecisionTreeClassifier, plot_tree, profundidade e avaliação treino/teste com Iris. |
| [09](IA_Aula_9.ipynb) | **Random Forest** | Ensemble de árvores; bootstrap e seleção aleatória de características; votação e média; classificação Titanic; tratamento de valores ausentes e codificação de sexo; regressão California Housing; acurácia, MSE e R². |
| [10](IA_Aula_10.ipynb) | **Métricas de avaliação** | Acurácia, precisão, recall (sensitividade), F1, matriz de confusão; classificação binária e multiclasse; média macro; classification_report; MAE, MSE e R²; exemplos cães/gatos e Iris. |
| [11](IA_Aula_11.ipynb) | **Pandas — DataFrame** | Criação a partir de dicionários e arrays; seleção de linhas e colunas; loc e iloc; filtragem booleana; info, shape, columns, describe; estatísticas; criação de colunas; read_csv, head e tail; dados de alunos e NBA. |

### Redes neurais densas e otimização

| Aula | Tema | Conteúdos |
| --- | --- | --- |
| [12](IA_Aula_12.ipynb) | **Perceptron** | Neurônio, pesos, bias, função de ativação degrau; regra de atualização; classe Perceptron; portas AND, OR, NAND e XOR; separabilidade linear; regressão com ativação linear; introdução a TensorFlow/Keras e callbacks. |
| [13](IA_Aula_13.ipynb) | **Gradiente descendente e otimizadores** | Função custo e gradiente; taxa de aprendizado; GD, SGD e mini-batches; gradient clipping; Momentum, RMSprop e Adam; médias móveis exponenciais; curvas de nível e trajetórias; comparação com e sem perturbação do gradiente. |
| [14](IA_Aula_14.ipynb) | **Perceptron multicamada — teoria** | Camadas densas, pesos e bias; feedforward; funções linear, sigmoide, tanh e ReLU; exemplo de propagação direta; backpropagation, regra da cadeia e derivadas da perda MSE em relação aos pesos. |
| [15](IA_Aula_15.ipynb) | **Perceptron multicamada — implementação** | Derivadas das funções de ativação; implementação didática NeuralNetwork em NumPy; sigmoide e MSE; propagação direta e retropropagação; solução da porta XOR; curva de perda. |
| [16](IA_Aula_16.ipynb) | **Perceptron multicamada — vetorização** | Inicialização Xavier; operações matriciais na propagação e retropropagação; dimensões de pesos, ativações e gradientes; funções de ativação e perda configuráveis; classificação não linearmente separável; StandardScaler e fronteira de decisão. |
| [17](IA_Aula_17.ipynb) | **Classificação multiclasse — MNIST** | Rede NeuralNetwork vetorizada; softmax; entropia cruzada; derivada softmax + perda; one-hot com np.eye; SGD com mini-batches; pré-processamento de imagens MNIST; predições, erros de classificação e matriz de confusão. |
| [18](IA_Aula_18.ipynb) | **Redes densas com Keras e TensorFlow** | Sequential, Input e Dense; compile, fit e predict; regressão linear e quadrática com uma ou várias camadas; classificação MNIST; previsão de carga PJME_hourly; MinMaxScaler, janelas de 24 horas e horizonte de 6 horas; shuffle e RMSE. |
| [19](IA_Aula_19.ipynb) | **Investigação do treinamento — previsão de carga** | PJME_hourly; comparação de redes iguais com diferentes configurações; shuffle, tamanho de lote, Adam e SGD puro; épocas e learning_rate; curvas de treino e validação; avaliação de previsões por horizonte. |

### Redes convolucionais e recorrentes

| Aula | Tema | Conteúdos |
| --- | --- | --- |
| [20](IA_Aula_20.ipynb) | **CNN — redes convolucionais** | Convolução e correlação cruzada; filtros, kernels, stride e padding; Sobel; mapas de características; camadas convolucionais, pooling, flatten e softmax; treinamento e contagem de parâmetros; Conv2D e MaxPooling2D no MNIST. |
| [21](IA_Aula_21.ipynb) | **RNN — redes recorrentes** | Estado oculto e recorrência; feedforward e BPTT; exemplo escalar em três instantes; implementação SimpleRNN em NumPy; análise de sentimentos básica; tokenização, vocabulário, one-hot e pad_sequences; geração de texto com Keras. |
| [22](IA_Aula_22.ipynb) | **LSTM — Long Short-Term Memory** | Estado da célula e estado oculto; portas de esquecimento, entrada e saída; candidato à memória; BPTT; implementação mínima em NumPy; geração de texto com poems.csv; one-hot, amostragem probabilística e temperatura. |
| [23](IA_Aula_23.ipynb) | **GRU — Gated Recurrent Unit** | Portas de atualização e redefinição; estado candidato; equacionamento e contagem de parâmetros; geração de texto com poems.csv; temperatura; comparação experimental GRU/LSTM em convergência, parâmetros e tempo computacional. |

### Representação de texto e Transformers

| Aula | Tema | Conteúdos |
| --- | --- | --- |
| [24](IA_Aula_24.ipynb) | **Word Embeddings e Transformers** | One-hot e embeddings densos; Word2Vec, KeyedVectors, similaridade e analogias; IMDB com LSTM e embeddings pré-treinados; OOV, padding, congelamento e fine-tuning; codificação posicional senoidal; encoder-decoder; autoatenção, Q/K/V, scores, softmax escalada, multi-head attention, máscara causal e feed-forward. |

## Índice remissivo

Os números indicam as aulas em que o assunto é apresentado ou utilizado em exemplos.

| Assunto | Aulas |
| --- | --- |
| Acurácia | [08](IA_Aula_8.ipynb), [09](IA_Aula_9.ipynb), [10](IA_Aula_10.ipynb), [17](IA_Aula_17.ipynb), [20](IA_Aula_20.ipynb), [24](IA_Aula_24.ipynb) |
| Adam | [13](IA_Aula_13.ipynb), [19](IA_Aula_19.ipynb), [24](IA_Aula_24.ipynb) |
| Agrupamento (clustering) | [06](IA_Aula_6.ipynb), [07](IA_Aula_7.ipynb) |
| Análise de sentimentos | [21](IA_Aula_21.ipynb), [24](IA_Aula_24.ipynb) |
| Arrays (ndarray) | [03](IA_Aula_3.ipynb), [04](IA_Aula_4.ipynb) |
| Árvore de decisão (Decision Tree) | [08](IA_Aula_8.ipynb), [09](IA_Aula_9.ipynb), [10](IA_Aula_10.ipynb) |
| Atenção (attention), autoatenção e multi-head | [24](IA_Aula_24.ipynb) |
| Axis (eixos NumPy) | [04](IA_Aula_4.ipynb) |
| Backpropagation (retropropagação) | [14](IA_Aula_14.ipynb), [15](IA_Aula_15.ipynb), [16](IA_Aula_16.ipynb), [17](IA_Aula_17.ipynb), [20](IA_Aula_20.ipynb), [21](IA_Aula_21.ipynb), [22](IA_Aula_22.ipynb) |
| Batch, mini-batch | [13](IA_Aula_13.ipynb), [17](IA_Aula_17.ipynb), [18](IA_Aula_18.ipynb), [19](IA_Aula_19.ipynb) |
| Bias | [01](IA_Aula_1.ipynb), [12](IA_Aula_12.ipynb), [14](IA_Aula_14.ipynb), [16](IA_Aula_16.ipynb), [20](IA_Aula_20.ipynb), [21](IA_Aula_21.ipynb), [22](IA_Aula_22.ipynb), [23](IA_Aula_23.ipynb) |
| Bootstrap | [09](IA_Aula_9.ipynb) |
| BPTT (retropropagação através do tempo) | [21](IA_Aula_21.ipynb), [22](IA_Aula_22.ipynb) |
| California Housing | [09](IA_Aula_9.ipynb) |
| Callbacks | [12](IA_Aula_12.ipynb), [18](IA_Aula_18.ipynb), [24](IA_Aula_24.ipynb) |
| Centroides | [06](IA_Aula_6.ipynb), [07](IA_Aula_7.ipynb) |
| Classificação binária | [05](IA_Aula_5.ipynb), [10](IA_Aula_10.ipynb), [12](IA_Aula_12.ipynb), [16](IA_Aula_16.ipynb), [21](IA_Aula_21.ipynb), [24](IA_Aula_24.ipynb) |
| Classificação multiclasse | [08](IA_Aula_8.ipynb), [10](IA_Aula_10.ipynb), [17](IA_Aula_17.ipynb), [18](IA_Aula_18.ipynb), [20](IA_Aula_20.ipynb) |
| CNN (Convolutional Neural Network) | [20](IA_Aula_20.ipynb) |
| Codificação posicional (Positional Encoding) | [24](IA_Aula_24.ipynb) |
| Convolução, correlação cruzada | [20](IA_Aula_20.ipynb) |
| Counter, most_common | [05](IA_Aula_5.ipynb), [06](IA_Aula_6.ipynb) |
| Curvas de nível (isolinhas) | [13](IA_Aula_13.ipynb) |
| DataFrame | [08](IA_Aula_8.ipynb), [09](IA_Aula_9.ipynb), [11](IA_Aula_11.ipynb) |
| Derivadas das funções de ativação | [14](IA_Aula_14.ipynb), [15](IA_Aula_15.ipynb), [16](IA_Aula_16.ipynb), [17](IA_Aula_17.ipynb) |
| Distância euclidiana | [05](IA_Aula_5.ipynb), [06](IA_Aula_6.ipynb), [07](IA_Aula_7.ipynb) |
| Distorção | [07](IA_Aula_7.ipynb) |
| Elbow method (método do cotovelo) | [07](IA_Aula_7.ipynb) |
| Embeddings, Word2Vec | [24](IA_Aula_24.ipynb) |
| Encoder-decoder | [24](IA_Aula_24.ipynb) |
| Entropia e ganho de informação | [08](IA_Aula_8.ipynb) |
| Entropia cruzada (cross-entropy) | [17](IA_Aula_17.ipynb), [18](IA_Aula_18.ipynb), [20](IA_Aula_20.ipynb), [21](IA_Aula_21.ipynb), [22](IA_Aula_22.ipynb), [23](IA_Aula_23.ipynb), [24](IA_Aula_24.ipynb) |
| Equação normal | [01](IA_Aula_1.ipynb), [02](IA_Aula_2.ipynb), [12](IA_Aula_12.ipynb) |
| Estado da célula (cell state) | [22](IA_Aula_22.ipynb) |
| Estado oculto (hidden state) | [21](IA_Aula_21.ipynb), [22](IA_Aula_22.ipynb), [23](IA_Aula_23.ipynb) |
| F1-score | [10](IA_Aula_10.ipynb), [17](IA_Aula_17.ipynb) |
| Feedforward (propagação direta) | [14](IA_Aula_14.ipynb), [15](IA_Aula_15.ipynb), [16](IA_Aula_16.ipynb), [17](IA_Aula_17.ipynb), [21](IA_Aula_21.ipynb), [22](IA_Aula_22.ipynb) |
| Fine-tuning | [24](IA_Aula_24.ipynb) |
| Flatten | [20](IA_Aula_20.ipynb) |
| Fronteira de decisão | [16](IA_Aula_16.ipynb) |
| Função custo e perda (loss) | [13](IA_Aula_13.ipynb), [14](IA_Aula_14.ipynb), [15](IA_Aula_15.ipynb), [16](IA_Aula_16.ipynb), [17](IA_Aula_17.ipynb), [19](IA_Aula_19.ipynb) |
| Função degrau (Heaviside) | [12](IA_Aula_12.ipynb), [14](IA_Aula_14.ipynb) |
| Função linear | [12](IA_Aula_12.ipynb), [14](IA_Aula_14.ipynb), [15](IA_Aula_15.ipynb), [18](IA_Aula_18.ipynb) |
| Geração de texto | [21](IA_Aula_21.ipynb), [22](IA_Aula_22.ipynb), [23](IA_Aula_23.ipynb) |
| Gini (índice de impureza) | [08](IA_Aula_8.ipynb) |
| Gradiente descendente (GD) | [13](IA_Aula_13.ipynb), [14](IA_Aula_14.ipynb), [15](IA_Aula_15.ipynb), [16](IA_Aula_16.ipynb) |
| Gradient clipping | [13](IA_Aula_13.ipynb) |
| GRU | [23](IA_Aula_23.ipynb) |
| IMDB | [24](IA_Aula_24.ipynb) |
| Inércia | [07](IA_Aula_7.ipynb) |
| Inicialização Xavier | [16](IA_Aula_16.ipynb), [17](IA_Aula_17.ipynb) |
| Iris | [06](IA_Aula_6.ipynb), [08](IA_Aula_8.ipynb), [10](IA_Aula_10.ipynb) |
| K-means | [06](IA_Aula_6.ipynb), [07](IA_Aula_7.ipynb) |
| KNN | [05](IA_Aula_5.ipynb) |
| Learning rate (taxa de aprendizado) | [12](IA_Aula_12.ipynb), [13](IA_Aula_13.ipynb), [15](IA_Aula_15.ipynb), [16](IA_Aula_16.ipynb), [17](IA_Aula_17.ipynb), [19](IA_Aula_19.ipynb), [24](IA_Aula_24.ipynb) |
| Listas e tuplas | [03](IA_Aula_3.ipynb), [04](IA_Aula_4.ipynb), [05](IA_Aula_5.ipynb) |
| loc e iloc | [11](IA_Aula_11.ipynb) |
| LSTM | [22](IA_Aula_22.ipynb), [23](IA_Aula_23.ipynb), [24](IA_Aula_24.ipynb) |
| MAE | [10](IA_Aula_10.ipynb), [18](IA_Aula_18.ipynb), [19](IA_Aula_19.ipynb) |
| Máscaras booleanas | [03](IA_Aula_3.ipynb), [04](IA_Aula_4.ipynb), [11](IA_Aula_11.ipynb) |
| Mascaramento causal (attention mask) | [24](IA_Aula_24.ipynb) |
| Matriz de confusão | [10](IA_Aula_10.ipynb), [17](IA_Aula_17.ipynb) |
| Matrizes: produto, inversão e transposição | [01](IA_Aula_1.ipynb), [03](IA_Aula_3.ipynb), [04](IA_Aula_4.ipynb), [16](IA_Aula_16.ipynb) |
| MinMaxScaler | [18](IA_Aula_18.ipynb), [19](IA_Aula_19.ipynb) |
| MNIST | [17](IA_Aula_17.ipynb), [18](IA_Aula_18.ipynb), [20](IA_Aula_20.ipynb) |
| Momentum | [13](IA_Aula_13.ipynb) |
| MSE (erro médio quadrático) | [09](IA_Aula_9.ipynb), [10](IA_Aula_10.ipynb), [13](IA_Aula_13.ipynb), [14](IA_Aula_14.ipynb), [15](IA_Aula_15.ipynb), [18](IA_Aula_18.ipynb) |
| Normalização e padronização | [04](IA_Aula_4.ipynb), [06](IA_Aula_6.ipynb), [16](IA_Aula_16.ipynb), [17](IA_Aula_17.ipynb), [18](IA_Aula_18.ipynb), [19](IA_Aula_19.ipynb), [20](IA_Aula_20.ipynb) |
| One-hot | [17](IA_Aula_17.ipynb), [18](IA_Aula_18.ipynb), [20](IA_Aula_20.ipynb), [21](IA_Aula_21.ipynb), [22](IA_Aula_22.ipynb), [23](IA_Aula_23.ipynb), [24](IA_Aula_24.ipynb) |
| OOV (out of vocabulary) | [24](IA_Aula_24.ipynb) |
| Overfitting e generalização | [05](IA_Aula_5.ipynb), [08](IA_Aula_8.ipynb) |
| Padding de imagens | [20](IA_Aula_20.ipynb) |
| Padding de sequências | [21](IA_Aula_21.ipynb), [24](IA_Aula_24.ipynb) |
| PAM (modulação por amplitude de pulso) | [07](IA_Aula_7.ipynb) |
| Perceptron | [12](IA_Aula_12.ipynb) |
| Perceptron multicamada (MLP) | [14](IA_Aula_14.ipynb), [15](IA_Aula_15.ipynb), [16](IA_Aula_16.ipynb), [17](IA_Aula_17.ipynb), [18](IA_Aula_18.ipynb), [19](IA_Aula_19.ipynb) |
| Pooling (max pooling) | [20](IA_Aula_20.ipynb) |
| Portas lógicas (AND, OR, NAND, XOR) | [12](IA_Aula_12.ipynb), [15](IA_Aula_15.ipynb) |
| Portas de memória (gates) | [22](IA_Aula_22.ipynb), [23](IA_Aula_23.ipynb) |
| Precisão (precision) | [10](IA_Aula_10.ipynb), [17](IA_Aula_17.ipynb) |
| Previsão de carga elétrica | [18](IA_Aula_18.ipynb), [19](IA_Aula_19.ipynb) |
| Q, K, V (Query, Key, Value) | [24](IA_Aula_24.ipynb) |
| R² (coeficiente de determinação) | [02](IA_Aula_2.ipynb), [09](IA_Aula_9.ipynb), [10](IA_Aula_10.ipynb) |
| Random Forest | [09](IA_Aula_9.ipynb) |
| Recall (sensitividade) | [10](IA_Aula_10.ipynb), [17](IA_Aula_17.ipynb) |
| Regressão linear | [01](IA_Aula_1.ipynb), [02](IA_Aula_2.ipynb), [09](IA_Aula_9.ipynb), [12](IA_Aula_12.ipynb), [13](IA_Aula_13.ipynb), [18](IA_Aula_18.ipynb) |
| Regressão quadrática | [02](IA_Aula_2.ipynb), [18](IA_Aula_18.ipynb) |
| ReLU | [14](IA_Aula_14.ipynb), [15](IA_Aula_15.ipynb), [16](IA_Aula_16.ipynb), [17](IA_Aula_17.ipynb), [20](IA_Aula_20.ipynb) |
| RMSE | [18](IA_Aula_18.ipynb), [19](IA_Aula_19.ipynb) |
| RMSprop | [13](IA_Aula_13.ipynb) |
| RNN (rede neural recorrente) | [21](IA_Aula_21.ipynb), [22](IA_Aula_22.ipynb), [23](IA_Aula_23.ipynb) |
| Separabilidade linear | [12](IA_Aula_12.ipynb), [15](IA_Aula_15.ipynb), [16](IA_Aula_16.ipynb) |
| SGD (gradiente descendente estocástico) | [13](IA_Aula_13.ipynb), [17](IA_Aula_17.ipynb), [19](IA_Aula_19.ipynb) |
| Shuffle (embaralhamento) | [18](IA_Aula_18.ipynb), [19](IA_Aula_19.ipynb) |
| Sigmoide | [14](IA_Aula_14.ipynb), [15](IA_Aula_15.ipynb), [16](IA_Aula_16.ipynb), [21](IA_Aula_21.ipynb), [22](IA_Aula_22.ipynb), [23](IA_Aula_23.ipynb), [24](IA_Aula_24.ipynb) |
| Similaridade entre palavras | [24](IA_Aula_24.ipynb) |
| Slicing e indexação | [04](IA_Aula_4.ipynb), [11](IA_Aula_11.ipynb) |
| Sobel (filtro) | [20](IA_Aula_20.ipynb) |
| Softmax | [17](IA_Aula_17.ipynb), [18](IA_Aula_18.ipynb), [20](IA_Aula_20.ipynb), [21](IA_Aula_21.ipynb), [22](IA_Aula_22.ipynb), [23](IA_Aula_23.ipynb), [24](IA_Aula_24.ipynb) |
| StandardScaler | [06](IA_Aula_6.ipynb), [16](IA_Aula_16.ipynb) |
| Stride | [20](IA_Aula_20.ipynb) |
| Tanh (tangente hiperbólica) | [14](IA_Aula_14.ipynb), [15](IA_Aula_15.ipynb), [21](IA_Aula_21.ipynb), [22](IA_Aula_22.ipynb), [23](IA_Aula_23.ipynb) |
| Temperatura de amostragem | [22](IA_Aula_22.ipynb), [23](IA_Aula_23.ipynb) |
| Titanic | [09](IA_Aula_9.ipynb) |
| Tokens e vocabulário | [21](IA_Aula_21.ipynb), [22](IA_Aula_22.ipynb), [23](IA_Aula_23.ipynb), [24](IA_Aula_24.ipynb) |
| Transformer | [24](IA_Aula_24.ipynb) |
| Treino, validação e teste | [08](IA_Aula_8.ipynb), [09](IA_Aula_9.ipynb), [10](IA_Aula_10.ipynb), [17](IA_Aula_17.ipynb), [18](IA_Aula_18.ipynb), [19](IA_Aula_19.ipynb), [20](IA_Aula_20.ipynb), [24](IA_Aula_24.ipynb) |
| Vetorização | [04](IA_Aula_4.ipynb), [16](IA_Aula_16.ipynb), [17](IA_Aula_17.ipynb) |

## Exemplos e bases de dados

| Exemplo / base de dados | Aulas |
| --- | --- |
| Regressão com dados sintéticos | [01](IA_Aula_1.ipynb), [02](IA_Aula_2.ipynb), [12](IA_Aula_12.ipynb), [13](IA_Aula_13.ipynb), [18](IA_Aula_18.ipynb) |
| Medições de equipamentos | [04](IA_Aula_4.ipynb) |
| Classificação por vizinhos com pontos sintéticos | [05](IA_Aula_5.ipynb) |
| Agrupamento de pontos sintéticos | [06](IA_Aula_6.ipynb), [07](IA_Aula_7.ipynb) |
| Iris | [06](IA_Aula_6.ipynb), [08](IA_Aula_8.ipynb), [10](IA_Aula_10.ipynb) |
| Sinal PAM-4 | [07](IA_Aula_7.ipynb) |
| Jogar tênis | [08](IA_Aula_8.ipynb) |
| Titanic (`titanic.csv`) | [09](IA_Aula_9.ipynb) |
| California Housing | [09](IA_Aula_9.ipynb) |
| Cães e gatos — rótulos de classificação | [10](IA_Aula_10.ipynb) |
| Dados de alunos e NBA (`nba.csv`) | [11](IA_Aula_11.ipynb) |
| Portas lógicas e XOR | [12](IA_Aula_12.ipynb), [15](IA_Aula_15.ipynb) |
| Classificação de pontos não linearmente separáveis | [16](IA_Aula_16.ipynb) |
| MNIST — algarismos manuscritos | [17](IA_Aula_17.ipynb), [18](IA_Aula_18.ipynb), [20](IA_Aula_20.ipynb) |
| PJME_hourly — consumo elétrico | [18](IA_Aula_18.ipynb), [19](IA_Aula_19.ipynb) |
| Imagem sintética e filtro Sobel | [20](IA_Aula_20.ipynb) |
| Frases simples para análise de sentimentos | [21](IA_Aula_21.ipynb) |
| Geração de texto por caracteres | [21](IA_Aula_21.ipynb), [22](IA_Aula_22.ipynb), [23](IA_Aula_23.ipynb) |
| Poemas (`poems.csv`) | [22](IA_Aula_22.ipynb), [23](IA_Aula_23.ipynb) |
| IMDB — avaliações de filmes | [24](IA_Aula_24.ipynb) |
| Word2Vec — similaridade e analogias | [24](IA_Aula_24.ipynb) |
| Autoatenção com três tokens | [24](IA_Aula_24.ipynb) |

## Bibliotecas Python

Bibliotecas e módulos identificados nas importações das células de código (incluindo exemplos auxiliares).

| Biblioteca / módulo | Aulas |
| --- | --- |
| `collections` | [05](IA_Aula_5.ipynb), [06](IA_Aula_6.ipynb) |
| `gensim` | [24](IA_Aula_24.ipynb) |
| `keras` | [17](IA_Aula_17.ipynb), [18](IA_Aula_18.ipynb), [19](IA_Aula_19.ipynb), [20](IA_Aula_20.ipynb) |
| `matplotlib` | [02](IA_Aula_2.ipynb), [06](IA_Aula_6.ipynb), [07](IA_Aula_7.ipynb), [08](IA_Aula_8.ipynb), [10](IA_Aula_10.ipynb), [13](IA_Aula_13.ipynb), [15](IA_Aula_15.ipynb), [16](IA_Aula_16.ipynb), [17](IA_Aula_17.ipynb), [18](IA_Aula_18.ipynb), [19](IA_Aula_19.ipynb), [20](IA_Aula_20.ipynb), [23](IA_Aula_23.ipynb), [24](IA_Aula_24.ipynb) |
| `numpy` | [01](IA_Aula_1.ipynb), [02](IA_Aula_2.ipynb), [03](IA_Aula_3.ipynb), [04](IA_Aula_4.ipynb), [05](IA_Aula_5.ipynb), [06](IA_Aula_6.ipynb), [07](IA_Aula_7.ipynb), [08](IA_Aula_8.ipynb), [10](IA_Aula_10.ipynb), [11](IA_Aula_11.ipynb), [12](IA_Aula_12.ipynb), [13](IA_Aula_13.ipynb), [15](IA_Aula_15.ipynb), [16](IA_Aula_16.ipynb), [17](IA_Aula_17.ipynb), [18](IA_Aula_18.ipynb), [19](IA_Aula_19.ipynb), [20](IA_Aula_20.ipynb), [21](IA_Aula_21.ipynb), [22](IA_Aula_22.ipynb), [23](IA_Aula_23.ipynb), [24](IA_Aula_24.ipynb) |
| `pandas` | [08](IA_Aula_8.ipynb), [09](IA_Aula_9.ipynb), [10](IA_Aula_10.ipynb), [11](IA_Aula_11.ipynb), [18](IA_Aula_18.ipynb), [19](IA_Aula_19.ipynb), [22](IA_Aula_22.ipynb), [23](IA_Aula_23.ipynb) |
| `random` | [18](IA_Aula_18.ipynb), [22](IA_Aula_22.ipynb), [23](IA_Aula_23.ipynb) |
| `scipy` | [07](IA_Aula_7.ipynb) |
| `seaborn` | [24](IA_Aula_24.ipynb) |
| `sklearn` | [06](IA_Aula_6.ipynb), [07](IA_Aula_7.ipynb), [08](IA_Aula_8.ipynb), [09](IA_Aula_9.ipynb), [10](IA_Aula_10.ipynb), [16](IA_Aula_16.ipynb), [17](IA_Aula_17.ipynb), [18](IA_Aula_18.ipynb), [19](IA_Aula_19.ipynb) |
| `tensorflow` | [12](IA_Aula_12.ipynb), [18](IA_Aula_18.ipynb), [19](IA_Aula_19.ipynb), [20](IA_Aula_20.ipynb), [21](IA_Aula_21.ipynb), [22](IA_Aula_22.ipynb), [23](IA_Aula_23.ipynb), [24](IA_Aula_24.ipynb) |
| `time` | [04](IA_Aula_4.ipynb), [22](IA_Aula_22.ipynb), [23](IA_Aula_23.ipynb) |
| `tqdm` | [21](IA_Aula_21.ipynb) |
| `warnings` | [09](IA_Aula_9.ipynb), [24](IA_Aula_24.ipynb) |
