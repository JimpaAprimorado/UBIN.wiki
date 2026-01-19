--------------MOTOR de PARTIDA-----------------

tem o intuito de incializar a primeira mochila, estou adiando esta parte pois primeiro faremos Ubins fucnionarem em SOs ja existentes.

para o motor de partida o passo MdP é: um documento feito por PlayUbins vai determinar a montagem de MU/Ubins de incialização do SO minimo, oque será descartado posteriormente e tambem me dará RIP ponteiro na base da mochila onde se encontrará RMI. apartir dai então RMI monta o primeiro MUbinfinaldescartavel e MUbinf o ecosistema de Ubins, tanto os descartaveis como aqueles de loop(estes que contem tudo aquilo ja falado anteriormente, como dados estaticos "variaveis" etc.. alem do proprio motor(CPUs).

ate aqui então tudo beleza. oque é que preciso fazer então.
preciso criar um outro RMI interno que ficará dentro do loop, este RMI interage com inputs e outputs, interface grafica etc.. este permite que em realtime possa alterar exatamente os bits/bytes de @EST, @COMP, @SIG, @MULBANREGs. claro vamos manter aqueles parametros de regras obrigatorias, nas quais imediatos de 64bits não aceitam maiores que isso, sendo assim esse mini RMI não vai permitir alterar. vamos chamalo de: 




---------montagem pelo RMI mochila mae------------
considere como exemplo não como Ubins são de verdade:

eu salvo as variaveis como var.bin, salvo as constantes como const.bin, salvo o pacote completo de sequencia de ubins em ubins.bin, dai eu junto tudo na seguinte ordem:

const.bin -> ubins.bin -> var.bin
sendo assim a unica coisa que cresce é variaveis. então elas ja podem ir escalando pra cima na ram naturalmente. as constantes e os ubins são estaticos então podem ficar no começo da alocação permitida na ram. claro que este conceito ainda é minimo. porem acho que fica bem esclarecido.

mais preciso saber. se um pc tem a ram eu consigo encontrar a metade dela?. vamos supor que eu faça um mini loader ele carrega roda na maquina e muda pra longmode 64bits. dai eu to no meu SOminimo. mais ainda assim eu quero por ex partir a ram no meio, eu consigo fazer isso pra eu poder carregar 2 mochilas(pacotes montados de const+ubin+var). quando eu falo partir no meio digo o meio efetivo real(depois das partes da ram que são exclusivas para funcionamento minimo). a ideia é repartir a RAM dinamicamente diacordo a nescecidade, e construir F-RAM's para fornecer a mochilas.

A ram real não é continua, pois possui "buracos" quando chegar no estagio de construir a mochila mae (RMI especial para montagem de mochilas) irei aprofundar com mais detalhes, porem ja adianto que sera nescessário construir uma continuidade, montando um mapa virtual simples da ram, e depois separar assim o espaço desejado para fornecer F-RAM.

quando digo um mapa virtual, não estou dizendo que F-RAM será virtual. a ideia é que este mapa tenha apenas um apontamento referencial para a memoria real, ou seja não haverá memoria virtual como SOs usam atualmente, isso seria uma limitação se foce implementado antigamente onde PCs tinham 256Mb de ram, mais hoje no geral capacidade de RAM não é mais um problema, alem do mais o sistema Ubins são extremamente compactos.

apesar de MU/Ubins lidar com memoria real, ainda sim não há riscos dirétos de comprometimento (riscos de uma mochila invadir outra), pois durante montagem da mochila, regras fortes impedem que ela utilize valores diferentes do mapa F-RAM adquirido.






eu posso fazer algo ainda mais interessante.
eu faço assim:
const.bin + var_base.bin + Ubins.bin + livre.bin:

então agora as variaveis de start, são apenas para inicialização do programa para torna-lo funcional. e quando eu quiser alterar alguma coisa vou iniciar alterando em espaço livre.bin(que não existe.bin é só a representação da parte da memoria livre para o programa mexer), isso torna o programa ainda mais confiavel. se ele quebrar na ram livre ele busca o estado inicial na var_base e joga dinovo na livre. isso é excelente.

const.bin | var_base.bin | ubins.bin | livre.bin

Tradução arquitetural correta:

const.bin → estado imutável absoluto
var_base.bin → estado inicial conhecido (baseline)
ubins.bin → código puro
livre.bin → working set / estado mutável



e eu ainda posso copiar a mochila alterada para outro espaço na ram. se eu quiser alterar algo na var_base.bin então eu só copio a mochila para outra parte da ram com os novos parametros e com ponteiros rearanjados. dai se quebrar quebra fóra da mochila principal. isso torna o programa auto atualizavel muito simples, e IA lida muito bem com isso.
o tamanho da livre é dinamico. pois se eu quiser rodar muitas mochilas tenho que poder roda-las. então oque acontece é que se um pc tem pouquisima ram ele vai poder usar apenas 5 a 10 mochilas. depende do tamanho do programa, se for um game que consome 2gb e o meu SO consome 64mb sobra pra mais poucas mochilas. é só criar um header para cada mochila(programa) contendo espaço livre minimo requerido. dai se o pc tem pouca ram para abrir o game o SO avisa que tem muitos programas abertos, encerra-os desejados ou automático, salva o estado deles se precisar no HD, e abre o game normalmente. e isso vai ser dificil acontecer. pois estamos na era onde ate pcs antigos tem ram aceitavel. meu pc msm tem 4gb, mais esta totalmente ultrapassado, o minimo hj é 8gb e da pra usar tranquilo.




o SUB RSP, 8 é pq a pilha cresce pra baixo certo?. porque no meu SO vai ser ao contrario então esse print seria ADD certo?

não pode existir push / pop sempre assumem pilha para baixo Eles não sabem da sua convenção
Consequência direta

nem:
sub rsp, 8   ; com semântica de pilha
Porque isso já embute a convenção “downward stack”.

Como fazer no seu SO (pilha para cima)
Você usa RSP como ponteiro manual, não como “stack register mágico”.
Exemplo equivalente ao print anterior:
; RSP aponta para o próximo byte LIVRE (pilha cresce para cima)

mov [rsp], rax     ; grava valor
add rsp, 8         ; avança a pilha

Depois, para “desempilhar”:

sub rsp, 8
mov rax, [rsp]

Aqui você está definindo sua própria semântica.
Comparação clara
Pilha tradicional (Linux, ABI SysV)
sub rsp, 8
mov [rsp], rax

Pilha crescente (seu SO / P3X)
mov [rsp], rax
add rsp, 8

O efeito lógico é o mesmo — a convenção muda.




mais então isso me permite ja utilizar do jeito crescente. pois é só convenção de software então farei assim. vou usar pilha crescente desde ja para que fique facil portar ubins. mais ainda tenho um certo duvida:

quando fazemos MOV [RSP], RAX, se rax é 8 porque ele não ja sobe o ponteiro de RSP naturalmente?, ou melhor dizendo se o ponteiro não sobe naturalmente deveriamos fazer:
ADD RSP, 8 e só depois fazer MOV [RSP], RAX. parece estranho. 

ate entendo parcialmente o funcionamento ou seja, jogamos os dados onde o ponteiro de RSP esta, porem se foce assim esse ponteiro de RSP ja contem algum dado?, parece que não, então se não tem nenhum dado quando eu for puxar algum dado de RSP sempre deverei fazer sub rsp, 1 pra encontrar os primeiros 8bits?. então toda vez que eu for lançar um novo dado eu tenho ainda que ADD RSP, 8?



Enquato estamos usando SO atual, no meu caso Linux, ele é quem determina e escolhe espaço da ram para min, no entanto ele fornece uma memoria virtual(pagina) esta pagina é o mundo dos Ubins, é o universo deles. isso não implica problemas futuros quando Ubins se tornarem mochilas reais, com SO proprio.

O RMI é o conversor de loader que inicializa no SOs de hoje em dia, e no futuro com SO proprio, simplesmente altero só ele.