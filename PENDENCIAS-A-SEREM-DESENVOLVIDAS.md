---------------- PENDENCIAS a serem desenvolvidas -----------------



o sistema de Play.Ubins calcula offsets apartir dos dados de cada MU/Ubin, e monta o arquivo play.bin totalmente ajustado.
CBTR lê play.bin, carrega todas dependencias, constroi um MUbin final gigante em binario.
RMI apenas monta este MUbinf(MUbin final) na F-RAM, trate RMI agora como um gerenciador de mochilas.

agora só é utilizado apenas 1 Ubin e 1 MUbin de cada na F-RAM, isso torna o programa minusculo, oque é "repetitivo" são os IUbins(Ubins de controle) encadeados em linha, eles emitem entradas, e controlam saltos de MU/Ubins.






COM o novo sistema de RMI e CBTR que instalam apenas 1 MU/Ubin de cada na F-RAM, em caso de alterações de tempo real por PlayUbins:

substituição de Ubin por outro de tamanho diferente:
quando o desenvolvedor em PlayUbins seta novos parametros que exigem um Ubin ainda não instanciado na F-RAM, PlayUbins carrega-o emcima de todos apos CPUs e altera apenas os imediatos de IUbins para offset apontar ao novo Ubin escolhido. este comportamento garante velocidade de compilação em tempo real e evita a nescecidade de remontar tudo, visto que se focemos eliminar o Ubin anterior utilizado, e instalar o novo Ubin desejado no lugar dele os tamanhos são diferentes obrigando remontagem total para correção de offsets.

o programa sendo totalmente ajustado o desenvolvedor poderá confirmar alteração, e PlayUbins irá gerar produto final onde uma nova mochila será inicializada em paralelo com a anterior porem em segundo plano, e quando finalizada poderemos sair da mochila anterior, e saltar para a nova.



---------------
estudar compactar dados de 64bits para 16bits com 4 ciclos para compactação, e 4 chaves. via xor

cojitar possibilidade de XOR servir tambem para regredir bits, impedindo saltos. em mulbanregs se em 16 bits precisarmos estrapolar o valor ele saltaria para o proximo copo, para impedir isso poode ser aplicado mascara de redução, armazenar na ram o valor de redução, tratar os dados, e ao final recuperar a redução.

---------
cojitar possibilidade de permitir que GPUs podem ser util para proscessar átomos de P3X fora da parte visivel da camera, assim permitindo calculos em temo real do mundo inteiro de P3X pois CPU proscessa só oque é visivel


-------------
cojitar construir um mini gestor de ponteiro RSP que trabalha lado a lado com CBTR. inicialmente construir um IUbin especifico que seta ponteiro de RSP, depois ampliar para um motor que usa esse IUbin para gerir os dados de RSP: @livre, @comp, @Mulbanregs etc...
posso usar um metodo de manter ponteiro estatico em RSP e em cada Ubin que precisa utilizar F-RAM este minimotor coleta os dados de um espaço da F-RAM diferente, e joga na parte RSP onde esta o ponteiro, isso pode ser complexo, e torna um pouco mais lento, visto que exige realocação de memoria por uso porem torna mais facil trabalhar, e mais previsivel.
-----------

GPU precisarei de fazer Ubins utilizando não assembly, vai ter que ser spir-v:


-------------
Pensar como arrancar dados do HD/pendrive para RAM com RMI.

-------------

