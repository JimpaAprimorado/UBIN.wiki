---------- TIPOS de UBINs ---------------
um Ubin com muitas entradas é diferente de Ubin com entradas de encaixe. eu terei sim Ubins com multiplas entradas RAX RBX etc... e com saidas tambem RAX RBX etc... porem se no meio eu precisar engatar algo, eu pego ubins menores equivalentes e encadeio manualmente, ou seja da trabalho no inicio, porem depois de feito o layout do MUbin em questão fica facil, eu só chamo ele. e no final la na frente IA o trasnforma em um Ubin completo

dados de entradas e saidas devem ser referenciais. possivel alterar o comportamento de um Ubin. internamente os bits que representão por ex:

MOV RAX, 5 ;adicionar em RAX o decimal 5(sera convertido para bits) se isso existe dentro de um Ubin ele é imutavel 5 ja é uma constante interna do Ubin, alguns poderão ser assim, porem alguns terão de usar referencial para @EST estaticos que podem ser definidos, dentro de PlayUbins.

e se quisermos criar um Ubin.soma2 que aceite 2 entradas? facil:

ADD RAX, RBX ;se rax=(1)#entrada 1 e rbx=(2)#entrada 2 ja adicionamos 2 em 1 assim ele ja devolve a soma em rax. podemos tambem fazer com que soma2 tenha duas saidas, uma o resultado em rax e a segunda saida com o mesmo valor de entrada que veio de RBX e continua passando. porem para não elevar a complexidade agora, vamos averiguar outro problema.

percebemos aqui que Ubins são reais, é possivel fazer, é possivel controlar, no entanto ainda temos alguns problemas primitivos. Vamos ainda continuar vendo somente numeros inteiros, sendo assim pensemos:

como eu consigo enviar um numero para RAX? ou RBX?. Quando temos em Ubin.soma um numero 5 interno é facil. mais agora quando temos que colocar um número na entrada tudo fica um pouco mais complexo:

pensei em varias possibilidades:

1- podemos criar um conversor de ASCII para bytes, e depois de ler play.ubin ja sabemos qual numero(que agora é byte) vai em qual Ubin. RMI avalia o metadados do Ubin especifico, encontra o offset de entrada para rax e altera dirétamente nos bits do Ubin, durante a montagem. isso funciona, mais é complicado.

2- podemos criar um interpretador de play.ubin que vai transformar todos numeros(pense só em inteiros por hora) em bytes, vai alocar junto aos @EST e terems que criar um Ubin.emit real que coleta da F-RAM via RSP os bytes relativos de entrada ex:

ubin.emit: MOV RAX, [RSP]#seria +- isso. porem é lento, e se tiver muitas entradas teremos muitas chamadas a ram. isso é pessimo.

3- pelo offset de binários, podemos percorrer um Ubin por completo, byte a byte, sendo assim, podemos alterar diréto naquele numero inteiro de entrada:
ex soma.bin:

add RAX, 5 #este 5 esta em algum lugar no binário de soma.bin, se encontrarmos podemos alteralo, mais existem problemas se não seguirmos regras. 
RAX é 64bis, então ainda que estamos enviando sómente um numero 5 que apos compilado pelo nasm teremos 0b101 3 bits apenas.(lembre-se do MULT-BAND-REG da dó gastar 64bits para usar 3 bits só.) acabamos por gastar 64bits fixos, logo 8bytes. 

1 pergunta:
	1- será que realmente ao converter um código asm para bin, mantem 64bits pra representar o numero 5?
e a resposta é não, quando adicionamos um imediato em ASSEMBLY representando como decimal = 5 NASM muda o padrão de bytes para representalo, e provavelmente irá tratalo como 16bits. por isso desenvolvi a sentinela, ela é declarada em HEX = 0xFFFFFFFFFFFFFFFF, isso obriga ao NASM a manter os 64bits durante a compilação para binario, assim meu Ubin fica previsivel, uma minima desvantagem é que ele ocupa mais espaço, pois se utilizarmos apenas numeros pequenos não precisariamos de tantos bits, no entanto como o objetivo final é que entradas sejam dinamicas, e possam ser alteradas em tempo real, fui obrigado a tornar Ubin com bits fixos de entrada = 64bits. este é o real motivo de que @EST: aceite ate 64bits de dados por estatico("variavel constante inicial").

outro detalhe que me fez seguir este procedimento foi que para qualquer alteração de imediatos que ocupem tamanhos diferentes teria que recompilar tudo dinovo devido ao offset mudar, se estivermos programando em tempo real com o programa vivo ficar esperando recompilar niguem aguenta


até então temos este sistema:

x.bin montado por RMI junta + y.bin e assim vai. depois bota pra executar, ai tudo vai parecer um unico código. ate ai tudo bem, da certo porque cada binário é completo por si só. 

---------ENTRADAS / SAIDAS de MU/Ubins--------

o principal nescessário para o funcionamento de MU/Ubins são suas entradas e saidas.

para que isso funcione iniciei uma ideia(ainda esta em fase de desenvolvimento):

RAX é a entrada 1, portanto tambem a saida 1.

queria fazer com que foce possivel construir MUbins utilizando Ubins, porem tinha em mente poder acoplar Ubins dentro de outros Ubins, e percebi que isso não será facilmente aplicavel, Ubins são conjuntos de bytes, então precisamos saber em quantos bytes devemos encaixar o proximo Ubin. Como eu encontrarei o "ponteiro" exato?

asm:

soma.bin(um Ubin de soma + 10 constante imutavel):

;-> entrada normal
ADD RAX, 5 ;adiciono 5 em rax. (este ubin pega da entrada um numero e acrescenta 5 e depois acrescenta + 5)
;(2)-> aqui fica entrada extra
ADD RAX, 5 ;adiciona +5
;-> saida final

sei que esse exemplo é muito bobo, mais é nescessário. então agora este código em asm será convertido para bits. porem como vou encontrar a entrada (2)?

é dificil esta implementação pois estou no nivel ASSEMBLY, então fico dependente do NASM, se eu estivesse em byte a byte isso não seria problema, mais como disse anteriormente não posso atrazar o desenvolvimento do projeto.

então descidi que para fabricação de MUbins iremos utilizar encadeamentos de Ubins em linha.
este método não irá engessar o projeto, visto que MUbins podem acoplar outros MUbins com mais facilidade, pois entradas e saidas internas de MUbins podem ser mais facilmente alteradas doque Ubins.

então Ubins acoplados em linha com outros Ubins se tornam MUbin
MUbins podem ser encadeados em linha com outros Ubins/MUbins
MUbins podem tambem acoplar dentro de outros MUbins, porque possuiem offsets internos conhecidos.








