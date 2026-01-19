-----------------MetaDados-----------------
o conceito de metadados é inicialmente para que em PlayUbinsVisual possamos saber com oque estamos trabalhando, e tambem facilita para montagem do arquivo play.ubin. dentro de cada Ubin só existem bytes lógicos então para informações: ou processamos em tempo real, ou mantemos a ideia de metadados. por enquanto não estou utilizando-o, e vou evitar usar. quando Ubin alcançar sua forma funcional irei montar SO proprio minimo, e isso fará mais sentido diacordo aos proximos documentos. de qualquer forma se Ubins crescer nos SOs atuais Metadados ja esta moldado:

MetaDadosx86-64.json
{
    "Soma1" : {
        "arquivo"   : "S1.bin",
        "versao"    : 1,
        "cancel"    : 0,
        "inputs"    : [],
        "outputs"   : [0],
        "bytesize"  : 8,
        "descri"    : "soma 2+3 sem entrada, saida[1]"
        "dependencias" :{
        
        }
    }
    "Soma2" : {
        "arquivo"   : "S2".bin,
        "versao"    : 1,
        "cancel"    : 0,
        "inputs"    : [0],
        "outputs"   : [0],
        "bytesize   : [n],
        "descri"    : "soma entrada [1] + 5, saida[1]"
    }
}

Como podem perceber agora temos um metadados basico que permite RMI montar os Ubins corretamente, em inputs e outputs, declaramos o Hex real local, assim RMI sabe onde esta saidas e entradas de cada Ubin.

os nomes dos bytes-logicos Ubins futuramente serão apenas idex 1,2,3,4... porem inicialmente manterei nomes strings nos arquivos, para facilitar debug.

era minha primeira ideia utilizar metadados para informar ao RMI como monta-los, e onde estão os imediatos a se alterar, eu não iria utilizar IUbins eu ia fazer isso:

suponha s1:
BITS 64
mov rax, 0xFFFFFFFFFFFFFFFF -> sentinela
add rbx, rax

então eu ia declarar em metadados onde se encontra nos bytes do Ubin o offset(inicio) dos bytes que representam a sentinela. mais desenvolvi uma melhoria, pois meu intuito é não precisar de metadados. Por isso criei IUbins.

voltamos ao RMI -----------------------------------

RMI é necessário, porque ja estou construindo uma linguagem que ultrapassará oque temos hoje, nescessitando assim que Ubins possibilitem a criação de um novo SO(sistema operativo minimo), e tambem funcione hoje no sistema atual.

sistema de utilização RAM:
	diferente dos modelos convencionais, utilizaremos a memória de baixo para cima, ou seja, os dados a serem armazenados serão instalados na memória da base para o topo.
	isso é nescessário, porque o funcionamento que planejei exige isto:
	

