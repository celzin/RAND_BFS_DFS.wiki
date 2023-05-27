# main.cpp

<p align="justify">
- Chama o método `readFile` da classe "Arquivo" para ler o conteúdo de um arquivo e armazená-lo no vetor `matriz`.

- Percorre o vetor `matriz` e, utilizando os métodos `tokenizarPrimeiraLinha` e `tokenizar` da classe "Arquivo", preenche as matrizes `labirinto`, `labirinto1` e `labirinto2`.

- Abre um arquivo chamado "dataset/output.data" em modo de escrita e o fecha imediatamente, criando um novo arquivo vazio.

- Chama o método `aleatoria` da classe "Labirinto", passando a matriz `labirinto`.

- Chama o método `BFS` da classe "Labirinto", passando a matriz `labirinto2`.

- Chama o método `DFS` da classe "Labirinto", passando a matriz `labirinto1`.
</p>

# labirinto.cpp

### `void Labirinto::aleatoria(int **m)`:

<p align="justify">
Responsável pelo funcionamento do `Labirinto Randômico`, garante que o arquivo `"dataset/log_aleatoria.data"` esteja disponível para escrever o novo log.
</p>

<p align="justify">
Possui variáveis `x` e `y`, que são inicializadas com zero, representando a posição inicial do labirinto. Utiliza-se da função `srand` para inicializar os números aleatórios da matriz. Em um loop while, o código gera aleatoriamente um deslocamento (`i` e `j`) para a próxima posição do labirinto. Os valores possíveis para `i` e `j` são -1, 0 e 1, representando os movimentos para `cima/baixo` e `esquerda/direita` no labirinto.
</p>

<p align="justify">
Se a nova posição (`x` e `y`) contém um inimigo, representado por `INIMIGO`, ele é removido do labirinto (definido como zero) e a posição atual é reinicializada para a posição inicial. O código incrementa a contagem de movimentos (`qtd`) e chama a função `printMatriz` para imprimir a matriz do labirinto no arquivo de log, destacando a posição atual. O código mede o tempo decorrido desde o início da função até esse ponto e armazena o valor na variável `tempo`.
</p>

<p align="justify">
O loop continua até que a posição atual seja o destino (`DESTINO`), representando a saída do labirinto. Após sair do loop, o código limpa a tela, exibe a mensagem "• LABIRINTO RANDÔMICO FINALIZADO" em vermelho e imprime o nome do labirinto. É exibida uma mensagem com o nome do arquivo de log, para que o usuário acesse para visualizar informações detalhadas sobre o percurso gerado. 
</p>

### `bool Labirinto::checkMovimento(int **m, int x, int y, int i, int j)`:

<p align="justify">
É utilizada para verificar se um determinado movimento em um labirinto é válido ou não. Recebe como parâmetros a matriz do labirinto `m`, as coordenadas `x` e `y`, e os deslocamentos `i` e `j` que representam o movimento a ser verificado.
</p>

<p align="justify">
Inicia-se verificando caso a posição resultante após o movimento está fora dos limites do labirinto. Isso é feito comparando as coordenadas `x + i` e `y + j` com os valores mínimo e máximo possíveis (`0` e `N - 1`). Se a posição estiver fora dos limites, a função retorna `false`, indicando que o movimento não é válido.
</p>

<p align="justify">
Também é responsável por verificar se o movimento é na horizontal (ou seja, `i` é igual a zero). Se for, ela verifica se a próxima posição no eixo horizontal (`y + j`) não é uma parede (`PAREDE`). Se não for uma parede, a função retorna `true`, indicando que o movimento é válido.
</p>

<p align="justify">
Se o movimento não for na horizontal, a função verifica se o movimento é na vertical (ou seja, `j` é igual a zero). Se for, ela verifica se a próxima posição no eixo vertical (`x + i`) não é uma parede (`PAREDE`). Se não for uma parede, a função retorna `true`, indicando que o movimento é válido.
</p>

<p align="justify">
Caso nenhuma das condições anteriores seja atendida, a função retorna `false`, indicando que o movimento não é válido.
</p>


### `void Labirinto::BFS(int **m)`:

<p align="justify">
Responsável pelo funcionamento do `Labirinto BFS`, garante que o arquivo `"dataset/log_BFS.data"` esteja disponível para escrever o novo log.
</p>

<p align="justify">
Em seguida, é inicializado o tempo de execução e alocada memória para uma cópia do labirinto `copia`, que será utilizada para marcar os caminhos descobertos e visitados durante a execução do algoritmo.
</p>

<p align="justify">
Os elementos da matriz original `m` são copiados para a matriz `copia`. As variáveis `x` e `y` são inicializadas com as coordenadas do ponto inicial do labirinto e a quantidade de passos `qtd` é também inicializada.
</p>

<p align="justify">
É criada uma fila de pares de inteiros para armazenar as coordenadas a serem exploradas. Inicialmente, a fila contém o par de coordenadas correspondente ao ponto inicial. Enquanto a fila não estiver vazia, o algoritmo continua a explorar o labirinto. O primeiro elemento da fila é removido e suas coordenadas são armazenadas nas variáveis `x` e `y`.
</p>

