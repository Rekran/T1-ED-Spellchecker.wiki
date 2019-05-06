Trabalho desenvolvido por:

Vanessa Gabriele Lima Pessoa **Matrícula:** 20170159710

Arthur Ricardo Ribeiro Lopes **Matrícula:** 20170033039

# **Introdução**
Este trabalho tem como objetivo desenvolver uma spellchecker utilizando tabela hash.
O spell checker é um programa que testa as palavras de um texto contra um dicionário, se uma determinada palavra do texto é encontrada no dicionário, presume-se que ela está escrita corretamente.Se a palavra não é encontrada no dicionário, considera-se que ela esteja escrita de forma incorreta ou que o dicionário em questão ainda não a contém.

# Função de Hash
Uma função de hash tem como objetivo transformar o que vai ser guardado em um valor inteiro para daí determinar sua posição na tabela hash.A função de hash utilizada no desenvolvimento deste trabalho foi uma função chamada djb2 que é uma das melhores funções de hash para palavras. Seu funcionamento é simples, o valor de hash é inicializado em um número primo grande(normalmente 5381) depois disso o valor de hash será este número vezes 33 adicionado o valor da letra em ASIIC isso para cada letra da palavra.

Observe a implementação dela abaixo:

![](https://lh4.googleusercontent.com/PkcSLfMRMQ6-3aNJm4TE5n-9TURWt1xoSHFWf1kt99a1qPGaFsmOoFd5JmZ0xBILDhuv5wpC_hnmuyW6GY20UnCB6dqwPSgtgt6mZOErw98SgbmKRfkUQy_DIQHdX0YfGsTvI2ID)

Quando vamos inserir um novo elemento na nossa tabela depois de calcularmos o valor de hash para definir o local onde esse elemento vai ficar tiramos o mod (resto da divisão inteira)do valor de hash de acordo com a quantidade de buckets que a nossa tabela tem, por mais que nossa função de hash seja boa, por temos um número limitado de buckets dependendo da quantidade de itens que queremos inserir quase sempre vai gerar colisões ,ou seja, itens caindo no mesmo bucket, para tratarmos essas colisões temos várias maneiras.

# **Tratamento de colisão**

## **Encadeamento (chaining)**

Encadeamento é uma das maneiras mais simples de resolução de colisão. Com esse tratamento cada elemento da tabela de hash é uma lista encadeada. Para inserir um item na tabela basta inserir esse item na lista encadeada específica caso tenha colisão todos esses itens ficaram na mesma lista. Na hora de pesquisar basta ir na lista correspondente daquele item e olhar se ele está lá ou não.

![](https://lh4.googleusercontent.com/enBaL0CfVRKYs7LHbLmymr-D__rBKQIQnucOfh7OPY6Y4VPmN2pTxKy0_X_II3KrGIo0hjgXxOxs2KS_DTwe_hXrvjBKkeLZSf6fxzM)

O custo de inserção é sempre contínuo pois basta definir o valor de hash e dar um prepend neste item na lista, já o custo de pesquisa varia com a função de hash utilizada, se ele distribui bem ou não os itens, e com a quantidade de buckets. Se tivermos uma boa função de hash a pesquisa terá uma tempo de O(M/N)  onde M é a quantidade de itens inseridos, N é a quantidade de buckets. 

Implementação da inserção e pesquisa usando encadeamento utilizando C++:

**Inserção**:

![](https://lh4.googleusercontent.com/XUDc5uLgzVxE2UT-DebN1QC-w66ojdoVAgvbDUGP0K4qgc2LobjxvNjHGqgA92PboPd0QdCbd4Xo210VjyRj6oz2pvh8QQwfQP3OzQGrgLsvLI31md-07a6hIWysPzCdKokIA7rt)

**Pesquisa:**

![](https://lh5.googleusercontent.com/BIwflkbCJl4zUy1a1dsWnxhPEZMEfdZqDJ7QpwgbRI_tqILcRlU3bAqAhHHdbZZb_78HrlDKL5RbuIc7XDld7HHu4HoaiBBoeetRO7qf310q0XvH63iYZzbWqlqzUiB1PNggihAj)

A parte da implementação da lista encadeada e de todo resto pode ser encontrada [aqui](https://github.com/Rekran/T1-ED-Spellchecker/tree/master/Chaining).

Usando o código acima para carregar o dicionário cedido pelo professor e checar um total de palavras variando a quantidade de buckets e contando apenas o tempo que levou para pesquisar as palavras os resultados foram os seguintes:

![](https://lh3.googleusercontent.com/EiyB9RIupISeSq86UcbFZCq-XgqFJmOXm6wI8a-Z40gpLztBkgyi7F1ld72dRecjHAVI7xSuTu3oFittCM1sFarcSZsSTPQmqJTTASIRIMqewp1gHfb91q_y1Ou1BIf-iDPx_0vq)

No eixo x temos a quantidade de buckets e no eixo y temos o tempo em milisegundos.

Como podemos ver com o gráfico depois de  aproximadamente **1600 buckets** o tempo de pesquisa começa a estabilizar por volta de **500 ms** ,isso porque a função de hash é muito boa e espalha bem as palavras nos buckets.  

## **Linear probing** 

O endereçamento aberto linear é uma técnica de tratamento de colisões onde todos os itens são guardados em um array porém caso haja uma colisão o valor de hash desse item irá antes do mod ser incrementado de um em um até que o índice se refira a um  bucket vazio, e na hora da pesquisa a mesma coisa depois de calcular o valor de hash e tirar o mod se aquela posição for uma posição ocupada e não for aquele item terá que ser feito o incremento do mesmo jeito e comparar até achar aquele item e confirmar que ele está lá ou achar um bucket vazio e assim confirmar que o item não está nessa tabela.

Matematicamente a fórmula que define próximo índice ficaria assim:

![](https://lh6.googleusercontent.com/bpSHhoSSdB6X4j8OsSdcTnNdsHjQuCEwmbYcTsTxfsnlxUIO36fI8CCnRVVriCFGwiP7oO502btyUJVwIayn_7vZqMZQnFryrhtlE-AJs-EICCr4qGX_DHjMcPLc-UhjaHAG8g_X)

Exemplo de inserção usando linear probing:

![](https://lh6.googleusercontent.com/r4uW4jQlcQ81r3Ykd8vKvdD8AFalK-YmkPEcYVl4HnTIkXj2EDr8PT9_cl3kcd0OIJE3h1a2v89JEXBfokaeiWRVapG1FpdJLzZ3zk4CYymgGWCxzPYyGE3wZiEtmqK0V66Lu0TE)

Para a utilização desse modo de tratamento de colisão o número de itens a serem inseridos nesta tabela tem que ser menor ou igual ou número de buckets

Quanto ao custo da inserção e da pesquisa não dá para atribuir um valor pois seria constante caso não tenha nenhuma colisão ,mas como é difícil não ocorrer colisões o custo passa a ser uma probabilidade de alguém tá ocupando ou não o bucket correspondente daquele item e os seus subsequentes.

Implementação da inserção e pesquisa usando linear probing usando C++:

**Inserção:**

![](https://lh3.googleusercontent.com/kMyEWjiWWYcAfa5l6nvJPH6PMOv9CNMN6qmCihmN15VBhz6GQoye0u9GjpBdYrFxMoNsFh61jTF8RxukPDDa1lkBG4vnh67RhZrBB0Xy9Ie6wDs7GKw1PZMLbyqtHRfQBlDtKSEz)

**Pesquisa:**

![](https://lh4.googleusercontent.com/gjYvCDGPLsgWDp1RVC04MWHnYz7w9umzR3ceNvq_3nte-UoBt-WK5-WiW3VAZ0DSgx0s3hSlnzjgj4PhrHLc2BV25OAaEdzYwZXGnOyd5x4DgDqR7xp5o0AQa0LOw2Ow9IczjAC-)

Todo o resto da implementação pode ser encontrado [aqui](https://github.com/Rekran/T1-ED-Spellchecker/tree/master/Linear-Probing).

Utilizando o dicionário cedido pelo professor que tem aproximadamente **308 mil palavras** no código apresentado ,comparando a constituição brasileira o resultado foi o seguinte:

 Utilizando **310 mil buckets** é necessário **34000 ms** e o tempo estabiliza com **370 mil buckets** com um tempo de **29 ms**.

## **Quadratic probing**

O quadratic probing tem basicamente o mesmo funcionamento do Linear probing, mas agora o incremento é feito não mais de um em um e sim com  o quadrado do próximo valor de incremento.

Neste caso a fórmula que define o valor da próxima índice fica assim:

![](https://lh5.googleusercontent.com/VzAwzd6iZ-LAbo9FMLYyXrHdcc9Se-6U8u0tDP1kyWQrOTkJAl2QOUhxL91GXryYlfa25XZ3BoARR3LmwGEBZ2xiwoE9A929KK7PY8OyGzJKHyLahLoGGqUHIvksoIpG18hVswjS)

Exemplo de inserção usando quadratic probing:

![](https://lh4.googleusercontent.com/e2PL5v4G0Qq70xvZgT5SWF3BrvdoOwIcgva8FAbHz04nJqrSITSc9XME1G31GuKgGXYGNYM7DgZcz9jzi9v38tqA1dygF7c9EajJvqI7O-mCN7KnVVgrkl3Wo_nINY-Ez5M4S9j6)

Quanto ao custo ,é mesma coisa da linear probing também não existe um custo estabelecido e sim uma probabilidade do próximo índice está ocupado ou não.

Implementação da inserção e pesquisa usando quadratic probing usando C++:

**Inserção:**

![](https://lh5.googleusercontent.com/cPJWotC9rLjdcFznaZErLqKnoRzrpG9xZ1eJwsRRX8-nY90AYEZE4F_jvHf1uHxAg2MdUWqDKaVlejfZIkZqmujjNAR9hAszkI6ckuOzr_X9zHBs6vvfpG5dlsV-JEvK8Dk1LtJd)

**Pesquisa:**

![](https://lh6.googleusercontent.com/DZR09UTT4z_LdAFAKJS3l-UzPurmdd4REGYrbfqHwhce_kBzmGf99phHh7D3WsRDRQIyHrQ4LZuZjnUeJz0sxzJ-Ck3dHo6uNupDRkO-14VtePUijFtbpC2koV5JjWTGvad6_bDG)

Todo o resto da implementação pode ser encontrado [aqui](https://github.com/Rekran/T1-ED-Spellchecker/tree/master/Quadratic-Probing).

Utilizando o mesmo dicionário do **linear** para comparar o mesmo texto com o quadratic resultado foi o seguinte:

Utilizando **310 mil buckets **é necessário **312 ms** , para atingir  o resultado onde o  linear é estabilizado que é de **29 ms** são necessários apenas  **340 buckets**,já o quadratic estabiliza por volta do de **370 mil buckets** com um tempo de **18 ms**.

Comparando a **quadratic** com a **linear** em relação ao tempo de pesquisa em função do número de buckets temos o seguinte resultado:

![](https://lh5.googleusercontent.com/gb5-Th8hbwjUm7sXrIqH2dqSi2Nn94m7eowfirVbaFXcQZYywE0SCkk8vHVJzQt1IStRwcNju78TbktL8FyB6TNWJ1bx8rZZI2vODz2vW0Wc3vGiLJmnGCwClM04rqmQ5rFV8os2)

como podemos ver pelo e pelos números apresentados a **quadratic** é bem superior a **linear** começando mais rápida e permanecendo assim com o aumento do número de buckets.

# Extra

Para a atividade extra do trabalho foi escolhida a linguagem **java** para ser implementado um **spellchecker** utilizando a tabela hash nativa da linguagem.

### Implementação em Java

Foi utilizado um HashMap para armazenar os dados do dicionário. HashMap trabalha com o conceito de Key- value, ou seja, cada elemento de sua lista possui uma chave e valor associado. Assim podemos realizar uma busca rápida através da chave, sem precisar percorrer toda a lista.
A implementação de HashMap fornece desempenho em tempo constante para operações básicas get() e put(), assumindo que a função hash dispersa os elementos corretamente entre os buckets.
A classe HashMap é equivalente a Hashtable, exceto que ela não está sincronizada e permite valores nulos.
Observe a implementação do nosso código abaixo:

![](https://lh4.googleusercontent.com/06WdeFRXWHTCRd2Cfe4H4WaklVxo2LwK9bVf7_7FuMcUaZDi0aH5-Hmr-F65XVMZ2zcEhauZYVNAvjaiT4hZ9rDtRMbE7TCz_KVhDcMC-65jCNZOf6Yyri-cvXrZfnNO23NBQ3bvTkalwoCh2Q)

Adicionamos o arquivo dentro de um ArrayList de String, que implementa todas as operações de lista opcionais e permite todos os elementos, além de implementar a interface List, a classe ArrayList fornece métodos para manipular o tamanho da matriz que é usada internamente para armazenar a lista diferentemente de um array.

![](https://lh6.googleusercontent.com/ItY2cIyTFyDqoXMpYjUD1jJzbmmiBv3XvXSO8N2NnEatSrVbtoG0CKB1FOoBj9i27jHbM7UXfAsmeCzzeUF1m5UfdpUKKnDxjSHPXm8T)

Então percorremos todo o ArrayList e verificamos se cada elemento está no dicionário. Utilizamos o próprio valor de cada elemento como chave.

![](https://lh4.googleusercontent.com/UtUiw2Vp0DIiGt3mAd9dLtdNKAT0apKHwbLsXr-CknoskLBpsJ4F_3N2Ygzxbhu2ZqeACs4U4Bju4tMmhAozkfZvYKan2aiRR_4aws5H)

Toda a implementação pode ser encontrada [aqui](https://github.com/Rekran/T1-ED-Spellchecker/tree/master/SpellChecker(Java)).
### Resultados:

O dicionário utilizado foi o mesmo dado pelo professor, contendo 307855 palavras.
O texto usado para comparar com o dicionário contem 83.763 palavras. 
O tempo que levou para percorrer o HashMap sem exibir mensagem das palavras que falharam, analisando apenas o tempo que leva para percorrer todo o dicionário:

![](https://lh3.googleusercontent.com/41OIqN4B1E0uLdFQZpFGD9tONA5vNyKU6KXJpmvAf7M9S2cmuTttb0USHQ7nYpQw1vuDFeKk_eyKqA-m73b_e2_HLEsbFtDL7kW-rq2bVGloAcfNH68_P1ag1RuGnLI0jHB0aj5CwQuHkMG8Yg)


O tempo que levou para percorrer o HashMap exibindo mensagem das palavras que não foram encontradas no dicionário:

![](https://lh5.googleusercontent.com/BFWrXVOHVlwHt2Un9xlSorVBh6kOtx3P5cnO4X8V8rHO-llZ0TkGWH7rpQFWsp369MiuTx_7yUHYXzqfgVoXtkPIu62qwVK5AV3-oOrN2yI9Pj8s0usng5YveoJiMkSEhNud5vtCvIzwWlOSEg)

Pegando o melhor caso da implementação em **c++** e comparando com a implementação em java , a do **c++** é mais rápida com um tempo de **18 ms** contra um tempo de **94 ms** do **java** 5 vezes mais rápida, mas isso se deve ao fato que na implementação em **c++** foi utilizada um função de hash ótima para string , já no  HashMap() do **java ** é utilizado um função de hash mais geral, oque pode deixá-la mais lenta em alguns casos.


## Referências:

Slides do Professor CHRISTIAN

[Linear probing(wikipedia)](https://en.wikipedia.org/wiki/Linear_probing)

[Quadratic probing(wikipedia)](https://en.wikipedia.org/wiki/Quadratic_probing)

[Hashing Introduction](https://www.geeksforgeeks.org/hashing-set-1-introduction/)

[Oracle HashMap](https://docs.oracle.com/javase/8/docs/api/java/util/HashMap.html)

[Oracle ArrayList](https://docs.oracle.com/javase/8/docs/api/java/util/ArrayList.html)

