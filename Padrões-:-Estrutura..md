Sempre definam um número será utilizado mais de uma vez no escopo global. ( Evitar números soltos no código )
Podem usar um #define ou criá-lo como constante.

Ex:

#define Pi 3.141592653589793238462643

---------------------------------------------

Sempre que aplicável, coloque primeiro os includes dos .h e depois os das bibliotecas necessárias ao funcionamento do código.

Ex:

#include " .h "

#include < bibliotecas >

---------------------------------------------

Padrão para classes:

#ifndef NOME_DA_CLASSE_H
#define NOME_DA_CLASSE_H

#include " .h "

#include < bibliotecas >

class Classe{
     ...

     // Métodos Polimórficos :

     ...

     // Métodos para Manipulação do Tad:

     ...

     Basicamente, separe os métodos em categorias para facilitar a leitura. Utilize o pokemon.h como exemplo.
};

#endif // NOME_DA_CLASSE_H

---------------------------------------------

Construtores próprios para heranças, por exemplo :

Pokemon::Pokemon(std::string nome,char tipo,int ataque,int defesa,int agilidade ,int hp,int crit):
	_nome(nome),_tipo(tipo),_ataque(ataque),_agilidade(agilidade),_hp(hp),_crit(crit),current_hp(hp){};

---------------------------------------------

Caso for necessário implementar algum header, no .h ao lado das funções coloque uma breve descrição do que ela faz.
Por exemplo:

#ifndef BATALHA_H
#define BATALHA_H

#include "pokemon.h"
#include "pokemon_agua.h"

void verificar_morto(Pokemon *); // Verifica se o HP do pokemon é <=0. Caso seja gera uma exceção ou trata essa exceção

int rola_dados(); // Gera um número aleatório entre 1 e 10. Utilizado para calcular a chance de crit, por exemplo.

#endif // BATALHA_H