<p align="justify">
Se a posição atual for o destino, ou seja, `m[x][y]` é igual a `DESTINO`, o algoritmo chegou ao destino e o percurso será finalizado.
</p>

### `void Labirinto::searchCaminho(int **m, int **copia, int x, int y)`

<p align="justify">
Essa função é responsável por realizar a busca do caminho no labirinto. Verifica se é possível se mover para baixo (incremento de x em 1) a partir da posição atual. Se a posição abaixo não for uma parede (`PAREDE`) e ainda não tiver sido visitada nem descoberta, as seguintes ações são executadas:

   - As coordenadas da posição abaixo são adicionadas à fila de coordenadas (`fila`) e as coordenadas da posição atual são adicionadas à pilha de coordenadas (`pilha`).
   - A posição abaixo é marcada como descoberta em `copia`.
   - A função retorna, encerrando a execução.
</p>

<p align="justify">
Em seguida, o código verifica se é possível se mover para a direita (incremento de y em 1) a partir da posição atual. Se a posição à direita não for uma parede (`PAREDE`) e ainda não tiver sido visitada nem descoberta, as seguintes ações são executadas:

   - As coordenadas da posição à direita são adicionadas à fila de coordenadas (`fila`) e as coordenadas da posição atual são adicionadas à pilha de coordenadas (`pilha`).
   - A posição à direita é marcada como descoberta em `copia`.
   - A função retorna, encerrando a execução.
</p>

<p align="justify">
Essa função é responsável por adicionar as posições vizinhas válidas (não parede, não visitada nem descoberta) à fila de coordenadas e à pilha de coordenadas. Isso permite que o algoritmo continue a explorar essas posições em profundidade, seguindo um caminho específico dentro do labirinto.
</p>

### `void Labirinto::DFS(int **m)`

<p align="justify">
Responsável pelo funcionamento do `Labirinto DFS`, garante que o arquivo `"dataset/log_DFS.data"` esteja disponível para escrever o novo log. 
</p>

<p align="justify">
É inicializada uma variável `t1` para marcar o tempo de início da execução do algoritmo. É criada uma matriz de cópia `copia` para armazenar uma cópia da matriz original `m`. Isso permite marcar as posições visitadas durante a busca sem modificar a matriz original. As coordenadas iniciais `x` e `y` são definidas como 0, e a contagem `qtd` é iniciada como 0 para contar o número de passos da busca. As coordenadas `cord_1` e `cord_2` são inicializadas como 0. Essas variáveis são usadas para indicar as coordenadas iniciais na fila de coordenadas.
</p>

<p align="justify">
As filas `fila` e `pilha` são esvaziadas para garantir que estejam vazias antes de iniciar a busca. As coordenadas iniciais são adicionadas à fila de coordenadas.
</p>

<p align="justify">
Em um loop while, enquanto a fila de coordenadas não estiver vazia, os seguintes passos são executados:

   - A contagem é incrementada.
   - A frente da fila de coordenadas é removida e suas coordenadas `x` e `y` são atualizadas.
   - Se a posição atual for o destino (`DESTINO`), o labirinto final é impresso, um relatório é gerado e o algoritmo é encerrado.
   - A posição atual é marcada como visitada em `copia`.
   - A função `searchCaminho` é chamada para explorar as posições vizinhas válidas e adicioná-las à fila de coordenadas e à pilha de coordenadas.
   - O labirinto atual é impresso.
   - Se a posição atual for um inimigo (`INIMIGO`), o labirinto é atualizado, a fila é reiniciada e as coordenadas iniciais são adicionadas novamente à fila.
</p>

### `void Labirinto::logs(char *str, int **copia, int x, int y, int linha, int coluna)`

<p align="justify">
A função `logs` é responsável por gerar registros de log durante a execução do algoritmo de busca no labirinto.
</p>

<p align="justify">
São registradas as seguintes informações no arquivo de log:
   - Um cabeçalho indicando o início do registro.
   - As coordenadas da posição atual (`linha` e `coluna`).
   - As coordenadas `x` e `y` da posição atual.
   - Em seguida, a matriz de cópia é percorrida, e cada elemento é impresso no arquivo de log de acordo com seu valor:
     - Se a posição atual corresponder às coordenadas `x` e `y`, é impresso ">X<" para indicar a posição atual.
     - Se o elemento for uma parede (`PAREDE`), é impresso "[ # ]".
     - Se o elemento for visitado (`VISITADO`), é impresso "[ - ]".
     - Se o elemento for descoberto (`DESCOBERTO`), é impresso "[ + ]".
     - Se o elemento for o destino (`DESTINO`), é impresso "[ ? ]".
     - Se o elemento for um inimigo (`INIMIGO`), é impresso "[ * ]".
     - Caso contrário, é impresso "[ 1 ]".
   - Em seguida, é impresso um rodapé indicando o final do registro.
</p>

### `void Labirinto::relatorio(const char *labirintos, double tempo, int qtd_passos)`

