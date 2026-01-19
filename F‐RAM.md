------------------------- F-RAM ------------------------------------

RAM principal sera reparticionada em varias partes, para montar uma nova mochila um programa principal lê metadados deste e o chama, dai RMI faz o resto.


no mundo atual, o problema numca foi memoria. problema é que abstração grande d+ ai os codigos ficam grandes d+, ubins é pequeno simples rapido e otimizavel por IA.

POSSIBILIDADE REAL DE: INSTANCIAR APENAS 1 UBIN DE CADA NA RAM, E CRIAR UM PONTEIRO QUE SALTA PARA EXECUTAR OS UBINS NA ORDEM DESEJADA, ISTO TORNA O CÓDIGO AINDA MENOR, MESMO SE FOR MUITO GRANDE.


mais portabilidade conforto bibliotecas é só por hora, depois vai ficar excelente, só todo mundo aderir que ja era.
andei pensando tambem questao da mochila.

eu posso fazer algo ainda mais interessante.:
eu faço assim:
const.bin + var_base.bin + Ubins.bin + livre.bin:

então agora as variaveis de start, são apenas para inicialização do programa para torna-lo funcional. e quando eu quiser alterar alguma coisa vou iniciar alterando em espaço livre.bin(que não existe.bin é só a representação da parte da memoria livre para o programa mexer), isso torna o programa ainda mais confiavel. se ele quebrar na ram livre ele busca o estado inicial na var_base e joga dinovo na livre. isso é excelente.



e eu ainda posso copiar a mochila alterada para outro espaço na ram. se eu quiser alterar algo na var_base.bin então eu só copio a mochila para outra parte da ram com os novos parametros e com ponteiros rearanjados. dai se quebrar quebra fóra da mochila principal. isso torna o programa auto atualizavel muito simples, e IA lida muito bem com isso.
o tamanho da livre é dinamico. pois se eu quiser rodar muitas mochilas tenho que poder roda-las. então oque acontece é que se um pc tem pouquisima ram ele vai poder usar apenas 5 a 10 mochilas. depende do tamanho do programa, se for um game que consome 2gb e o meu SO consome 64mb sobra pra mais poucas mochilas. é só criar um header para cada mochila(programa) contendo espaço livre minimo requerido. dai se o pc tem pouca ram para abrir o game o SO avisa que tem muitos programas abertos, encerra-os desejados ou automático, salva o estado deles se precisar no HD, e abre o game normalmente. e isso vai ser dificil acontecer. pois estamos na era onde ate pcs antigos tem ram aceitavel. meu pc msm tem 4gb, mais esta totalmente ultrapassado, o minimo hj é 8gb e da pra usar tranquilo.



@CPU_1:
[1]-> (0)s1[1]-> (1)s2[1]-> (1)print[1] -> exit
ou 

@COMP_1:
[1]-{
}-



voce tambem percebeu a magica? se temos 64bits e esse tanto de endereço virtual, tudo pode ser reinterpretado. isso ja é maior que a ram. temos ram ifinita dentro do proscessador. o unico problema é a interpretação. tratamos dados com 8bytes. isso é que sempre engasga tudo. mais posso repensar em algo menor, usar um rax como se fose um AVX de512. posso resignificar muita coisa. claro existem muitos obstaculos, mais ha possibilidade real de comprimir a representação reduzindo isso, eu consigo uma ram interna no CPU sem precisar mexer no hardware.


Um registrador de 64 bits pode representar:
um número
um endereço
um estado
um token
um identificador
um índice lógico
um “ponteiro simbólico”
Tudo depende de quem interpreta.



A RAM real não tem direção Física, ele é apenas endereços, então eu posso modelar a forma de usala como quiser.
Qualquer endereço da ram pode ser acessado dirétamente, o problema é saber o endereço, por isso geralmente nos programas iniciamos de um endereço especifico e movemos o ponteiro com referencia a este endereço.


Inicializar bases no começo do código é obrigatório no meu caso.
sub rsp, 4096

PUSH e POP não funcionam para Ubins.
Exemplo simples:

; RSP = stack pointer custom
mov r15, 0x10000000   ; base

; push
mov [RSP], rax
add r15, 8

; pop
sub r15, 8
mov rax, [RSP]


A leitura da RAM real acontece de cima para baixo ate esbarrar no ponteiro, ou seja se eu tenho rax64bits, se eu quiser buscar algum dado da RAM o ponteiro fica parado e RAX pega os 64bits que estão acima do ponteiro, no entanto a leitura acontece de cima para baixo

