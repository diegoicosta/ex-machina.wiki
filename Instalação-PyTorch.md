## PyTorch Install

A recomendação é instalar o PyTorch via Anaconda, logo é preciso instalar o Anaconda primeiro.

Por ser mais leve, vamos instalar sua versão reduzida, o [Miniconda](https://docs.conda.io/en/latest/miniconda.html).

Para uso do PyTorch é recomendável usar python versão 3.6 ou acima. Selecione a versão correspondente do seu SO e baixe a versão 3.x que estiver disponível.

Seguindo as instruções de instalação do Miniconda, basta usa-lo para primeiro instar o `numpy` ...

```shell 
$ conda install numpy
``` 

em seguida o próprio PyTorch

```shell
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



