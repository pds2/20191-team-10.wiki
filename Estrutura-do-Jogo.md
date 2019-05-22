	All contents hereafter are subject to change!

Sistema de batalha em turnos simplificado, semelhante ao que vemos nos jogos da franquia Pokemon.

IMPORTANTE: 
- Procurar formas de trabalhar sempre com números inteiros (simplificar nossas vidas).
- Usem a versão C++ 11 standard.

**1) Tad's:** Conceitos da matéria podem ser implementados ( Herança, Encapsulamento, Composição )

	_**.TAD Pokemon:**_
	
	_nome
        _tipo
	_atributos:
		- ataque
                - defesa ( quanto subtrai do dano ao ser atacado )
		- agilidade ( quem tem maior agilidade age primeiro )
		- hp
		- crit ( valor que deve ser somado ao ataque em caso de ataque critico )

        _**.TAD Especifico para cada Pokemon ( ex: TAD Bulbasauro ):**_

       	_perks_ou_características_especiais: ( No momento é só uma ideia que pode ser implementada )
		- Uma série de características passivas ( inatas ) a cada pokemon  no intuito de diversificar 
                jogabilidade. Por exemplo : Primeape ( agressivo – aumenta o dano de crítico ).

	_habilidades_especiais:
		- A princípio cada pokemon terá acesso a 4 habilidades ( funções ). A primeira será a mais fraca e a 
                última a mais forte.

	_**.TAD Jogador:**_

	_nome

	_vetor_de_pokemons (decidir qual estruturas de dados será a melhor : mapa,list,vector,etc )

	_liderança_do_treinador:
		- Único sistema de level up a ser implementado. A princípio a capacidade de liderança do treinador só irá 
                crescer quando ele atingir alguma meta como, por exemplo, ganhar de um mestre de ginásio.
		- Quanto maior a capacidade de liderança de um treinador :
			- Mais rápido seus pokemons agem
			- Maior o número de pokemons que o treinador pode ter
			- Nível 1 : uma habilidade; Nível 4 (máximo) : todas as habilidades liberadas

**2) Mecânicas :**

	A) Rock, Paper, Scissors de atributos:

	O que governa dano : ataque e crítico
	O que governa defesa : defesa e HP
	O que governa a ordem de turnos : agilidade e liderança do treinador
	
	Quem tem muita força possui menos defesa e agilidade
	Quem tem muita defesa possui menos força e agilidade
	Quem tem muita agilidade possui menos força e defesa

	B) Habilidades

	C) Status effects : stuns,slows,poison,paralisys,blindness,etc.

	D) Características especias: tipos (folha,agua,fogo,fantasma,psíquico), grande,etc. ( Candidatos a Polimorfismo )
		As características especiais são passivas, ou seja, apenas modificam variáveis já implementadas. Por 
                exemplo, um pokemon grande, caso atacado por uma habilidade que causa paralisia, tem menos chance de ser 
                paralisado. Outro exemplo:
		Pokemon's folha dão mais dano e recebem menos dano de pokemon's do tipo água.

**3) Quanto ao que cada atributo representa:** ( Será útil na hora de fazer a interface textual. Deixar mais legível )

* Força A = 30 dano;	Defesa A =  -18 dano;		Agilidade A = 6;	
* Força B = 25 dano;	Defesa B =  -15 dano;		Agilidade B = 5;
* Força C = 20 dano;	Defesa C =  -12 dano;		Agilidade C = 4;
* Força D = 15 dano;	Defesa D =  -9   dano;	        Agilidade D = 3;
* Força E = 10 dano;	Defesa E =  -6   dano;		Agilidade E = 2;
* Força F = 5   dano;	Defesa F =  -3   dano;		Agilidade F = 1;
----------------------------------------------------------------------------
* Liderança Mestre	 	= 4; Acesso a 4 habilidades (todas)
* Liderança Profissional	= 3; Acesso a 3 habilidades
* Liderança Treinador       	= 2; Acesso a 2 habilidades
* Liderança Novato 		= 1; Acesso a 1 habilidade


