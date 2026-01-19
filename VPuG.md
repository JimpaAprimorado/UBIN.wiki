-------------------- VISUAL PLAY UBINS GODOT ------------------------------------

estou extremamente satisfeito. tudo se encaixou, matei 2 coelhos numa só cajadada.
isso é excepcionalmente oque eu precisava.
VPuG vai ser capaz de fabricar e moldar o futuro. agora eu percebo que isso é extraordinário. pois alem de ser uma nova linguagem de programação comun, poderei introduzir minhas metodologias e moldar o futuro. isso é incrivel. pois agora Usuários comuns podem se quiser utilizar VPuG para construir programas comuns por enquanto. de qualquer forma ja vou deixar bem claro qual será o caminho real que VPuG devera ir, no entanto isso chama muito mais atenção. isso pode ser realmente o pivot, a porta que abre realmente a chance do meu projeto ir em frente, talvez ate consiga alem de colaboradores, uma fonte de renda minima, isso irá me dar estabilidade de vida e poderei ter fóco absoluto neste projeto.


eu não vou gastar tempo em VPuG para faze-lo funcionar as coisas normais. vou sempre estar mirando em P3X, SO proprio ..... enfim, o meu fóco é este no entanto se alguem quiser colaborar, e sentir vontade de divergir (melhorar VPuG para construir programas convencionais), eu vou permitir a divergencia, no entanto deverá seguir meus parametros, isso garante que iremos chegar onde é realmente nescessário.
muito bem agora que ja estamos alinhados com isso.

primeira coisa que farei é criar um projeto godot, e ver se ele consegue executar o mesmo teste2.bin que fiz atravez do meu RMI1. se eu conseguir isso ja é um bom passo. apos isto irei fazer com que VPuG consiga gerar Ubins. fazendo isso o resto vem. ai eu posso construir o minimo visual de programar, para facilitar, e tambem construir um calculador interno que simula os resultados do programa final, apesar de lento vai servir para o proposito





--------------------------play.ubin-------------------------
arquivo gerado pelo executavel PlayUbins que permite a programação de forma visual.
no entanto antes mesmo de eu iniciar a fabricação do programa PlayUbins ja desenvolvi como o arquivo final será.
pensando em debug e facil visualização humana, fiz o arquivo Play.ubin ser simples, e programavel por texto tambem.
no entanto ja adianto a voces que programar em texto só vai funcionar para programas ultra simples, pois quando ganhar complexidade ficará gigantesco e para nós humanos será muito trabalhoso, por isso a existencia de PlayUbins (visual). Alen de que futuramente play.ubin se tornará diretamente bits oque sera dificil visualização.

muito bem apresento aqui então a sintaxe minima para a primeira versao, ja dizendo que tenho a sintaxe mais avançada, porem presciso apresentar apenas a basica para facilitar o entendimento inicial:

@LOAD:
#aqui declaramos os Ubins e MUbins a serem utilizados.(a ordem não importa)

@EST:
#aqui são declarados os dados referenciais estáticos.

@COMP:
#aqui são declarados os dados referenciais compartilhados.(fará mais sentido no futuro)

@CPU_1: 
#_1 indica róde na cpu1, se quiser pode fazer tambem @CPU_5!_1 ou @CPU_5!_? que significa rode na cpu5 se não existe rode na 1 ou ? = qualquer cpu disponivel.
#aqui montamos os Ubins e MUbins desejados na ordem desejada.


então fiz:

@LOAD:
Ubin.start, Ubin.exit, Ubin.print, Ubin.S1, Ubin.S2

@EST:
@COMP:
@CPU_1:
start -> S1 -> S2 -> print -> exit


simples, porem não se empolguem, este código é inicial, simples para começar, porem como eu disse vai exigir mais semantica. porem para iniciar esta ótimo.

agora vou explicar oque cada Ubin faz:

start Ubin que inicializa o processo, neste caso 1 só.
S1 Ubin que tem entrada (0) faz a soma de 2+3 ja predefinidos internamente, e retorna 5 na saida[1]
S2 Ubin que tem entrada (1) faz soma input(1)+5 com saida[1]
print Ubin que joga na RAX e RMI lê entregando resultado no terminal.
exit Ubin que finaliza todo proscessamento.


um exemplo pode explicar muito mais: imagine que fizemos este arquivo play.ubin usando o programa PlayUbins.
=====================================================
arquivo play.ubin: #linguagem ainda em desenvolvimento.

@LOAD: #carregar ubins
soma.bin, emit.bin, start.bin, exit.bin, print.bin

@EST: #estaticos
#[1]=int [2]=float [3]=str
[1]-{
	[1]-> 50
}

@COMP_1: #compartilhavel. bolsa1 de variaveis compartilhadas(variaveis imutaveis=constantes ja visto anteriormente, montada embaixo dos @CPUs)

@CPU_1: #programa será executado na cpu1

[1]->(0) start [0]-> (@EST[1,1]->)emit[1]->(1,(1,|)soma[1]->)soma[1]->(1) print[1]->(0) exit

#pode ser representado assim tambem:

#[1]->(0) start [0]->(@EST[1,1]->) emit [1]->
#	(1,(1,?) soma [1]->) soma [1]->
#	(1) print[1]->(0) exit

@SIN_cpu: #sinais para interação entre CPUs

@SIN_glob: #sinais globais é montado no topo da RAM pelo MP(mochila-principal) e serve pra mochilas se comunicarem(veja como bolsas laterais de uma mochila de verdade) MP devolve um ponteiro para RMI saber onde esta SIN_glob. 

#NOTA IMPORTANTE: @SIN_glob, ainda esta em fase conceitual, pois pode provocar erros se muitas mochilas estiverem instaladas.

==================================================

agora podemos simular o encadeamento de 2 Ubins soma, se vicemos a mochila ja instalada na RAM com CPU_1 ja compilado por RMI:

NOTA: como Ubins não podem ser acoplados dentro de outros Ubins faremos da seguinte forma:
;na representação asm:
;na parte da entrada do primeiro Ubin.soma


ao invez de criarmos soma1:
add rax, 5 
#e deixarmos este local como espaço para acoplar outro Ubin
add rax, 5

faremos um unico Ubin desta forma:

add rax, 5

sendo assim agora podemos encadear em linha os Ubins para construir um MUbin, este exemplo é simples porem é poderoso quando tivermos Ubins mais complexos.

agora como podemos ver o conceito se torna realidade. há parametros a serem estabelecidos para evitar erros, porem o primeiro passo ja foi dado, e isso ja é por si só um avanço muito importante.

