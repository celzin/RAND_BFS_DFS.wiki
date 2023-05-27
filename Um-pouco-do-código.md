# main.cpp

- Chama o método `readFile` da classe "Arquivo" para ler o conteúdo de um arquivo e armazená-lo no vetor `matriz`.

- Percorre o vetor `matriz` e, utilizando os métodos `tokenizarPrimeiraLinha` e `tokenizar` da classe "Arquivo", preenche as matrizes `labirinto`, `labirinto1` e `labirinto2`.

- Abre um arquivo chamado "dataset/output.data" em modo de escrita e o fecha imediatamente, criando um novo arquivo vazio.

- Chama o método `aleatoria` da classe "Labirinto", passando a matriz `labirinto`.

- Chama o método `BFS` da classe "Labirinto", passando a matriz `labirinto2`.

- Chama o método `DFS` da classe "Labirinto", passando a matriz `labirinto1`.



# labirinto.cpp

# arquivo.cpp

# labirinto.hpp

> Header File da classe "Labirinto". 

Ele inclui a definição da classe e de seus métodos. A classe "Labirinto" tem as seguintes características:

Atributos privados:
- `N`: um inteiro que representa o tamanho do labirinto.
- `qtd`: um inteiro que representa a quantidade de passos.
- `fila`: uma fila de pares de inteiros que será usada em um algoritmo de busca.
- `pilha`: uma pilha de pares de inteiros que será usada em um algoritmo de busca.
- `tempo`: um número de ponto flutuante que representa o tempo de execução.

Métodos públicos:
- `Labirinto`: um construtor que recebe um inteiro N e inicializa o tamanho do labirinto e a quantidade de passos.
- `checkMovimento`: verifica se um determinado movimento é válido dentro do labirinto.
- `aleatoria`: preenche o labirinto com valores aleatórios.
- `BFS`: executa o algoritmo de busca em largura (BFS) no labirinto.
- `DFS`: executa o algoritmo de busca em profundidade (DFS) no labirinto.
- `printMatriz`: exibe a matriz do labirinto com formatação especial.
- `searchCaminho`: busca o caminho no labirinto usando um algoritmo específico.
- `logs`: exibe logs específicos do labirinto.
- `relatorio`: gera um relatório com informações sobre o labirinto, tempo de execução e quantidade de passos.
- `getQtd`: retorna a quantidade de passos realizados.

O código também inclui algumas bibliotecas, como `<iostream>`, `<string>`, `<vector>`, `<queue>`, `<stack>`, `<ctime>`, `<ratio>`, `<chrono>`, `<thread>`, para permitir o uso de suas funções e objetos nessa classe. Ele também inclui o arquivo de cabeçalho `const.hpp`, que contém constantes e definições utilizadas na classe Labirinto.

# arquivo.hpp

> Header File da classe "Arquivo". 

Ele fornece a definição da classe e de seus métodos. A classe "Arquivo" possui três métodos:

- `readFile`: Lê um arquivo de texto e armazena seu conteúdo em um vetor de strings chamado "matriz".

- `tokenizarPrimeiraLinha`: Recebe uma string como entrada, tokeniza a linha e retorna um valor inteiro.

- `tokenizar`: Recebe uma string, um ponteiro para um ponteiro de inteiros ("labirinto") e um contador de linha como entrada. Tokeniza a string e atualiza os valores do labirinto com base nos tokens.

O código também inclui algumas bibliotecas padrão, como `<iostream>`, `<vector>`, `<string>`, `<fstream>`, `<sstream>`, para permitir o uso de suas funções e objetos nessa classe.

# const.hpp

Esse código define constantes simbólicas e sequências de escape para controle de cores e formatação no terminal. 

As constantes simbólicas definidas são:
- `DESCOBERTO` com o valor 6
- `VISITADO` com o valor 5
- `INIMIGO` com o valor 9
- `DESTINO` com o valor 3
- `CAMINHO` com o valor 0
- `PAREDE` com o valor 1

As sequências de escape definidas são:
- `AMARELO` que representa a cor amarela no terminal
- `VERMELHO` que representa a cor vermelha no terminal
- `VERDE` que representa a cor verde no terminal
- `VERMELHO_BACKGROUND` que representa o fundo vermelho no terminal
- `VERDE_BACKGROUND` que representa o fundo verde no terminal
- `AZUL` que representa a cor azul no terminal
- `CINZA` que representa a cor cinza no terminal
- `CINZA_BACKGROUND` que representa o fundo cinza no terminal
- `RESET` que redefine as configurações de cores e formatação para os valores padrão

Essas definições foram usadas para adicionar cores e formatação a saídas de texto no terminal, permitindo uma exibição visualmente mais agradável.