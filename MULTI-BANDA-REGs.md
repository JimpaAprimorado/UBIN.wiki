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