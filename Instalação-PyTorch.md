# PyTorch Install

Há [várias maneiras](https://pytorch.org/get-started/locally/) de se instalar o _PyTorch_, a que nos pareceu mais simples é seguir a recomendação via _Anaconda_.

### Miniconda
Por ser mais leve, menos dependências, menor e mais rapidamente instalado, vamos instalar a versão reduzida do _Anaconda_, o [Miniconda](https://docs.conda.io/en/latest/miniconda.html).

Para uso do PyTorch é recomendável usar python versão 3.6 ou acima. Selecione a versão correspondente do seu Sistema Operacional e baixe a versão 3.x que estiver disponível.

![](https://raw.githubusercontent.com/diegoicosta/ex-machina/master/miniconda_install.png)

É só seguir as instruções de instalação do Miniconda.

## Finalmente, PyTorch

Em dois comandos _Anaconda_ o PyTorch é instalado.

Primeiro, uma dependência importante: `numpy` ...

```zsh 
$ conda install numpy
``` 

Em seguida o próprio PyTorch

```zsh
$ conda install pytorch torchvision -c pytorch
```

### Testando Instalação

Crie um script python `my_script.py` com conteúdo abaixo e execute-o (`$ python my_script.py`) :

```python 
from __future__ import print_function
import torch

x = torch.rand(5, 3)
print(x)
```
Deve aparecer no console algo do tipo:
```
tensor([[0.3380, 0.3845, 0.3217],
        [0.8337, 0.9050, 0.2650],
        [0.2979, 0.7141, 0.9069],
        [0.1449, 0.1132, 0.1375],
        [0.4675, 0.3947, 0.1426]])
```




***
