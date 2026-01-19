------------------- OQUE APRENDI FAZENDO RMI3 -----------------------------

agora vamos discutir oque eu aprendi com esse teste2.bin usando RMI1.

primeira coisa é que os IUbins, tem de ser diversos:

o ultimo IUbin por ex não mexe no r14.
os outros IUbins de salto, ainda sim são divergentes, alguns tem que:
add r14
sub r15
e outros tem que :
add r14
sub r15
por enquanto estou com programa minusculo, no entanto ja posso prever outros IUbins de jmp que terão:
sub r14
add r15
ou 
sub r14
sub r15


isso ja me da um total de 5 IUbins, 4 com alterações de r14 e 1 sem r14 para IUbin final.
vantagens dos IUbins, são simples uma vez que r14 e r15 ja estão definidos estes IUbins funcionam perfeitamente.
desvantagens, a questão de muitos saltos me preocupa, pois para um pequeno programa desses ja fiz muitos saltos. no entanto eu estou fazendo isso pensando em grande escala e sei que replicar muitos e muitos códigos, torna o programa gigante em bytes na ram, mais tambem entendo que se eu crio esse esquema, torno muito menor o programa no HD. talvez poderia desenvolver um sistema que é armazenado desta forma, e ao ser montado por RMI fique linear grande. é um detalhe de arquitetura de software, bom que eu posso muda-lo a qualquer momento sem comprometer o sistema. então por isso vou manter a utilização destes IUbins de saltos ate que seja nescessário não mais usa-los

então oque acontece aqui é muito mais profundo doque parece, como IUbins jmp são controle de fluxo e IUbins registradores são entradas, eu consigo um programa altamente plastico, modelavel alteravel, IA pode modificar atravez de CBTR/@MOD os saltos dos IUbins mudando a ordem de execução. isso não é tão interessante em tempo real, como é mais interessante antes de executar, pois oque acnotece é que pode haver alguns momentos em que um dado em rax por ex pode ser um resultante exato do qual o programa ira nescecitar la na frente, então podemos modificar a ordem de execução de modo a aproveitar que o dado N esta em rax ainda e ja tratar a parte do código que nescecita deste mesmo dado N. ainda há problemas pois se a parte do codigo X utilizar os mesmos registradores que a parte principal iria utilizar, pode destruir os dados contidos neles. então essa regra é vantajosa, no entanto só quando uma parte do código não "estraga" os dados contidos de outra parte. então essa regra é vantajosa, no entanto só quando uma parte do código não "estraga" os dados de regsitradores de outra parte do código. de qualquer forma quem deverá calcular oque será mais vantajoso será IA devido a sua alta capacidade matemática.

não nescessáriamente é uma regra só mudar os saltos em caso de não destruição de dados em regsitradores especificos; mesmo que registradores sejão destruidos no processo, IA deverá calcular, pois talvez ainda seja mais vantajoso guardar os dados dos registradores a serem alterados em F-RAM, saltar, tratar oque é nescessário para aproveitamento dos dados contidos em registradores que são dados iguais em varias partes, e depois recuperar os dados corretos em F-RAM para retornar a linha comun, e esse processo apos ser totalmente otimizado teremos um novo fluxo de programa, este novo fluxo pode ser salvo como um novo programa, e IA pode repassar novamente conferindo, pois novas otimizações podem surgir, ate que não haja mais oque melhorar

pooderia ir alem, sabendo que o programa alem de conter dados estaticos, tambem terá dados dinamicos, e isso gera inumeras possibilidades, onde IA pode testar entradas dinamicas mutaveis e fazer ajustes tambem. por isso a necessidade crucial de CBTR poder ser incluido para consumidores finais, onde pode conter tambem IA incluida para otmizações. Muitos usuários colaborando com melhorias torna a evolução do programa mais rapida doque numca, desde-que o prgrama envie relatorios ao BDD Ubins, onde "IA-mae" fica responsavel por ver quais diretivas deve tomar sobre as otimizações para encontrar o melhor resultado. e isso é porque ainda não chegamos nas otimizações reais dos MUbins, alem da Maxima interpretação IA-Humano, ja que tudo visual que existe utiliza o modelo P3X

plasticidade no armazenamento
linearidade na execução final

CBTR não nescessariamente será obrigatorio para consumidor final, veja CBTR torna a mochila insegura, então esta inclusão para consumidores finais, são para quem quer ajudar no desenvolvimento e melhorias do programa em questão. de qualquer forma para uma mochila super segura, quase impenetravel, é crucial para clientes que esperam isso, utilizem a versão do programa sem CBTR, podemos dizer que é a versão estavel e segura


IUbins de entrada. estou pensando que iniciei o conceito de Ubins ja fazendo MUbins, acredito que há como criar Ubins ainda menores e mais precisos, dos quais me dará mais controle ainda sobre o código, quase como se eu estivesse escrevendo byte a byte. ou seja, talvez eu não precise de IUbins como entradas rax rbx etc... oque acontece é que em casos de um programa ser montado pensando em ser replicado Ubins(prgrama linear), posso fazer com que RMI altere dirétamente nos imediatos de Ubins, assim IUbins de entrada só existem se o programa for montado plasticamente.

vou nomear os 2 sistemas de montagem:
1- montagem plastica = MODO PLAS significa que o código não possui duplicações de Ubins, e utiliza IUbins de entradas, alem de usar muitos saltos
2- montagem na linha = MODO LIN  significa que o código é grande pois replica N vezes os Ubins, não utiliza IUbins de entradas, e possui minimos saltos.

