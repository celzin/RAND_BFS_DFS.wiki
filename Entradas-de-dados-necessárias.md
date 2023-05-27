<p align="justify">
No programa, há uma pasta chamada `dataset`, que contém um documento chamado `input.data`. Esse documento pode ser gerado utilizando o seguinte repositório Git como referência: [Generate Data To Maze](https://github.com/mpiress/GenerateDataToMaze).
</p>

<p align="justify">
Existem alguns detalhes extremamente importantes a serem observados:

> O repositório em questão não insere o ponto de parada `'?'`.

> É estritamente necessário que haja um caractere `'?'` no labirinto, pois isso define uma condição de parada.

> Se o caractere `'?'` não estiver presente, os labirintos não serão finalizados.

Analogamente, todo o labirinto também pode ser digitado manualmente pelo usuário, mas não é o modo mais prático de fazê-lo.
</p>

## Arquivo input.data

<p align="justify">
Neste arquivo estão as informações sobre a matriz, seu tamanho e os diferentes tipos de elementos possíveis.

A primeira linha do arquivo é onde se encontram as entradas NxN da matriz.

![image](https://github.com/celzin/RAND_BFS_DFS/assets/84406892/fa3e84a2-e51e-489e-9e12-46ad491f94b6)
</p>

## Saída obtida

<p align="justify">
Ao finalizar a execução o programa, uma saída é gerada.

![image](https://github.com/celzin/RAND_BFS_DFS/assets/84406892/0a5fcc4a-9808-464b-845b-4ffd9efd7277)

O nome do labirinto é exibido, sinalizando que o percurso foi concluído. Além disso, é fornecido o diretório onde é possível acessar informações detalhadas sobre o percurso.

Por fim, é indicado onde visualizar o output.
</p>

## Arquivo log_aleatoria.data

<p align="justify">
Este arquivo é onde a função logs() faz seu trabalho. 

É um arquivo onde mostra exatamente por onde o player passou (indicado por `>X<`), além de também mostrar o mapa do jogo, incluindo onde estão os inimigos (`*`), as paredes (`#`) e o ponto de parada (`?`).

Utilizando como exemplo o `input.data` acima, onde possui seis Matrizes 7x7, obteve-se o seguinte resultado:

![image](https://github.com/celzin/RAND_BFS_DFS/assets/84406892/8b95fd4f-59be-4941-8bbf-c9c80c3b5225)

Note na parte direita da imagem que o arquivo pode ser bem extenso dependendo do volume de dados a serem processados e caminho percorrido pelo jogador.
</p>

## Arquivo log_BFS.data

<p align="justify">
Este arquivo é onde a função logs() faz seu trabalho. 

É um arquivo onde mostra exatamente por onde o player passou (indicado por `>X<`), além de também mostrar o mapa do jogo, incluindo onde estão os inimigos (`*`), as paredes (`#`) e o ponto de parada (`?`).

Utilizando como exemplo o `input.data` acima, onde possui seis Matrizes 7x7, obteve-se o seguinte resultado:

![image](https://github.com/celzin/RAND_BFS_DFS/assets/84406892/46fd87ac-53fd-4119-b9e9-40fddf982f27)

Note na parte direita da imagem que o arquivo pode ser bem extenso dependendo do volume de dados a serem processados e caminho percorrido pelo jogador.
</p>

## Arquivo log_DFS.data

<p align="justify">
Este arquivo é onde a função logs() faz seu trabalho. 

É um arquivo onde mostra exatamente por onde o player passou (indicado por `>X<`), além de também mostrar o mapa do jogo, incluindo onde estão os inimigos (`*`), as paredes (`#`) e o ponto de parada (`?`).

Utilizando como exemplo o `input.data` acima, onde possui seis Matrizes 7x7, obteve-se o seguinte resultado:

![image](https://github.com/celzin/RAND_BFS_DFS/assets/84406892/a21ba5af-5adb-4117-8aea-315723d60f8a)

Note na parte direita da imagem que o arquivo pode ser bem extenso dependendo do volume de dados a serem processados e caminho percorrido pelo jogador.
</p>

## Arquivo output.data

<p align="justify">
Este arquivo é onde a função relatorio() faz seu trabalho.

É um arquivo que mostra informações mais detalhadas sobre a jornada durante a execução do programa.

Alguns exemplos são: quantidade de `tipo do labirinto`, `tempo de execução do labirinto (em segundos)`, `quantidade de passos percorridos`.

![image](https://github.com/celzin/RAND_BFS_DFS/assets/84406892/b93e0328-55a7-46e7-80ef-4997e4166d1b)

</p>