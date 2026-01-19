----------------- OTIMIZAÇÔES / PERFORMACE --------------------
falando de otimizações e performance:

add rax, rbx -> este comando é bem rapido, se tivermos os 2 registradores com valores, porem antes temos que colocar os valores la
add rax, 0x0000000000000028 -> veja este exemplo agora ele tambem é bem rapido, mais para que funcione exige valor em rax.

1:
mov rax, 0x0000000000000028
mov rbx, 0x0000000000000028
add rax, rbx

2:
mov rax, 0x0000000000000028
add rax, 0x0000000000000028


oque quero dizer com isso?
perceba que estes 2 exemplos são representações de Ubins + IUbins, no entanto temos um tipo mais rapido que outro, oque acontece é que se usarmos a segunda opção nos custará mais espaço em disco, isso é porque quando utilizamos Ubins em um programa ele precisa ser flexivel para ser reutilizado varias vezes, sendo assim ele precisa ser -> add rax, rbx <- isso é um Ubin realmente funcional, flexivel.
se utilizarmos 2 como Ubin, ele não poderá ser reutilizado pois seu valor de acrescento pode ser dinamico, então teriamos que duplicar varias vezes o mesmo Ubin na linha com os imediatos ja resolvidos, e isso ocuparia muito espaço, porem é mais rapido, chega a custar apenas 1 ciclo.

então quero dizer que se quisermos códigos superhiper rapidos, seremos obrigados a tornar Ubins duplicados e com imediatos resolvidos internamente, logo podemos dizer que o programa será tambem muito maior em termos de espaço. se isso não for um problema poderemos sim ao final da produção de um programa exporta-lo com estas caracteristicas, das quais será extremamente mais performatio.

este é o limite que vamos chegar manualmente em termos de performance, MUbins serão resolvidos por IA, pois MUbins serão complexos d+, porem da pra se entender oque acontece quando se programa com linguagens de alto nivel, onde o nivel de abstração é muito grande, e temos muitas e muitas perdas.


programas exportados com Ubins de performance ainda podem ser alterados por CBTR, lembre-se, se eu instalo CBTR na mochila que desejo modificar, ela se torna alteravel, pois IA pode ser introduzida na mochila, CBTR é o periferico da IA


---------------------------------------------------------------

em um programa acontece que em um registrador poderemos encontrar o mesmo valor, em varias partes do código, sendo assim trabalharmos com saltos pode ser vantajoso visto que poderemos saltar partes do código que exigem um valor identico no registrador, e trata-los todos, e depois retornarmos a posição anterior, isso permite menos mudanças no registrador. no entanto fica complexo, eu precisaria armazenar os resultados de cada processamento na ram, pois em cada parte do código outros registradores podem ter seus dados destruidos, isso pode tornar o programa ainda mais lento.

buscando performance eu percebi que a arquitetura de software, pode influenciar drasticamente no resultado final, em termos de velocidade.

com os experimentos que fiz ate agora posso dizer que:

para preservar a flexibilidade de Ubins, porem buscar maxima performance decidi modelar a arquitetura de funcionamento dos Ubins da seguinte forma:

na F-RAM será assim:

1ª[[linha][loops]] + 2ª[[linha][loops]]

a primeira parte sera o código responsavel apenas pela inicialização do programa dentro da mochila. ela possui 2 códigos (MUbins), o MUbin que estará na linha é o conjunto de códigos feito linearmente com repetições de IU/MU/Ubins com imediatos resolvidos, isso da total performance. ja o MUbin que estará em loops é a parte que exige saltos, é mais lenta, porem muito nescessária. oque acontece é que dentro do código que esta na linha, pode ocasionalmente nescecitar de um loop muito grande(pequenos loops ainda podem ser encadeados em linha para manter performance), sendo assim é nescessário utilizar os loops, então o código da linha chama o loop, trata oque precisa e retorna de onde parou.

a segunda parte é a parete realmente que funcionará em tempo integral, oque acontece é que na linha terá um pouco mais de saltos para loop, e algumas vezes em loop pode retornar ponteiro de RIP para linha, porem em outra parte, diferente da que o chamou.

sendo assim a primeira parte apos ser finalizada poderá ser removida para ocupar menos espaço em ram, ja que códigos em linha ocupam muito espaço.

optei por esta opção pois percebi que se trataros com apenas saltos teremos desperdicio de processamento, e um programa tambem sem salto, não funciona.


-------------- LOOPS -------------------------
oque há em comun em loops é que precisamos usar saltos RIP obrigatoriamente para situações de loop ifinitos.

no entanto podemos tornar os saltos mais distantes, em casos extremos de busca por performace oque podemos fazer é:

imagine um código loop especifico, utilizarei sintaxe godot para facilitar:


var teste1 = 0
var teste2 = 0

for i in array.size(): 
	if array[i] > 50:
		teste1 = array[i]
	else:
		teste2 = array[i]
		
		
considere array contendo 1 milhao de dados numéricos, então oque acontece de verdade por debaixo dos panos se focemos fazer a programação byte a byte na CPU, oque acontece é que ao final do laço for iriamos dar um salto via JMP ou CALL para o inicio do laço for novamente, e iriamos ter 998 saltos no minimo para esta situação, então pensando nisso venho desenvolvendo metodologias de como proceder nestes casos.

imagine então que este código é visto como um MUbin:

[LoopFOR][F-RAM]

F-RAM conterá a variavel teste1 e teste2, na qual iremos a cada passo de loopFOR altera-las. oque estou propondo agora é isto:


[LoopFOR][LoopFOR][LoopFOR][LoopFOR][LoopFOR][LoopFOR][LoopFOR][LoopFOR][LoopFOR][LoopFOR][F-RAM]

oque acontece aqui é que ja não usaremos tantos saltos mais, reduzimos em 10vezes os saltos, temos a duplicação de código em 10 vezes, a cada 10 vezes teremos apenas 1 salto para retornar ao inicio, vamos chamar isto de PERFORMACE, não é otimização, ganhamos velocidade porque evitamos dar saltos que consomem ciclos. alem disto podemos ter comportamentos especificos em partes especificas do loop, na qual agora se precisarmos fazer testes apenas de numeros pares por ex, não recisaremos nem fazer o teste, ja que poderemos prever em qual LoopFOR cairá os numeros pares, então isso sim é otimização exemplificarei novamente para ficar bem claro:


var teste1 = 0
var teste2 = 0

for i in array.size():
	
	if array[i] % 2 == 0: 	teste1 = array[i]
	else: 					teste2 = array[i]


nesta situação agora imagine que sabemos que o valor contido no array é crescente linear iniciando em 0:



var teste1 = 0
var teste2 = 0

for i in array.size():
	
	teste1 = array[i]
	-----------------
	teste2 = array[i]
	-----------------				
	teste1 = array[i]
	-----------------
	teste2 = array[i]
	-----------------	
	teste1 = array[i]
	-----------------	
	teste2 = array[i]
	volte ate inicio
	-----------------

entenda que a cada ---------- estou representando uma duplicata do código LoopFOR, isso sim é Otmização+Performace.

devemos estar atentos a isto. mais não se preocupem, vou tentar aliviar a carga de nós desenvolvedores deixando uma parte para VPuG descidir, e oque não der conta de melhorar deixaremos por conta de IA.













