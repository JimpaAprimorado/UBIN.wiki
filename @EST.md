------------------- @EST -----------------

Biblioteca que representa Numeros/DadosInternos fixos utilizando 8bytes para cada informação

Para possibilitar alterações do programa em tempo real precisamos de um sistema que protege o programa contra alterações de risco que podem comprometer o comportamento natural do programa e exigir reinicialização total. Nestes casos chamamos @EST para aplicar um reset de imediatos em todo o programa.

@EST acelera o proscesso de otimizações e aperfeiçoamento IA/Programa, permite que IA/Desenvolvedor faça experimentos alterando entradas de imediatos diferentes do padrão de inicialização em tempo de execução do programa atravez de @MOD, caso estas alterações quebrem o programa acionamos @EST para reaplicar valores padrão no programa, trate-o como uma reinicialização rapída.


------------------- FUNCIONAMENTO -----------------------
(explicação clara, sem código primeiro)

@EST fica no fundo de F-RAM no SO próprio, entretanto vamos usa-lo inicialmente para linux, sendo assim faremos o seguinte:
@EST ficará no fundo da stack e deve ser proscessado antes de tudo. Enteda que @EST é um mini programa interno no qual irá setar todos imediatos do programa com seus devidos valores, por enquanto apenas números inteiros.

para isto ser possivel precisamos entender que offsets devem ser precisos. A cada estatico de valor diferente adicionado teremos 8bytes a mais na LINHA, este valor estático pode referenciar mais de 1 imediato.

um exemplo simples sem código:

valor = @EST = 50
altere no offsetX valor
altere no offsetY valor

para cada imediato a ser alterado precisamos de comandos para offsets, estes tambem ocupam espaço fisico, e interferem nos valores de offsets.
sempre que alteramos o programa em termos de novos comandos ou remoção de comandos, mudamos offset de todo o programa, por isto é crucial que VPuG resolva-os com excelencia.

no ponto que estou atualmente não existe mais string ou outras coisas do tipo. e isso tratarei mais adiante pois é muito grande o conteudo a apresentar, entenda que em @EST só existem numeros inteiros por enquanto positivos, e/ou bits logicos. cada um limitados ao maximo de 64bits de representação = 8bytes. isso é devido aos registradores 64bits.

---------------------- IMPORTANTE! ----------------------

@EST funciona no momento de montagem apenas. sendo inutil por enquanto durante o uso do programa, mais eu preciso
manter a coerencia doque estou fazendo, visto que objetivo final é uma mudança de paradigmas. sendo assim isto é nescessário.

Mais um detalhe importante sobre @EST, é que ao finalizar a fabricação do programa, e distribuir para usuários comuns, poderemos setár formas de
compilações diferentes em VPuG, onde não haverá @EST, ou seja, uma vez programa finalizado, podemos setar todos @EST dirétamente
nos imediatos dos comandos. isso economiza muito espaço.

se o programa for feito para SOs atuais ja existentes, tambem poderemos setar na compilaçao que os comandos com imediatos, sejam 
escritos de modo a ocupar ainda menos bytes. um MOV RAX, 5, no momento de desenvolvimento, irá consumir 10 bytes, visto que eu
desenvolvi um padrão 64bits por @EST, isso é para facilitar a construção de VPuG, e tambem principalmente para que no futuro possamos
alterar imediatos em tempo real, quando eu estiver feito o SO próprio.

esta é a forma que eu encontrei de podermos tratar @EST hoje, mas tambem amanha com o novo sistema que venho moldando.

trataremos @EST apenas como numeros INTEIROS positivos, visto que MULBANREGs será o formato de tratamento de Átomos em P3X, no qual
é responsavel por representar tudo oque é visual, isso naturalmente inclui letras = strings.

@EST tambem permite que REFINEroot/user possa identificar oque deve existir e oque pode ser removido sem comprometer a funcionalidade.

------------------ CORELACIONADOS ------------------------

CBTR -> Monitoramento de Programa, pode chamar @EST para RESETAR estaticos do programa.

@MOD -> Substitui @EST para novos valores em imediatos, pode gerar erros. CBTR pode chamar @EST nestes casos


------------------ EXEMPLOS com PSEUDO CÓDIGO -------------


lea r15, [rel $$ + 7]	;neste caso uso rel $$ +7 porque é conteudo estatico e será resolvido na montagem do programa.
add r15, 6048 			;adicionamos ao endereço atual o valor de offset que se encontra o primeiro imediato a ser alterado
mov rax, 30				;primeiro valor em @EST = 30 estará em rax
mov qword [r15], rax 	;imediato sendo setado com valor numérico 30
mov rax, 80				;segundo valor em @EST = 80
mov qword [r15+64], rax	;imediato sendo setado com valor numérico 80
mov r15, OffSet 		;offset para o MUbinL (MUbin Linha)
jmp r15 				;salta para MUbinL


utilizamos em @EST (mov rax, VALOR) para depois alterar os imediatos do programa, isto é porque alterar valor em RAM via registrador é mais rapido doque via imediato por tanto isto:

mov rax, 15
mov qword [r15], rax

é mais rapido doque isto:
mov qword [r15], 15





