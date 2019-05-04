**PyTorch** é um framework relativamente novo. É um framework Python, criado pelo [Facebook](https://code.fb.com/ai-research/pytorch-developer-ecosystem-expands-1-0-stable-release/), aberto como **open source** em 2017, e vem crescendo em popularidade dentre praticantes de _Machine Learning_. É o [segundo projeto](https://octoverse.github.com/projects) que mais cresce no github.

Github: https://github.com/pytorch/pytorch
## O Grande Diferencial: “Define by Run”
O mais comum em frameworks de _Machine Learning_ é haver [dois tipos de interpretadores](https://medium.com/intuitionmachine/pytorch-dynamic-computational-graphs-and-modular-deep-learning-7e7f89f18d1):
1. O da **Linguagem de Programação** usada
1. O do **Grafo Computacional** criado estaticamente na linguagem de programação

Alguém lembrou do **TensorFlow**? 

A vantagem mais óbvia deste modelo é que, ao ser definido préviamente, o Gráfo Computacional pode ser otimizado e sua execução paralelizada (já se sabe de antemão o que irá fazer). A previsibilidade é uma necessidade. Para otimizar e paralelizar a execução, os dados que irão compor o gráfo precisam ter tamanho pré-definido, eles não podem variar. 

![](https://raw.githubusercontent.com/diegoicosta/ex-machina/master/images/graph.jpg)

Ser previsível é ser também pouco flexível, e as vezes isso é um problema.

**PyTorch** define seu _Gráfo Computacional_ conforme é executado (_define by run_), dinamicamente. Isto que dizer que, não há uma definição estática e há apenas um interpretador em ação, o da linguagem de programação (_Python_). Portanto, não ha obrigatoriedade dos dados terem o mesmo tamanho. A variação não é um problema. 


![](https://raw.githubusercontent.com/diegoicosta/ex-machina/master/images/graph-dinamic.gif)

## Tensors
Como vem se tornando comum nos frameworks de _Machine Learning_, a estrutura de dados utilizada é uma generalização de vetores e matrizes, **Tensors**.

![](https://github.com/diegoicosta/ex-machina/blob/master/images/tensors.jpeg)

Qualquer dado processado pelo gráfo obrigatoriamente precisa ser transformando num **Tensor**



