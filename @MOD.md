---------------- @MOD ----------------------

É exatamente igual @EST em comportamento, porem é adicionado na MOCHILA com o programa em execução via CBTR. 



------------- FUNCIONAMENTO -----------------

durante desenvolvimento de um programa atravez de VPU(Visual Play Ubins permanente, programa que usará motor P3X render FraPriTe etc..) desenvolvedor poderá fabricar alterações desejaveis de valores estáticos, e aplicar os novos parametros em tempo real.

IA tambem poderá ser instalada na mochila com intuito de testar novos parametros estaticos, para isto ela gera @MOD, CBTR o instala e joga RIP CPU para le-lo.

@MOD irá adulterar os valores de imediatos desejados em tempo real e apos termino CPU retorna de onde parou ou para o inicio do programa(escolha do desenvolvedor)


---------------------- IMPORTANTE! ----------------------

vale lembrar que @MOD não tem tamanho fixo, seu tamanho varia diacordo a quantidade de entradas a serem alteradas.

este sistema de alterar valores em tempo real é excelente, no entanto pode gerar erros drasticos capazes de travar o programa, por isto @MOD sempre dependerá da existencia de CBTR, no qual estará instalado na mochila, e aplicará reset do programa, sem nescecidade de reinicialização, isso agiliza testes onde podemos quebrar muitas e muitas vezes o programa. é Escencial par IA ter esta liberdade.

este comportamento não funcionará em VPuG(visualplayubins feito na godot)

------------------ CORELACIONADOS ------------------------

CBTR-> mini programa utilizado em parceria com VPU na qual gerencia a mochila em desenvolvimento.

VPU	-> MOCHILA/Programa com arquitetura P3X, constroi @MOD e o envia para MOCHILA(programa) a ser instalado via CBTR.

@EST-> Base original de inicialização do programa, substituida por @MOD sob demanda, pode ser chamada para resetar MOCHILA


------------------ EXEMPLOS com PSEUDO CÓDIGO -------------
 	
lea r15, [rip+0]		;primeiro pega o offset relativo a proxima instrução, sabendo disso playUbins irá ajustar os offsets consecutivos
sub r15, 7902 			;supondo que @MOD esta montado encima de tudo, deverá referenciar subtraindo para offset desejado
mov rax, 50				;@MOD=50
mov qword [r15], rax 	;e inicia as alterações de imediatos
mov rax, 70				;@MOD=70
mov qword [r15+8], 70	;daqui pra frente eu altero todos imediatos desejados.
jmp r14					;volta para onde estava

ao termino da instalação de @MOD CBTR irá manda RIP diréto para lea r15.... e no final do @MOD rip salta de volta para onde estava ou inicio do programa(decisão do desenvolvedor).










	