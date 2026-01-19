----------------------------RMI ( Runner Minimo Inicial )-----------------------

RMI prepara as dependencias e monta o estado inicial do programa na mochila disponibilizada.

ele é responsavel por:
ler play.ubin e montar tudo. depois de tudo feito RMI fica parado, quem roda mesmo são os binários ja encadeados.

então enfrentei o primeiro problema: 
antes mesmo de fazer o RMI funcionar identifiquei que precisava padronizar entradas e saidas dos MU/Ubins. então fiz uma ABI minima.

antes de continuar preciso explicar que eu ia mesmo fazer a programação dos Ubins byte a byte, no entanto vi que isso iria me atrazar muito o proscesso, então subi para ASSEMBLY, pois ainda tenho controlhe sobre a maquina, e ganho velocidade de produção. ainda estou sozinho fazendo este projeto entenda.

então precisei estudar um pouco de NASM. defini algumas coisas:

RAX = entrada1 e saida1 de Ubins
RBX = entrada2 e saida2 de Ubins
RCX = entrada3 e saida3 de Ubins

R14 = retorno forçado
R15 = usado para salto, pode ser usado dentro de Ubins no entanto não serve de entrada nem de saida.

@EST inicialmente só servirá para alterar os imediatos dos Ubins, mais futuramente será convertido para bytes como EST.bin provavelmente por PlayUbins visual.

ai estava eu fazendo os Ubins e percebi:
e agora como posso alterar os imediatos em tempo real? digo, se tenho um valor de entrada escrito dentro do Ubin, como posso altera-lo, sem precisar refazer o Ubin?

então apos pensar em varias possibilidades decidi fazer assim: 
precisei desenvolver outro tipo de Ubin, o chamo de IUbins

veja o ex do IUbin rax.bin:
mov rax, 0xFFFFFFFFFFFFFFFF ;sentinela

então quando eu quero por ex fazer uma soma de 2 numeros eu posso usar rax e rbx como entradas o codigo ficaria +- assim:

@CPU_1:

[1]->(0) start [0]->(50) rax [1]->(30) rbx [2]->([1],[2]) soma [1]->(1) print [1]->(0) exit.

isso tambem resolve o referencial para @COMP e @EST.

perceba que em soma:
([1],[2]) soma [1] se eu fizer invertido ([2],[1]) soma [1] eu teria que criar outro IUbin chamado a-b.bin que inverte os valores de rax e rbx, tambem teria que adiciona-lo no código:

@CPU_1:

[1]->(0) start [0]->(50) rax [1]->(30) rbx [2]-> a-b [1,2]->([1],[2]) soma [1]->(1) print [1]->(0) exit.


isso que falei anteriormente é um adiantamento, mais vou mostrar oque realmente fiz como prova de vida de Ubins:


-------------------- RMI outra vez e novos FUNCIONAMENTOS----------------------


RMI esta grande d+, então vou reduzir sua função, RMI será apenas montador de mochilas. 


@EST será adicionado na F-RAM durante montagem, isso permite que IUbins como rax.bin possa pegar o valor imediato dentro de @EST, ou seja onde estava a sentinela de imediato de rax.bin agora apontará para RSP + offset do estatico especifico. sabendo que rax = 64bits e estaticos só trabalham com 64bits não temos problemas

para tornar alteravel, manipulavel em tempo real por PlayUbins, farei o seguinte:
@EST agora conterá 128bits por dado, oque acontece é que CBTR monta duplicatas dos dados, ou seja se tenho um valor ex: 5, CBTR duplica para ocupar mais um slot. isso possibilita que o ponteiro de IUbins sempre apontem para o primeiro valor, assim poderemos altera-lo em tempo real, porem se algo der errado CBTR copia o valor ao lado(valor este original de montagem inicial) e permite que programa continue funcionando.

assim teremos como manipular dados em tempo real.

ainda posso manter a estrutura original e se quebrar CBTR só reajusta os dados originais de inicialização nos Ubins, assim não vai precisar mais reinicializar o sistema pois estaticos serão instruções inalteradas autopreservadas. 

se eu precisar mudar entradas de tamanhos diferentes podemos deduzir que precisarei adulterar o Ubin em questão, @EST e IUbins especificos, sendo assim PlayUbins terá que:

alterar Ubin desejado ex: ubinN64 para ubinN32, e alocar nova referencia na memoria F-RAM mutavel, e tambem avisar CBTR que agora IUbins de controle que apontavam para UbinN64 agora precisa apontar para UbinN32. 
para preservar @EST, podemos construir @MOD modificados em outra parte da F-RAM para aquele Ubin especifico

realoca offsets dos IUbins que fazem parte de @CPUs, porem @EST estará intacto. tudo vem de CBTR.

para que isso tudo funcione ainda preciso de metadados de configurações, posso usar o topo da F-RAM, pois CBTR naturalmente durante proscesso de desenvolvimento pode crescer, diacordo as mudanças feitas.