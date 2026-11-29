# AgroGuard · Redes Neurais

FIAP · Challenge Sprint 4 · 1TIAPZ · 2026

| Integrante | RM |
|---|---|
| Caio Ryan Velten Alves | 572913 |
| Carlos Alberto Oliveira Nascimento | 565694 |
| Davi França Aranda | 572751 |
| João Vitor Fernandes Gomes | 573882 |
| Murilo de Oliveira Moreira | 573534 |

O AgroGuard monitora condições operacionais de equipamentos agrícolas para orientar a investigação de sinais fora do padrão. Na Sprint 2, desenvolvemos uma rede neural para classificar cenários simulados em baixo e alto risco. A MLP foi executada no notebook acadêmico. No sistema integrado, o serviço de telemetria usa Isolation Forest e regras de pontuação por subsistema. [Implementação de ML do AgroGuard](https://github.com/Velten1/machine-learning-challenge-sprint-4-2026)

## Experimento da Sprint 2

A base sintética contém 1.200 registros e combina sinais como temperatura, vibração e pressão com contexto de operação e manutenção. Excluímos o identificador e o score que referencia o rótulo. A partir do horário extraímos hora e dia da semana. A preparação usa padronização para números e codificação one-hot para categorias. O teste estratificado reservou 240 casos.

A MLP usa camadas densas de 64 e 32 neurônios com ReLU e dropout de 20% após cada camada. Uma saída sigmoide produz o escore da classe de alto risco. O notebook treinou por 50 épocas com Adam, taxa de aprendizado de 0,001, lotes de 32 e pesos para compensar o desbalanceamento. O corte utilizado no teste foi 0,50.

| Resultado histórico | Valor |
|---|---:|
| Acurácia | 91,25% |
| Precisão da classe de alto risco | 70% |
| Recall da classe de alto risco | 79% |
| F1 da classe de alto risco | 0,75 |
| Casos de alto risco detectados | 31 de 39 |
| Falsos alertas | 13 |
| Casos de alto risco perdidos | 8 |

As métricas descrevem rótulos sintéticos. O escore sigmoide carece de calibração para estimar probabilidade de sinistro. A divisão por linhas avalia o experimento com a base disponível. Um teste por equipamento e período seria necessário para avaliar o uso em outra frota ou safra.

## Integração proposta

O backend reuniria uma leitura de telemetria e o contexto cadastral da máquina. Antes de chamar a MLP, validaria a origem, as unidades e os campos obrigatórios, incluindo manutenção e ambiente. O pré-processador e a rede seriam versionados juntos para aplicar em inferência as mesmas transformações do treino.

Em um piloto paralelo, o painel poderia apresentar a classificação neural ao lado do score operacional existente, com fonte, horário e versão explícitos. Leituras incompletas teriam o estado **dados insuficientes** para a classificação neural. Esse piloto permitiria medir falsos alertas por hora e comparar o resultado com inspeções confirmadas antes de qualquer uso em decisões de manutenção ou seguro.

## Vídeo da Sprint 4

[AgroGuard — Demonstração de Redes Neurais](https://drive.google.com/file/d/18iNX1qak8xWib8fasijjEv6bZKCow82u/view?usp=sharing)

## Evidências

- [Notebook histórico executado](AgroGuard-RNA-Sprint2.ipynb)
- [CSV sintético](dados/dataset_agroguard_sprint2.csv)
- [Matriz de confusão original](evidencias/matriz-confusao.png)
- [Curva de acurácia](evidencias/curva-acuracia.png) e [curva de perda](evidencias/curva-loss.png)
- [Relatório de classificação](evidencias/classification-report.txt)

Para consultar as saídas, abra o notebook no GitHub. Para executar o treinamento, copie o notebook e a pasta `dados` para o mesmo diretório em um ambiente Jupyter com TensorFlow, pandas, scikit-learn e matplotlib. O notebook preserva as saídas da execução original. A inicialização aleatória pode alterar as métricas de um novo treinamento.

Referências metodológicas. [Classificação tabular com Keras](https://keras.io/examples/structured_data/structured_data_classification_with_feature_space/) · [Pesos de classe em Keras](https://keras.io/guides/training_with_built_in_methods/) · [Precisão e recall no scikit-learn](https://scikit-learn.org/stable/auto_examples/model_selection/plot_precision_recall.html)
