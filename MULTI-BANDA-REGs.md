--------MULTI-BANDA-REGS---------------:
pode ser chamado mais facilmente por MULBANREGs

CPU proscessa 8 bytes mesmo que o conteudo real seja apenas 1 bytes pois no caso utilizamos Ubins com imediatos fixos de 64bits, por isso apresento o MULTI-BANDA-REGs

A ideia é que nos proscessadores, utilizamos registradores, em súma, a memoria RAM pode ser menos utilizada, ja que o sistema Ubins funciona na LINHA, sendo assim percebi que muitas das vezes, utilizamos para 1 ciclo do proscessador apenas alguns poucos bits, então temos uma grande perca de energia. pensando nisso imaginei que poderia ser possivel tratar vários dados dentro do mesmo registrador, (percebi que isso ja existia em pequena escala por ex no sistema ASCII).

um registrador RAX possui 64bits, se eu preciso tratar um dado pequeno como um número por ex, ele não vai consumir todos os 64bits, sendo assim:
podemos mudar nossa perspectiva de forma que um registrador possa levar por ex 4 informações e tratalas ao mesmo tempo, então um registrador teria 16x4 bits, apesar de termos menos informações em cada parte (64 para 16), ganhamos mais tratamentos de dados por ciclo, no entanto ainda há detalhes a serem resolvidos:
	se temos em 1 registrador 4 informações, trata-las pode ser um problema, pois não ´ha como mudar apenas 1 dado interno facilmente, no minimo teremos que usar controlhe por mascaras, então pensei em minimizar isto construindo um OFFSET de CICLO, ou seja quando tivermos 4 ciclos, o primeiro dado da parte baixa de RAX ja sofreu 4 proscessos, e o segundo dado da parte alta 1 proscesso, essa defasagem possibilita uma metodologia de montagem mais flexivel.
	ainda assim temos alguns outros problemas, MULTI-BANDA-REGS, pode funcionar muito bem, porem para finalizar a informação, deve ser descompactada, pois todos os periféricos hoje dependem exclusivamente da convenção atual, que é utilizar byte a byte = 8 - 8, sendo assim se quisermos enviar para monitor pixels proscessados por MULT-BAND-R teremos que readequar os dados e isso tem que ser menos custoso.

importante dizer que IA lida muito bem com isso ja que é questão de matemática.
	

a ideia seria:
rax então agora será visto como 1 barriu, que enche 4 copos, a cada instrução eu trato os 4 copos diferentes, cada copo tem um valor especifico. mais a magica só funciona se eu conseguir manter os proximos comandos tratando todos os 4 ao mesmo tempo. então eu vou tratando tratando ate que eu precise de um dos copos como resultado, então eu o removo de la e coloco em outro barriu, e vida que segue, continua tratando todos os dados.

agora vem a segunda parte:
a primeira parte se eu conseguir resolve-la então virá a parte principal que é juntar os pedaços para converter para alguma interface como por ex video, pois o video só aceita um sistema padrão, sendo assim eu sou obrigado a montar os pequenos copos para um buffer e assim conseguir enviar para video os pixels processados, por ex. 

o maior desafio será converter os resultados finais para o formato legivel em video(tela/monitor), conseguindo isso, o resto é facil, ou seja, isso é questão de compactação de dados e descompactação.

MULTI-BANDA-REGs sendo bem aceito e muito utilizado pode influenciar a construção de novos aparelhos de video dos quais compreendem os dados sem a nescecidade de compactação/descompactação, tornando-o ainda mais agil.


para casos onde um dado de 16bits estrapole, poderemos desenvolver duas tecnicas:
1- adicionar em um outro registrador paralelo uma progreção do estrapolamento
2- adicionar uma chave de compactação e compactar os dados novamente antes de estrapolar.

alem disto vale lembrar que ao estrapolar o byte acima será alterado tambem, e isso faz parte do comportamento previsivel, se bem implementado poderemos tirar proveito disto.


ADENDO PROVISORIO:

apos exaustivamente procurar, encontrei uma formula eletronica para trabalhar dirétamente nos comandos minimos de CPUs de forma instantanea, não mais exigindo utilizar ciclos especificos como o comando ADD do x86/64

aqui esta a solução:
	R1	R2		R12 -> um unico registrador, dividio se torna R1 e R2
	01	01	=	2     = 0101 -> apesar de resultados diferentes são unicos, portanto para numérico basta considerarmos iguais
	00	10	=	2     = 0010 -> 

aqui eu faço um particionamento interno no registrador de 4bits, do qual serão 2bits primarios para R1 e 2bits secundarios para R2.
acontece que simplesmente ao adicionar os valores desejados usando a codificação padrão utilizada ou seja: 3(numerico) = 11(bit) / 2(numerico) = 10(bit) / 1(numerico) = 01(bit)
então apenas adicionando os valores no registrador principal RR, teremos instantaneamente o resultado esperado. isso é muito mais poderoso doque parece, é simplesmente incrivel.