<p align="justify">
A função `relatorio` é responsável por gerar um relatório resumido das informações do percurso realizado no labirinto. O nome do arquivo de saída é formatado como "dataset/output.data".
</p>

<p align="justify">
As seguintes informações são registradas no arquivo de saída:
   - Um cabeçalho indicando o início do relatório.
   - Uma descrição do propósito do relatório.
   - O tipo de labirinto (`labirintos`).
   - O tempo de execução em segundos (`tempo`).
   - A quantidade de passos percorridos (`qtd_passos`).
   - Um rodapé indicando o final do relatório.
</p>

### `void Labirinto::printMatriz(char *str, int **m, int x, int y)`:

<p align="justify">
A função `printMatriz` é responsável por exibir a representação visual da matriz do labirinto no console e chamar a função `logs` para registrar a matriz no arquivo de log. Apenas utilizada no momento de desenvolvimento.
</p>

<p align="justify">
A função `printMatriz` exibe a representação visual do labirinto no console e registra essa representação no arquivo de log para posterior análise e visualização do percurso realizado pelo algoritmo de busca.
</p>

# arquivo.cpp

### `void Arquivo::readFile(vector<string> &matriz)`:

<p align="justify">
A função `readFile` é responsável por ler o conteúdo de um arquivo de texto e armazenar cada linha do arquivo em um vetor de strings.
</p>

<p align="justify">
É criado um objeto `ifstream` chamado `myfile` e é feita a tentativa de abrir o arquivo "dataset/input.data". O objeto `ifstream` é usado para ler dados de um arquivo. O método `getline()` é utilizado para ler cada linha do arquivo e armazená-la na variável `line`.
</p>

<p align="justify">
Dentro do loop, a linha lida é adicionada ao vetor `matriz` utilizando o método `push_back()`, que adiciona um elemento ao final do vetor. Após percorrer todas as linhas do arquivo, o arquivo é fechado utilizando o método `close()` do objeto `myfile`. Caso o arquivo não possa ser aberto, é exibida uma mensagem de erro no console.
</p>

### `int Arquivo::tokenizarPrimeiraLinha(string text)`:

<p align="justify">
A função `tokenizarPrimeiraLinha` recebe uma string `text` como entrada, que representa a primeira linha do arquivo. Ela tem a finalidade de extrair o primeiro token dessa linha e convertê-lo em um valor inteiro. É definido o caractere delimitador `del` como um espaço em branco. Em seguida, é declarada uma string `token` para armazenar cada token extraído da linha. Utilizando o método `getline()` do objeto `sstream`, é feita a leitura da primeira ocorrência de um token delimitado pelo caractere `del`. Se não for possível extrair um token ou ocorrer algum erro na conversão para inteiro, é retornado o valor 0.
</p>

### `void Arquivo::tokenizar(string text, int **labirinto, int counterLine)`:

<p align="justify">
A função `tokenizar` recebe uma string `text`, uma matriz `labirinto` e um contador de linha `counterLine` como entrada. Ela tem o objetivo de tokenizar a string `text`, que representa uma linha do labirinto, e armazenar os valores correspondentes na matriz `labirinto`.
</p>

# labirinto.hpp

<p align="justify">
Header File da classe "Labirinto". 

Ele inclui a definição da classe e de seus métodos. A classe "Labirinto" tem as seguintes características:

</p>

<p align="justify">
Atributos privados:
- `N`: um inteiro que representa o tamanho do labirinto.
- `qtd`: um inteiro que representa a quantidade de passos.
- `fila`: uma fila de pares de inteiros que será usada em um algoritmo de busca.
- `pilha`: uma pilha de pares de inteiros que será usada em um algoritmo de busca.
- `tempo`: um número de ponto flutuante que representa o tempo de execução.
</p>

<p align="justify">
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
</p>

<p align="justify">
O código também inclui algumas bibliotecas, como `<iostream>`, `<string>`, `<vector>`, `<queue>`, `<stack>`, `<ctime>`, `<ratio>`, `<chrono>`, `<thread>`, para permitir o uso de suas funções e objetos nessa classe. Ele também inclui o arquivo de cabeçalho `const.hpp`, que contém constantes e definições utilizadas na classe Labirinto.
</p>

# arquivo.hpp

<p align="justify">
> Header File da classe "Arquivo". 

Ele fornece a definição da classe e de seus métodos. A classe "Arquivo" possui três métodos:

- `readFile`: Lê um arquivo de texto e armazena seu conteúdo em um vetor de strings chamado "matriz".

- `tokenizarPrimeiraLinha`: Recebe uma string como entrada, tokeniza a linha e retorna um valor inteiro.

- `tokenizar`: Recebe uma string, um ponteiro para um ponteiro de inteiros ("labirinto") e um contador de linha como entrada. Tokeniza a string e atualiza os valores do labirinto com base nos tokens.

O código também inclui algumas bibliotecas padrão, como `<iostream>`, `<vector>`, `<string>`, `<fstream>`, `<sstream>`, para permitir o uso de suas funções e objetos nessa classe.
</p>

# const.hpp

<p align="justify">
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

</p>
</p>