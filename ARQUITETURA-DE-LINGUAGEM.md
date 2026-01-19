------------------ ARQUITETURA DE LINGUAGEM ----------------------------------

por enquanto estou desenvolvendo VisualPlayUbinsGodot, no entanto ja estou o construindo proximo de como será o VISUALPLAYUBINS P3X, que utilizará um novo renderer, com isto apresento a arquitetura atual da linguagem:

-----MOCHILA:
cada programa deverá ser considerado uma MOCHILA. Esta será montada na memoria ram para atuar. o sistema de montagem é feito pelo RMI, a mochila conterá:

trate como pastas binárias!.

MUbinF {
	MUbin2 : {
		Estaticos
		MUbinReaproveitavel
		MUbinLinha
		MULBANREGS
	}
	MUbin1 : {
		EstaticosInicialização
		MUbinReaproveitavelInicialização
		MUbinLinhaInicialização
		MULBANREGsInicialização
	}
	
	
	MOD
	
}

montados na F-RAM:


MUbin2 -> ([EST][MUbinR][MUbinL][MULBANREGs]) MUbin1 -> ([ESTI][MUbinRI][MUbinLI][MULBANREGsI])

apos inicialização MUbin1 sera inutilizado, sendo assim considere na F-RAM:

[EST][MUbinR][MUbinL][MULBANREGs][           Restante da F-RAM             ]


Idealizando o programa final ainda em desenvolvimento:

[EST][MUbinR][MUbinL][MULBANREGs][CBTR][@MOD][      Restante da F-RAM      ]

Programa finalizado Pronto para ser entregue ao usuário final:

[MUbinR][MUbinL][MULBANREGs][      Restante da F-RAM         ]

ainda averá detalhes a serem desenvolvidos mais a ideia principal é esta.


explicando em detalhes as nomenclaturas e seus significados:

==============================

Ubins e MUbins, são apenas "bits logicos". portanto criei algumas definições e regras de como funcionará a montagem deles.

quando queremos fazer alguma coisa com esses MU/Ubins precisamos montalos em orden desejada, visto que o funcionamento ate então é AINDA sequencial. PlayUbins é o modo visual de se fazer isto, no entanto inicialmente determinei a seguinte forma:

1- fazemos a programação no modo visual, que é a montagem dos binarios em ordem desejada, para alcançar objetivo.

2- PlayUbins gera um arquivo de texto que será processado posteriormente. este arquivo de texto inicialmente vamos programar em texto ja utilizando ele, cortando caminho.

3- apos termos preparado o arquivo play.ubin precisamos de um programa responsavel por montalo, e ele se chama RMI. 