o meu Desenvolvimento com Ubins da um novo salto neste momento porque MULTBANDREGs, poderá ser enfim utilizado de verdade.
a ideia é que podemos utilizar registradores ainda maiores, com particionamentos menores, dos quais possibilitam calculos matemáticos de soma simultaneamente instantaneamente, simplesmente adicionando-os no registrador.

é fato que há consequencias, em caso de extrapolação ocorrerá uma propagação com interferencia para outros registradores particionados superiores, então isso deve ser considerado como um bonus, porque podemos implementar recursos especificos que contam com este efeito natural.

para somas de numeros dos quais os resultados são imprevisivelmente conhecidos no que se trata ao tamanho que pode exigir mais bits doque contemos para representalo entre 2 registradores menores, então estabeleço regras simples e claras:

1- fazer apenas 1 soma por ciclo em cada registrador fisico, em caso de numeros que resultam em dimensões desconhecidas, apesar disso ainda pode ser utilizado o restante como extrapolação para outros usos simultaneos.
2- extrapolações que interferem nos registradores particionados se forem desejados posso trabalhar com defasagem ciclica para permitir maior maleabilidade sobre calculos.

o mais importante agora é buscar encontrar o oposto da soma, e obviamente é claro e obvio que podemos presumir que a subtração tambem esta no mesmo espaço fisico e de mesmo modo instantaneo como a soma, bastando agora simplesmente encontrar o ponto de vista correto.
apesar de muito poderoso esta descoberta incrivel, há desafios para implementações em SOs atuais, pois provavelmente consumiriamos mais ciclos para decidir como será inserido os valores internamente dos registradores particionados. isso se dá devido ao sistema convencional utilizado atualmente na qual impede o maximo de uso e performance desta nova arquitetura de trabalho, isso então exige obrigatoriamente uma arquitetura visual/interpretativa que lida corretamente com oque venho desenvolvendo, provavelmente será mais facil fazer Ubins como SistemaOperativo doque remendar oque ja esta prestes a desmoronar. 


então o principal funcionamento em questão é que naturalmente tendemos a pensar que  2+1 = 3 é igual á 1+2 = 3, porem a verdade é que temos 2 resultados com o mesmo valor semantico, no entanto não nescessáriamente são identicos, oque quero dizer é que em bits podemos entender que cada resultado é unico, a diferença principal é que para que isso fucnione corretamente devemos entender a consideração final na qual alguns resultados em bits apontarão para o mesmo valor numérico.
um outro detalhe é que não nescessáriamente ele aponta de mesmo modo para outros objetivos como letras, pixels etc... oque torna ainda mais versatil. então tudo é questão de perspectiva, e convensão.

uma explicação mais aprofundada sobre o caso da soma sitado acima:

se considerarmos inicialmente entradas de 2 bits para cada input, teremos 4bits. é importante dizer que estes bits de entrada devem ser considerados de forma convencional tratada numericamente:

00 = 0 01 = 1 10 = 2 11 = 3

temos ao fin 16 possibilidades eliminando as que se repetem como 1+1 = 2 porem se espelharmos nada altera. estas 16 possibilidades matemáticas, tambem coincidem perfeitamente com as 16 possibilidades reais de bits, e cada uma sendo unica. oque torna rastreavel.

01 01 = 0101 = 2
10 00 = 1000 = 2
00 10 = 0010 = 2

01 00 = 0100 = 1


subtração:              a subtração se feita pela desconstrução de soma, ja que soma é rastreavel:
       R1    R2 -> colhemos sempre o resultado em R2 para:
   2 -  1  =  1 
0101 = 01    01 = 1

       R1    R2
   2 -  2  =  0
1000 = 10    00 = 0


agora para divisao: -> colhemos o resultado em R1, porem só há 1 tipo de 2 que aceita ser dividido é o 2 referenciado por 0010, ou seja é o codigo que indica o 2 divisivel.
       R2    R1
   2 /  2  =  0
0010 = 10    00 = 0
   
   2 /  1  =  2
0101 = 01    01 = erro

   2 /  0  =  0
1000 = 00    10 = erro


multplicaçãoo: -> a multiplicação provavelmente funcionará acredito eu como soma, ou seja entra-se 2 registradores menores para sair um maior, pois a tendencia da multiplicação é elevar o valor numérico, então acredito que seria pelomenos nescessário 6 a 8 bits para saida em multiplicação
       R1    R2
   2 *  1  =  2
0101 = 01    01 = 1 erro

   2 *  2  =  4 
1000 = 10    00 = 0 erro

   2 *  0  =  0
0010 = 00    10 = 2 erro


