quando se trata de definir oque pode ser um menor Ubin possivel, a limitação é ISA, ou seja o menor Ubin possivel pode ser exatamente uma instrução ISA


=================================================================================================
estou progredindo e estou começando a entender de verdade ASM. espero realmente daquia pouco tempo ja estar bem avançado. agora faremos o seguinte. faremos com que RMI leia play.ubin, o documento que rege a forma de montagem. pois só com isso eu poderei alterar os imediatos. (lembrando que meus Ubins terão sentinelas para RMI reconhecer onde alterar imediatos). mais antes existe uma decisão que preciso tomar:

ate então estamos neste modelo:
-RMI2-
1- RMI monta Ubins encadeados. no entanto em codigos grandes Ubins naturalmente serão repetidos na montagem, porem com imediatos diferentes, isso tornaria a escalabilidade muito custosa em termos de espaço ocupado na ram, mais sim com certeza é o modelo mais rapido, visto que CPU proscessa o código em linha reta.

agora estou pensando em algo um pouco mais avançado:

----------------------RMI3-----------------------------
2- RMI carrega todos Ubins que serão utilizados no programa, declarados em play.ubin, no entanto ele não vai montar repetindo ubins. veja minha ideia:

suponha estas como dependencias do meu programa @DEP:
start.bin, s1.bin, s2.bin, print.bin, exit.bin

agora veja um pseudo play.ubin simples em @CPU_1:
start.bin [0]->(5,5) s1.bin [1]->([1], 3) s1.bin [1]->([1]) s2.bin [1]->([1]) print.bin [1]->(0) exit.bin


ABI de parametros entrada e saida de Ubins:
(rax, rbx, rcx) entradas
[rax, rbx, rcx] saidas
[r14] salto RIP


s1:
BITS 64
add rax, rbx

s2:
BITS 64
add rax, 6

neste sistema eu proponho o seguinte:

onde tem parametros de entrada como ex: (5,5) preciso criar um Ubin interno, o chamarei de IUbin(internoUbin):
supondo agora IUbin = rax.bin este irá fazer o seguinte:

rax.bin:
BITS 64
mov rax, 0xFFFFFFFFFFFFFFFF


rbx.bin:
BITS 64
mov rbx, 0xFFFFFFFFFFFFFFFF

estes IUbin são especificos para alterar (5,5) -> RMI lê play.ubin, e instala estes IUbins alterando suas sentinelas para valor descrito em play.ubin.

agora oque eu imagino:
ao invez de montar tudo encadeado e replicar varios Ubins iguais, proponho trabalhar com jmp da seguinte forma:

RMI montará os Ubins em um local da F-RAM a ordem não importa:
print.bin, exit.bin, start.bin, s1.bin, s2.bin

e depois disto ele montará os IUbins, e é aqui que a coisa fica interesante, pois terei +1 IUbin:

jmp.bin:
BITS 64
jmp 0xFFFFFFFFFFFFFFFF

este IUBIN servirá para que RMI monte uma sequencia real onde CPU proscessará:

apesar de eu só ter 1 Ubin de cada, meus IUbins serão encadeados e repetitivos, porem são menores doque Ubins e MUbins. acontecerá que:
irei montar uma sequencia de IUBINS com chamadas jmp para cada MU/Ubin de forma a seguir mesma ordem de play.ubin, no entanto isso torna o código total menor, e apenas com dados realmente importantes ex:

NOTA: sempre que MU/Ubin terminar deverá voltar para quem chamou

F-RAM:
print.bin, exit.bin, start.bin, s1.bin, s2.bin, [1], [2], [3], [4], [5], [6], [7], [8], [9]

CODIGO REAL MONTADO:
[1]jmp.bin(com sentinela para start.bin)
retorna para final de [1] que vai pra [2]
[2]rax.bin(altera rax = 5)
[3]rbx.bin(altera rbx = 5)(estes IUBINS contem valores alterados por RMI antes da montagem)
[4]jmp.bin(salta para s1.bin)
s1.bin devolve
[5]rbx.bin(altera rbx = 3)
[6]jmp.bin(salta para s1.bin)
s1.bin devolve
[7]jmp.bin(salta para s2.bin)
s2.bin devolve
[8]jmp.bin(salta para print.bin)
print.bin devolve
[9]jmp.bin(salta para exit.bin)

2 problemas:

1- pode ficar lento a principio porque agora estamos utilizando muitos JMPs:
	sim pode ficar lento, no entanto com a introdução de MUbins que são aninhamentos de Ubins predefinidos teremos mais versatilidade e agilidade de proscessamento.
	
2- como fazer Ubins devolverem? sem usar call ret? e fazer jmp funcionar?:
	r14 -> todos Ubins no final do codigo RMI monta um jmpr14.bin: 
		BITS 64
		jmp r14
		
		isso faz ele voltar para jmp.bin que o chamou.
	fazemos em jmp.bin:
		mov r14, endereço_de_retorno
		jmp ubin.bin


IUbins são apenas Ubins, só que eu uso o termo IUbins para referencia-los mais facilmente durante uma conversa.
agora eu pensei muito sobre este método, e ele é sim mais lento doque encadear muitos Ubins juntos, a diferença é que eu pensei longe, inicialmente haverá muitos jmps, no entanto quando for montados MUbins eles serão um encadeamento de Ubins, no qual seria equivalente ao modelo anterior, oque ja o torna mais rapido, e enfim quando IA alterar MUbins para um Ubin otimizado será extremamente rapido, lembrando tambem que na computação oque mais será usado futuramente serão Ubins gigantes feitos por IA e MUbins gigantes. sendo assim haverá menos JMPs

