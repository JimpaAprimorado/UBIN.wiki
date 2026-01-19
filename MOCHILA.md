----------MOCHILA------------

======
as mochilas são programas, programas são estado vivo em memória, estado vivo em memoria é organismo computacional
======


A mochila é um pedaço da memória ram que separamos para o prgrama. se quisermos abrir outro programa podemos montar outras mochilas, todas elas dentro do espaço maximo físico existente da RAM.

para montarmos as mochilas precisaremos da MP(MOCHILA-PRINCIPAL) que inicializa o modo 64bits do cpu e instala a primeira mochila na ram, este passo sera apenas conceituado aqui, pois inicialmente usaremos os SO's ja existentes, no entanto é importante e crucial eu ja deixar o funcionamento completo, não vou entrar em detalhes muito muito tecnicos aqui sobre MP, porem:

Ordem de montagem na RAM por MP:

	1.1- determina base da RAM(marco 0 da ram util)
	1.2- inicia 64bits na CPU.
	1.3- transfere do HD para o TOPO da RAM todo o MP
	1.4- lê regras internas.
	1.5- lê configurações.
	1.6- lê Mochilas a serem instaladas na ram ao inicializar.
	1.7- inicia proscesso de instalação da primeira Mochila
	
Agora iremos montar a primeira mochila, imagine que esta é um SO feito por MU/Ubins, ainda explicando sem muitos detalhes:

	2.1- MP lê metadados da mochila.
	2.2- separa espaço na ram minimo requerido pela mochila(esse espaço agora se chama F-RAM.
	2.3- prepara a RAM(inteira) para trabalhar da base para topo e abre a mochila.
	2.4- instala o RMI e metadados da mochila na F-RAM(apartir daqui RMI trabalha). 
	2.5- MP se auto remove da RAM.

Apartir daqui podemos considerar que RMI funciona em qualquer lugar, ainda que seja nescessário refaze-lo para cada arquitetura de CPU, RMI terá o mesmo efeito:

	3.1- RMI lê metadados da mochila, inicia instalação no espaço da F-RAM da base para o topo.
	3.2- chama arquivo play.ubins do HD e joga no topo da F-RAM.
	3.3- lê Play.ubins. durante leitura:
	3.2- instala EST(estaticos) = @EST na base da F-RAM(encima do RMI)
	3.3- instala COMP(compartilhados) @COMP_1, @COMP_2 etc... (encima de @EST)
	3.4- monta CPUs (@CPU_1, @CPU_2 etc...) encima do ultimo @COMP_?
	    3.41 aloca @SIN para topo da F-RAM (isso aina não destuiu os dados de play.ubins, mais irá)
	3.5- inicializa ponteiro encima do ultimo @CPU_?
	3.6- programa ja esta em funcionamento.
	
os metadados falados aqui são diferentes, estou falando de metadados de MOCHILA, não metadados de Ubins,
Agora que ja temos uma ideia do funcionamento, podemos dizer que:

-RMI serve para preparar/instalar o programa na F-RAM.
-@EST são referencias do programa, e são imutaveis.
-@COMP_? todos os compartilhados são imutaveis.(trate compartilhados como variaveis de uma linguagem de programação comun)
-@CPU_? todas cpus são imutaveis.

agora voces tem algumas duvidas:

1- porque as "variaveis"=@COMP_? são imutaveis?
	partindo do principio que MU/Ubins são automelhorados com uso de IA, precisei desenvolver uma nova forma de tratar variaveis.
	pense da seguinte forma:
	    as variaveis do programa no nosso caso só servem para inicializar o sistema, quando os @CPUs funcionam, eles usam apenas o resto da F-RAM que sobra pra cima, então cada @CPU_? inicia completas, porem quando vão alterar algum dado utilizam uma especie de cópia para parte livre de F-RAM.
    	RMI sempre sabe o seu limite maximo de F-RAM, então ele sabe ate onde pode ir, e onde esta a base util.

2- aonde quer chegar com isto?
	quando iniciar o proscesso de introdução IA em algum programa feito por MU/Ubins(PlayUbins). tudo ficara claro. mais ja adianto, IA será acoplada durante a instalação de RMI, e ela poderá alterar "variaveis"=estaticos, em tempo real, ela poderá auto ajustar o programa, e se quebrar simplesmente volta ao estado anterior, sem precisar reiniciar o computador. isso permite que IA erre sem muitos danos.
	outro detalhe é que apartir do primeiro programa(uma especie de SO minimo) podemos tambem montar outras mochilas cópias alteradas da original, permitindo testes exemplares, em casos de erros, simplesmente fexamos a mochila ruim, e voltamos a original, em casos de melhorias, podemos salvar como uma nova mochila, ou substituir a antiga. 
	
Assim temos um programa que pode se auto melhorar, e tambem IA que pode compreender melhor o comportamento do programa, devemos lembrar que sendo assim em cada usuário um resultado diferente virá, por isso será de suma importancia contar com eles para permitir que IA disponibilize relatórios ao BDD aonde uma IA mãe ajusta detalhes e encorpora melhorias.(deixo bem claro que em qualquer programa a ser feito por MU/Ubins, a liberdade é total do usuário, ou seja ele pode ter a privacidade total se assim quiser).


Agora vou deixar mais detalhado aqui outras metodologias que venho desenvolvendo, antes de entrarmos na proxima parte pratica.


------------------ ARQUITETURA DE MONTAGEM da MOCHILA -------------------------

MUbin1 = MUbin Inicial, deletavel(só serve na inicialização do programa):
	MUbinLinha -> códigos que funcionam encadeados em linha, CPU os lê em linha, alguns saltos acontecem porem minimos
	MubinReaproveitavel -> códigos que são Unicos no programa utilizados varias vezes
	
MUbin2 = MUbin Integral, parte eficaz do programa(fica o tempo todo na F-RAM):
	MUbinLinha -> 
	MUbinReaproveitavel -> 

então no inicio deve haver apenas 1 MUbin = MUbinF = MUbin Final

ordem visual inicial:
	
	MUbinF -{
		[1]-> MUbin1-{
			[1]-> MUbinLinha-{
				aqui posso programar oque quiser em linha
			}-
			[2]-> MUbinReaproveitavel-{
				aqui instancio apenas 1 IU/MU/Ubin de cada, e o chamo quantas vezes quiser via MUbinLinha
			}-
			[3]-> EstaticosInicialização-{
				aqui serve para estaticos de inicialização, sera removido apos concluido
			}-
			[4]-> MUL-BAN-REGsInicialização-{
				aqui fica os tratamentos de dados dinamicos visuais
			}-
		}-
		[2]-> MUbin2-{
			[1]-> MUbinLinha -{
				aqui posso programar oque quiser em linha
			}-
			[2]-> MUbinReaproveitavel-{
				aqui instancio apenas 1 IU/MU/Ubin de cada, e o chamo quantas vezes quiser via MUbinLinha
			}-
		}-
		[3]-> Estaticos-{
				aqui fica os dados estaticos 64bits, são montados em linha
			}-
		[4]-> MUL-BAN-REGs-{
			aqui fica os tratamentos de dados dinamicos visuais
		}-
	}-


