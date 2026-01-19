--------------------ASSEMBLY------------------------

para inciar o processo de materialização deste projeto, precisei utilizar o recurso ASM, com ele consigo extrair os binários representativos para cada Ubin.

-------------------- LITLE ENDIAN -------------
jogando stack base para usar Ubins dentro de SO linux RMI
section .bss
stack_base resb 4096     ; reserva 4 KB para a pilha

não fica invertido fica na ordem correta. eu trabalho com a ram de cima pra baixo. porque eu não uso PUSH/POP eu jogo dados diréto no RSP e coleto sem mover o cursor. e para coletar os dados utilizo o mesmo tamanho de registrador usado, isso naturalmente mantem a ordem correta, ja a leitura, se vicemos dirétamente na ram é de baixo pra cima.

MOV [RSP], 0x1122334455667788

eu incializo minha RSP e seto marco 0 para base.
SUB RSP, 4096

apartir dai ele vai colocar:
88 em 0
77 em 1

quando jogo bytes na [RSP]. o ponteiro continua parado.
dai pra eu ler é simples, não preciso mover o ponteiro.

ex:

RSP = 0x1000
RAX = 0x1122334455667788

supondo que vamos guardar os bytes de RAX em RSP
mov [rsp], rax

O que a CPU faz de verdade:
A CPU grava 8 bytes começando em RSP, em endereços crescentes:

endereço   conteúdo
0x1000 →   88
0x1001 →   77
0x1002 →   66
0x1003 →   55
0x1004 →   44
0x1005 →   33
0x1006 →   22
0x1007 →   11


Isso é chamado little-endian, isso é funcionamento real do hardware.

se focemos ler o conteudo de [RSP] estaria assim:

0x1000 a 0x1007 [RSP] = 0x8877665544332211

ou seja, oque eu tinha em rax foi gravado "invertido" em rsp.

no entanto se eu ler novamente o dado de RSP com um registrador, ou seja coletar os 64bits de uma vez:

mov rbx, [RSP] = 0x1122334455667788

portanto o CPU reconstroi naturalmente a ordem correta.

com este funcionamento podemos entender que para preservar o conteudo corretamente devemos manter o mesmo método, ou seja se gravamos com registradores de 64bits, recuperamos com 64bits etc...

se tivermos que coletar separadamente alguma parte, isso complicará as coisas por ex:

mov al, [rsp]      ; lê 0x88
mov al, [rsp+1]    ; lê 0x77
mov al, [rsp+2]    ; lê 0x66

por isso não vou utilizar esta metodologia, exceto quando quiser o exato comportamento invertido (isso pode servir como base de compressão para MULBANREGs)

-------------- XMM's ------------------------------------------

provavelmente vou utiliza-los para representação visual, ou seja trabalhará junto com MULTI-BANDA-REGs, servindo como compactador e descompactador de dados.


---------------COMO FUNCIONA NO SO?--------------------------------------
chamada no terminal SO linux:
A única forma oficial de falar com o kernel é via syscall.
protocolo fixo
Registradores usados
Função	Registrador
número da syscall	RAX
argumento 1	RDI
argumento 2	RSI
argumento 3	RDX
argumento 4	R10
argumento 5	R8
argumento 6	R9

Depois disso executamos syscall

oque é syscall:

ssize_t write(int fd, const void *buf, size_t count);

Tradução para assembly:
Coisa						Valor
número da syscall write		1
fd (stdout)					1
buffer						endereço da string
tamanho						número de bytes

em Assembly (NASM) ex:
section .data
    msg db "Ola mundo", 10
    len equ $ - msg

section .text
    global _start

_start:
    mov rax, 1          ; syscall write
    mov rdi, 1          ; fd = stdout
    mov rsi, msg        ; endereço da mensagem
    mov rdx, len        ; tamanho
    syscall

    mov rax, 60         ; syscall exit
    xor rdi, rdi        ; código 0
    syscall

RAX = 1 → kernel entende: write
RDI = 1 → stdout
RSI = msg → ponteiro da memória do seu processo
RDX = len → quantos bytes
syscall → CPU troca para modo kernel
Kernel:
valida memória
copia dados
manda pro driver do terminal
volta para user space
alguns registradores são destruídos (RCX, R11)