========================================================================================
agora preciso fazer RMI ler play.ubin. inicialmente faremos o seguinte:

dentro de play.ubin:
@UBINS:
start.bin, exit.bin, s1.bin, s2.bin, print.bin
@MUBINS:
@IUBINS:
jmp.bin, rax.bin, rbx.bin
@CPU_1:
start -> (3)rax[1] -> (5)rbx[2] -> s1 -> s2 -> print -> exit

visualmente seria isto, no entanto vou representar como realmente acontece:

jmp.bin(start.bin) 	->
rax.bin(3) 			->
rbx.bin(5)			->
jmp.bin(s1.bin)		->
jmp.bin(s2.bin)		->
jmp.bin(print.bin)	->
jmp.bin(exit.bin)	->

a cada chamada de IUbin JMP.bin exige retorno de Ubin, em rax.bin por ex corre em linha diréta sem jmp.


por enquanto vamos fazer simples, faremos apenas RMI ler este arquivo com exatamente estes dados inclusive sem comentario = # então RMI tera de ser capaz de apenas ler os ubins a serem carregados, jogar na ram cada um deles encadeados.

para cada ubin a ser carregado, RMI montara um IUbin jmpr14.bin, assim somaremos o size por ex:

start.bin + jmpr14.bin = Nsize
exit.bin + jmpr14.bin = Nsize 

importante lembrar que exit.bin não precisaria de jmp. no entanto RMI simples isso não interfere, porem depois introduzirei a remoção de jmpr14.bin em exit.bin

agora supondo que todos Ubins foram carregados e estão com seus respectivos tamanhos ja cadastrados

RMI agora monta encima dos Ubins o real código que é feito por IUbins:

na F-RAM será assim:
[Ubins][MUbins][IUbins]

expandindo, simulando nosso programa anterior:
[start + jmpr14 + exit + jmpr14 + s1 + jmpr14 + s2 + jmpr14 + print + jmpr14]+[]+
[jmp+rax+rbx+jmp+jmp+jmp+jmp]

quando cpu for inicializar ele começa nos IUbins então RIP deve iniciar no inicio de IUbins
sendo assim teremos um fluxo de controlhe e um fluxo de proscessamento.

=================================================================================================


para que funcione os estaticos e em realtime possamos alterar os valores, e caso quebre possamos 
reestabelecer o valor, precisamos fazer com que os estaticos sejam adicionados tambem na memoria.

então utilizaremos @EST para referenciar as entradas. veja:

@EST: #[1]=inteiros de ate 64bits.
[1]-{ (25)(40) }-


@CPU_1:
[1]->(0) start [0]->(@EST[1][1],@EST[1][2]) raxrbx [1,2]->([1],[2]) s1 -{
	[1]->(@EST[1][1]) rbx [2]}-A
	[1]}-A
A->([1],[2]) s1 [1]->(1) print [1] -> exit.

=====podemos deixar mais comprimido play.ubin veja:=========================

[1]-> start -> (@EST[1][1],@EST[1][2]) -> s1 -> ([1],@EST[1][1]) -> s1 -> print -> exit.

=============agora ainda mais comprimido====================================

[1]-> start -> (@E[1,1], @E[1,2]) s1 -> ([1], @E[1,1]) s1 -> print -> exit.

========para ser mais legivel e ainda comprimido podemos fazer:=============

[1]-> start ->(@E[1,1], @E[1,2]) s1 [1]->([1], @E[1,1]) s1 [1]->(1) print [1]-> exit.

==========ou podemos fazer como realmente acontece veja o código total=======

@UBINs:
start.bin, exit.bin, print.bin, s1.bin, s2.bin

@MUBINs:

@IUBINs:
jmp.bin, jmpr14.bin, rax.bin, rbx.bin

@EST:
[1]-{ (25)(40) }-

@CPU_1:
jmp(start)jmpr14	->
rax(@EST[1][1]		->
rbx(@EST[1][2]		->
jmp(s1)jmpr14		->
#aqui se eu fizer jmp(s2)jmpr14 s2 receberá a entrada 2 como a anterior, ou seja rbx = 40.
rbx(@EST[1][1]		->
jmp(s2)jmpr14		->
jmp(print)jmpr14	->
jmp(exit)			->

@MULBANREGs:
[1] -{
	| (0)()()()()()()() | (0)()()()()()()() | (0)()()()()()()() | (0)()()()()()()() |,
}-

============================================================================
por hora ignore @MULBANREGs por enquanto.

vale lembrar que jmpr14 não é nescessário ser representado, pois ele ja esta acoplado a cada MU/Ubin, no entanto o mencionei para facilitar o entendimento, mais no final sera assim:

@CPU_1:
jmp(start)		->
rax(@EST[1][1]	->
rbx(@EST[1][2]	->
jmp(s1)			->
rbx(@EST[1][1]	->
jmp(s2)			->
jmp(print)		->
jmp(exit)		->

=========================================================
para facilitar agora farei uma organização melhor, pastas:

RMIx86-64-{
	Ubins	-{start.bin, exit.bin, print.bin, etc...}-
	MUbins	-{for.bin, expand8x8.bin, etc...		}-
	IUbins	-{jmp.bin, rax.bin, a-b.bin, etc...		}-
	RMI		-{rmi.asm, baico.txt, etc..				}-
	RMI -> programa
}-

vamos fazer um outro programa que lê play.ubins, e gera um Ubin final funcional, ele ja vai estar em formato binário, ja vai conter toda estrutura montada com seus devidos offsets, e immediatos alterados, isso é interesante porque este programa vai gerar o binário total, e futuramente ele pode gerar um outro binário que chamaremos de metadados.bin que será introduzido antes do UBIN final na F-RAM, isso vai servir para que o proprio programa saiba onde está os offsets do @EST na F-RAM, porem inicialmente vamos deixar sómente Ubins+IUbins montados na F-RAM. talvez este seja o CBTR real, que futuramente se converterá para um "Ubin" e se auto incrementará dentro do programa, e em realtime ele será capaz de manipular as coisas. mais inicialmente será tratado como um outro programa diferente do RMI.

Componente		Agora			Futuro
play.ubin		texto			binário
CBTR			programa 		externo	Ubin
RMI				loader+executor	loader mínimo
Execução		dinâmica		direta
Mutação			offline	    	runtime controlado


quando se trata de sentinelas:
tudo é questão de offset. então eu pensei bem, acho que será interesante separar isto. vamos fazer o seguinte. o arquivo play.ubin ja vai entregar isto resolvido para cbtr. e isso não atrapalha cbtr. mesmo quando cbtr estiver dentro da ram, quem é utilizado para manipular as coisas é o programa PlayUbins, por tanto com o programa PlayUbins irá gerar o arquivo play.ubin eu posso tambem ja entregar tudo bem mastigado, ficaria assim


******************************************************************************************
@UBINs:
start.bin, exit.bin, print.bin, s1.bin
@MUbins:

@IUbins:
jmp.bin, jmpr14.bin, rax.bin, rbx.bin

@EST:
20, 40

@CPU_1:
jmp(start)	->
rax(@EST[1])->
rbx(@EST[2])->
jmp(s1)		->
jmp(print)	->
jmp(exit)	->


=====================com offsets========================
@UBINs:
start.bin 	-> (size=20, off=0)
jmpr14		-> (size=3, off=20)
print.bin 	-> (size=157, off=23)
jmpr14		-> (size=3, off=180)
s1.bin	  	-> (size=8, off=183)
jmpr14		-> (size=3, off=191)
exit.bin  	-> (size=1, off=194)


@MUBIns:
#vai seguir mesmo sistema de Ubins

@IUBINs:
jmp.bin -> (size=12, r14=2, r15=12)
rax.bin -> (size=7, rax=2)
rbx.bin -> (size=7, rbx=2)

@EST:
[20]	-> (size=8, off=195)
[40]	-> (size=8, off=203)

@CPU_1:
jmp(start)	-> (off=211, r14=223, r15=0)
rax(@EST[1])-> (off=223, rax=195)
rbx(@EST[2])-> (off=230, rbx=203)
jmp(s1)		-> (off=237, r14=249, r15=183)
jmp(print)	-> (off=249, r14=261, r15=23)
jmp(exit)	-> (off=261, r14=0"aqui não faz diferença", r15=194) -> 
endoffset=273 #offset real final dos IUbins.

@MULBANREGs:#reservado para dados visuais


então a montagem final será

monte todos @Ubins na ordem descrita, o offset deles é este.
IUbins não são instanciados em @IUBINs, la só mostra offset interno.
monte todos @EST
em @CPU_1 monte na ordem seguindo os offsets.

se em jmp(start) temos offset = 211 inicial e sabendo size = 12 ja sabemos que jmpr14.bin em r14 teremos 223
agora a unica coisa que CBTR terá de fazer é modificar os imediatos na montagem.

perceba que este código é legivel humanamente, porem tambem super importante para baixo nivel
o unico problema é que para codigos grandes vai ser estritamente impossivel programar textualmente, por isso PlayUbins é de suma importancia, é o programa visual que vai gerar este play.ubin isso se da porque a cada pequena mudança os offsets terão de ser recalculados, isso manualmente é impraticavel.

existe agora uma linha muito tenue, de qual caminho tomar:
1- criar PlayUbins na godot, usar c++ ou c para CBTR e RMI, e depois de avançado com MUbins etc.. construir um novo CBTR e RMI com proprios Ubins/MUbins.
beneficios:
mais velocidade de produção, Ubins ja se tornarão uteis imediatamente, incluindo funcionamento em SOs ja existentes, portabilidade facil. Ubins poderão ser chamados por qualquer linguamgem de programação para resolver problemas pesados etc...
contras:
Ubins terão de ser mais compativeis com SOs atuais, cria desvio, obriga a seguir parametros de syscall etc..
2-manter baixo nivel, atrazar construção de PlayUbins, continur programando em texto(montando play.ubin na mão), construir CBTR em assembly, investir nos Ubins e extrutura correta para Ubin revolucionario, construir framebuffer,desenvolver MULBANREGs, desnvolver base do motor P3X(ex:fraprite, átomos,moleculas), atravez disso desenvolver PlayUbins com Ubins, construir MUbins para complementar PlayUbins, com PlayUbins funcional, iniciar construção de SO(não é como um sistema operacional, é só uma mochila mae inicializadora de todas as outras), auto melhorar PlayUbins, iniciar introdução de IA, montar sistema de BDD online etc..
vantagens:
Ubins será exatamente como planejado, ele permitirá uma mudança de paradgmas irreversivel, P3X nascerá no meio de Ubins, SO nascerá naturalmente.
contras:
dificil implementação, resultado lento, dificuldade de encontrar colaboradores.


cojitar possibilidade de fazer arquivo play.ubin ser playubins.asm para facilitar, ou seja eu faço a programação visual via VisualPlayUbins, ele gera playubin.asm, então eu compilo playubin.asm com nasm para bytes, e CBTR lê o playubin.bin, ve as dependencias e as variaveis que devem ser montadas.

talvez seja ainda melhor se VPu(VisualPlayUbins) inicialmente ja incluir em playubin.asm os Ubins, sendo assim CBTR só compilaria. e RMI só monta, mais isso pode ser um problema futuro.



------------------ oque tenho ate agora -----------------------
tudo é relativo a arquitetura x86-64 compativel com AMD e INTEL

exeto VPu, todo o resto será feito via ASSEMBLY. para que eu consiga fazer as coisas com mais rapidez. e mantenha controle.

VisualPlayUbins -> ainda não existe.(programa que possibilita a fabricação do arquivo play.ubin de forma visual) ele será capaz de gerar play.ubin atravez das informações de metadados dos MU/Ubins e IUbins, para gerar offsets e entradas/saidas, e tambem organizar a linha de montagem dos mesmos). futuramente a ideia é que VPu seja uma mochila feita dos proprios IU/MU/Ubins, e contenha CBTR internamente para controlar outras mochilas, lembrar que para outra mochila seja ascecivel ela nescecita conter CBTR tambem, pois isso faz parte da segurança. inicialmente farei VPu simples usando GODOT, para gerar o arquivo play.ubin

CBTR -> lê arquivo play.ubin, carrega dependencias e gera um unico arquivo MUbinf (lembrar de no futuro gerar 2 MUbins, 1º MUbinD(mubin descartavel, responsavel apenas por inicialização do programa), 2º MUbinF(mubin final loop, programa em si que funciona o tempo integral)).

RMI -> por enquanto serve para carregar o MUbinf (futuramente será inicializador de mochilas)

MdP -> motor de partida ainda não existe. (vai servir como o inicializador da maquina, ele terá que preparar RAM, inicializar perifericos(HD, IO etc..) vai tambem carregar a primeira mochila, a mochila mae(SO minimo inicializador de todas outras mochilas).


@EST -> estaticos servem como referencial para montagem do arquivo final MUbinf. é apenas armazenamento estático numérico, ele serve apenas para entradas de IUbins. futuramente será incluido no arquivo MUbinf, permitindo programa se auto resetar sem reinicialização em caso de erros. importante: cojitar possibilidade de não ser nescessário duplicação de dados, ou seja manter cada dado em 64bits. e caso alterações em tempo real por VPu usar @MOD como um estado provisório de testes e desenvolvimento, e quando finalizar proscedimentos poderemos salvar o novo @EST ajustado a gosto e reinicializar Mochila.

@MULBANREGs -> ainda está só em conceito, preciso prepara-lo, este é o ponto chave do sistema, é onde a magia acontece, pois este espaço é reservado para representações visuais, ou seja; pixels representados pela arquitetura P3X.

@COMP -> talvez não será mais nescessário. idealizei com intuito de intercomunicação de CPUs, em caso de utilizarmos varias CPUs na mesma mochila, no entanto, estou pensando em outras possibilidades. (talvez usarei 1 CPU somente para tratar @MULBANREGs, e 1 CPU por mochila) isso pode ser um problema ou uma solução. estou pensando. nada definido ainda.

@SIN -> sinais, ainda só em conceito, serve para que mochilas possam deixar dados a amostra, @SIN não será alocado na F-RAM, a ideia é que seja um espaço de RAM física compartilhada por todas Mochilas. talvez desenvolva outro metodo, no entanto este é muito promissor, apesar de bem desafiador a implementação. com estes sinais posso garantir mais segurança nas Mochilas.


PUbins -> Pacote de Ubins é uma ideia que veio do incio do projeto, ela tenta ser um pacote de MU/Ubins onde outras linguagens podem usalás para resolver problemas complexos. ainda esta em fase conceitual, e não vou esforçar para faze-la, se alguem se interessar então posso dar parametros, estou priorizando coisas mais importantes.(se PUbins for pra frente, provavelmente ele será tratado como Ubins encadeados em linha sem salto, isso agilizará a construção do mesmo).

UMap -> ainda esta longe de ser produzido.

IA-Juntor -> longe de ser produzido.

outros detalhes estão ainda mais distantes ainda. estou tratando por ordem de prioridade.








---------------------- PENSAMENTOS que ajudam no desenvolvimento ---------------------------------------------------

 como funciona o CPU em termos de, ele lê uma instrução, e salta para a proxima, porem a instrução que ele ja utilizou é descartada?
 não tudo que ja esta na RAM fica la ate que alguem altere.
 
 onde fica estas instruções afinal? RAM-L1? 

o ponteiro de RIP é o ponteiro real físico do CPU, CPU lê apenas em linha reta, ele coleta da RAM ande o ponteiro RIP esta, coleta alguns bytes e leva uma "copia" para L1, L2, L3 uma memoria interna da CPU que é mais rapida. e isso explica porque LOOPs podem ser rapidos, pois mantem em L1.. os dados sempre quentes.

-------
percebo que na verdade existem 2 tipos de códigos. aqueles que rodam 1 vez e aqueles que entram em loop. um programa precisa dos 2 para funcionar, o primeiro passo é inicializar tudo, e isso vem com comandos descartaveis apos o segundo passo que é um loop que mantem o programa funcionando em tempo integral.

por isso durante construção de Ubins no futuro irei implementar essa divisão onde o primeiro conjunto de MUbinfinaldescartavel irá inicializar o programa dentro da mochila e será descartado posteriormente, ficando apenas MUbinffinal(MUbin final que realmente atua em tempo integral como forma de "loop")

------


na RAM sempre existe informações, a diferença é que ela vem com oque chamamos de lixo, pois seus bytes estão aleatorios.
se eu jogar RIP neste "lixo" oque acontece? CPU trava? CPU pode entrar em modo espera?

CPU lê oque esta no ponteiro de RIP independente doque esteja la, ou seja CPU funciona sempre, não trava. o problema é que CPU pode realmente executar instruções reais inimaginaveis, isso pode não só causar artefatos visuais etc.. como tambem pode consumir muita energia elétrica, isso depende de qual instrução a CPU esta executando. por falta de sorte tambem pode executar instruções que podem comprometer perifericos como HD etc.. mais isso é extremamente improvavel, pois CPU teria que executar exatamente as instruções corretas na ordem certa.

CPU não espera, o unico método real de fazer CPU esperar é criar um LOOP simples que espera uma resposta em algum endereço especifico ou registrador que tira do LOOP.

quem vai me dar o primeiro ponteiro RIP?
no nosso caso por enquanto SO utilizado. porem futuramente será o motor de partida ou RMI. apartir dai eu posso movimentar na RAM inteira e reler codigos, etc.. isso me permite alterar dados da ram a qualquer momento.

geralmente quando executamos um programa em SO por ex no linux, em ASSEMBLY nasm utilizamos CALL ou JMP, isso força RIP apontar para onde queremos, e CPU imediatamente inicia proscessamentos.


BOAS PRATICAS DE PROGRAMAÇÂO SÂO CRUCIAIS INICIALMENTE

RAM é lenta, porem ela passa a cada ciclo de CPU proximos bytes para L!,L2,L3 ..., por tanto se tenho um código linear, como posso ter ciclos mais rapidos doque a velocidade de RAM? não faz muito sentido em termos reais que: ao puxar comandos da RAM para L1... e dai pra CPU o tempo total de cada ciclo se considerarmos os comandos de 1 cicloCPU, será o tempo exato que demora pra vir da ram passar pela cache e depois cpu processar?

não, oque acontece é que RIP aponta pra RAM, CPU puxa pra L1 muitas instruções de uma vezada só, isso permite tempo para que CPU processe as instruções enquanto novas instruções estão sendo baixadas para L2, L3.

tambem parece que isso oscila bastante devido aos calculos, ou seja, na maior parte das vezes uma instrução exige muitos calculos internos na cpu. alem disso proximas instruções não consomem dados e sim novas instruções(um jogo de MOVs ADDs SUBs etc.. então isso cria um tempo ideal onde CPU consegue agir mais rapido, e quando termina todos dados espera chegar da cache novos parametros.

é extremamente importante pensar em manter proscessamento com cache quente, ou seja evitar coletar muitos dados da RAM via registradores como RSP para RAX por ex. o ideal é tratar o maximo de proscessamento interno de uma vez e depois que finalizar enviar para buffer. isso vem do programador, ele é quem vai participar disto. ou seja, inicialmente códigos podem ser lentos se mal planejados, a arquitetura correta é pegue a informação, tratea por completo, ou pelomenos o maximo que der, e libere para RAM novamente, se fizer isso, CPU ja vai ficar ocupada tempo suficiente ate que chegue novos dados para L3, L2 e L1.


---------STRING------------
String nada mais é doque apenas bits, o CPU só entende bits, então pela tabela ASCII cada caractere ocupa 1byte = 8bits, na verdade 7bits mais usamos em registradores 8bytes cada char.
ou seja na verdade String é oque nós determinamos que é. na verdade os bits podem ser somados subtraidos multiplicados, podemos fazer oque quisermos com eles, sendo assim é questão de convensão, e a tabela ASCII é uma delas. 
para interpretarmos como string temos que pegar a sequencia de bytes e enviar a um interpretador de strings. no caso por enquanto utilizaremos o print.bin.

frases maiores doque o suportado por RAX ou XMM ou AVX, exigem buffer(é a alocação de bytes na memoria ram de forma ordenada, no caso de Ubins trabalha de baixo para cima então adicionamos os bytes em subida.), no entanto não vamos focar nisto agora, pois a ideia é outra.

VEJA AGORA OQUE VAI MUDAR TUDO:

strings são formas 2d/3d que representam algo, logo estas não exigem proscessamento. oque acontece de verdade é que strings apenas são formas/formatos/pixels. sendo assim a unica coisa que CPU precisa fazer é movimenta-los de HD para RAM de RAM para video, e tambem escalonar ou encolher.

sendo assim podemos entender que não existe calculos para strings. ex:

vamos imaginar a letra A, para que ela apareça na tela, devemos enviar um conjunto de bits ja predeterminados, de modo que o monitor(tela) possa desenha-lo, podemos tambem entender que uma pintura, fóto, desenho ou qualquer outra coisa, tambem possui o mesmo comportamento, oque muda é, a quantidade de bits exigidos para o representar.

tendo isso em mente sabemos que para uma letra aparecer na tela, podemos criar o molde dela em bits. este molde pode ser tanto fixo, quanto tambem um vetor.
1- se fizermos um molde fixo, então sabemos o formato exato da letra e tambem seu tamanho a ocupar na ram.
2- se fizermos um molde vetorizado, então sabemos que o formato deve ser preservado, no entanto seu tamanho na tela poderá ser alterado, isso é poderoso porem para podermos fazer isso funcionar teremos que exigir proscessamento, e isso complica as coisas.

Mais e se eu diser que temos uma terceira opção meio termo entre as 2.
O meu projeto inicial era o P3X, então surgiu Ubin, e agora percebo que P3X irá resolver os problemas de Ubin, podemos utilizar o renderizador de P3X, e tratar strings como objetos3D. ou seja oque eu proponho é que não há mais 2D.

sendo assim trataremos uma letra/imagem/foto/desenho etc.. da mesma forma que tratamos modelos 3D em P3X.
tudo é atomos. então agora fica mais facil tratar strings. sendo assim caracteres serão apenas +1 modelo 3D de P3X.


lembrar que letras, numeros, imagens, qualquer coisa que será representada na tela nescecita ser representado por pixels, sendo assim deverá ser tratado com MULBANREGs.

por isso em RMI4 ou RMI5 iniciar o tratamento de @EST como estaticos de proscessamento e @MULBANREG como dados de representação visual.

isso muda tudo, pois IA agora podera entender facilmente as coisas, pense um pouco sobre isto. se temos agora uma divisão clara entre oque é proscesso e oque é representação visual.

se para tudo que aparece na tela agora é representado como um conjunto de átomos utilizando P3X. IA agora poderá entender o comportamento de qualquer linguagem humana, tanto letras, palavras, imagens etc... pois tudo tem apenas uma base fundamental. isso é muito, muito poderoso.




-------NUMEROS NEGATIVOS--------
pra fazer numeros negativos então eu posso fazer uma especie de referencia que parte o maximo comportado por dq pela metade, assim da metade prabaixo começa de 4999999 ate 0, e pracima 5000000, ate 9999999.
ok sempre usarei decimal ou hex.
me surgiu 2 duvidas:
Conceitualmente isso é exatamente complemento de dois.
A diferença é que o hardware já faz isso automaticamente.


-------NUMEROS FLUTUANTES-------


-------------------------aonde quero ir agora------------------
no entanto quando se trata de eu enviar um numero para a entrada de um y.bin com o programa em funcionamento tenho algumas opçoes:

1- referenciar dentro do y.bin via RSP para que ele busque o valor na ram. (isso é complicado porque ponteiro de F-RAM vai mudar de lugar toda hora, tamanho dos numeros podem exigir + - bytes)
2- no RMI ao juntar os Ubins eu posso atravez do metadados declarar o offset exato de onde se encontra a entrada para este numero 5 (supondo que seja aquele soma.bin ADD RAX, 5 -> aqui seria o offset), alterar o valor pelo valor declarado em play.ubin convertido para bytes, e caso ele estenda o tamanho, teria que reorganizar todo o offset subsequente, alem de haver riscos de quebrarar tudo.
3- criar milhoes de emit.Ubin cada um com um valor fixo interno ja emitindo o inteiro desejado, mais isso é impraticavel, desconsiderar.

lembre-se que Ubins vão funcionar dentro de uma mochila. a minha intensão era que IA criase outra mochila duplicada, rodaria ela alterando os valores ate achar resultados melhores. porem isso não vai ser tão util(mais é interessante lutar por esta ideia tambem). ja que o principal papel da IA é alterar o binário em sí.
o buraco é mais embaixo doque parece, se eu tornar Ubin com imediatos fixos porem alteraveis antes da compilação final no RMI, ainda sim temos problemas, eu precisaria utilizar variaveis no lugar de imediato, e para compilar em assembly assim:

BITS 64
ADD RAX, [teste]

daria erro. porque ele espera entender de onde vem esse [teste]. ele teria que vir de section .data, ou .bss

PRIEMRIA COISA:
	desenvolver uma forma de modificar os bits de entrada em rax. para isso vou utilizar um Ubin chamado IUBIN.bin(ex: rax.bin, rbx.bin)

1- primeira possibilidade:
	utilizar RMI relativo. eu declaro na programação em assembly antes de compilar o Ubin especifico para binario, uma "variavel"(constante) interna no documento com tamanho 2gb+- apartir dai este Ubin.bin fica tendo o código em sí que vai rodar na CPU, e a constante que vai ser jogada em RAX. no metadados deste Ubin eu coloco o offset que marca onde esta o final do código de maquina, e o inicio da "variavel". então RMI ao montar o Ubin utiliza deste offset, para alterar os bits relativos a "variavel". 
	problemas reais deste conceito:
	1- para alterar alguma variavel é nescessário reiniciar com RMI para retrabalhar offsets de montagem total.
	2- mesmo que a variavel seja maior que 64bits, se um Ubin utilizar sómente 1 entrada como RAX só aceitará 64bits.
	3- funcionamento simples, porem se torna complexo, devido a nescecidade de utilizar no código Ubin JMP(operação que salta partes do documento binario) que serve para impedir CPU de ler a variavel, ja que CPU só lê comandos. para cada tamanho de variavel JMP é diferente, sendo assim eu teria que ir mais a fundo com RMI e faze-lo compreender JMP para alterar durante a montagem não só a "variavel" em sí como tambem o salto que CPU deve fazer apos o código. isso se torna complexo e atraza o desenvolvimento de UBINS.
		
2- segunda possibilidade:
	utilizar RSP(ram) como armazenamento de "variaveis" para entrada dos Ubins.
	problemas:
	1- lentidão, é um defeito natural pois memoria dos dados esta distante do CPU.
	2- endereçamento, se eu aumento uma variavel de tamanho ex 32bits -> 64bits substitui 32bits de dados que eram utilizados para outro Ubin, obrigando a existir um gerenciador que antes de trocar os dados que eram 32bits para 64bits, realocar todos os outros dados 32bits para cima. ou utilizar metodos ainda mais lentos, como para cada execução de Ubin, RMI deixa preparado em RSP com ponteiro fixo a variavel, e no proximo Ubin, RMI troca a variavel de RSP pela proxima.
	positivos:
	1- torna Ubins totalmente manipulaveis em tempo real, permite trocar imediatos internos de cada ubin com facilidade, em pleno funcionamento. isso é exelente para IA aprender a lidar com dados, e assimilar com os comandos de maquina.
		
3- terceira ideia:
	Ubins não precisam ter variaveis com tamanhos alteraveis. cada Ubin tem um comportamento (N entradas e N saidas), tendo isso em mente se temos por ex um Ubin com 2 entradas RAX e RBX e 1 saida RAX, sabemos que o maximo de bits de entrada aceitavel são 128bits. e ao final sairá 64bits. então este Ubin pode muito bem ter entrada fixa maxima de 128bits. esta estrategia torna as 2 opções superiores optimizaveis:
	
	1- na possibilidade 1 podemos usar JMP fixo, isso faz com que RMI só precise alterar os bytes do Ubin, sem alterar o tamanho real dele, RMI é obrigado a reiniciar tudo, ainda que temos o mesmo tamanho e offsets esteja intacto, os bits são diferentes, portanto nescessário reconstrução, talvez haja uma possibilidade de alterar em realtime, mais torna o programa muito fragil, qualquer deslize quebra tudo.
	
	2- na possibilidade 2 podemos mapear a ram para cada emit.bin existente no programa, e teremos bytes maximos fixos, ainda continua lento.



SEGUNDA COISA:
	multbandregs é uma forma de se utilizar os Ubins. sendo assim só precisamos criar um EMITBAND4.bin(emitir 4 bandas 16bits), continuar usando os Ubins64bits normalmente, e ao final dos processos fazer UNIBAND4x16(une as 4 bandas em um 64bits. IMPORTANTE: estes unibands podem reorganizar os bits das 4 bandas para se tornar um dado de 64bits, como tambem terá um UNIBAND que pega sequencias de 4 ciclos em cada banda para montar 64bits da mesma banda, e etc..)
	entender que multbandregs é só um paradigma diferente, que busca aproveitar todos os bits do cpu por ciclo, tratando varios dados de uma vez.





====================== RMI 4 ideias =============================
----------strings---------
strings são formas 2d/3d que representam algo, logo estas não exigem proscessamento. oque acontece de verdade é que strings apenas são formas/formatos/pixels. sendo assim a unica coisa que CPU precisa fazer é movimenta-los de HD para RAM de RAM para video, e tambem escalonar ou encolher.

sendo assim podemos entender que não existe calculos para strings. ex:

vamos imaginar a letra A, para que ela apareça na tela, devemos enviar um conjunto de bits ja predeterminados, de modo que o monitor(tela) possa desenha-lo, podemos tambem entender que uma pintura, fóto, desenho ou qualquer outra coisa, tambem possui o mesmo comportamento, oque muda é, a quantidade de bits exigidos para o representar.

tendo isso em mente sabemos que para uma letra aparecer na tela, podemos criar o molde dela em bits. este molde pode ser tanto fixo, quanto tambem um vetor.
1- se fizermos um molde fixo, então sabemos o formato exato da letra e tambem seu tamanho a ocupar na ram.
2- se fizermos um molde vetorizado, então sabemos que o formato deve ser preservado, no entanto seu tamanho na tela poderá ser alterado, isso é poderoso porem para podermos fazer isso funcionar teremos que exigir proscessamento, e isso complica as coisas.

Mais e se eu diser que temos uma terceira opção meio termo entre as 2.
O meu projeto inicial era o P3X, então surgiu Ubin, e agora percebo que P3X irá resolver os problemas de Ubin, podemos utilizar o renderizador de P3X, e tratar strings como objetos3D. ou seja oque eu proponho é que não há mais 2D.

sendo assim trataremos uma letra/imagem/foto/desenho etc.. da mesma forma que tratamos modelos 3D em P3X.
tudo é atomos. então agora fica mais facil tratar strings. sendo assim characteres serão apenas +1 modelo 3D de P3X.


=========
IMPORTANTE!!: lembrar de tratar @EST.

lembrar que letras, numeros, imagens, qualquer coisa que será representada na tela nescecita ser representado por pixels, sendo assim deverá ser tratado com MULBANREGs.

por isso em RMI4 ou RMI5 iniciar o tratamento de @EST como variaveis de proscessamento e @MULBANREG como variaveis de representação visual.





para que @EST e @MULBANREGs sejam instanciados na ram e meus IUbins possam pegar de la os dados:

CBTR altera os imediatos dirétamente :
IUbin rax.bin:
BITS 64
mov rax, 0xFFFFFFFFFFFFFFFF ;sentinela
como cada IUbin será bem declarado em play.ubin CBTR vai instanciar cada um deles no seu devido lugar e vai saber onde esta o imediato de todos os IUbins, sendo assim poderei altera-los via CBTR dirétamente.
a unica coisa que preciso é jogar @EST e @MULBANREGs na ram, e CBTR deve conter um metadados que diz onde esta cada index de @EST e @MULBANREGs, assim eu posso alterar o dado em tempo real sem mudar nada, e tambem de qualquer forma meus IUbins finais quando for para consumidor final não pode ter CBTR como controlador, por questões de segurança










