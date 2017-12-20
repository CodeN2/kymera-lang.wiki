EM CONSTRUÇÃO

Blocos serão por chaves {} da mesma forma que o C/C++, Dart, Go, Java, C# e JS usam, pois o uso de begin e end são desnecessários.

--Variáveis:
---A declaração é opcional assim como no GoLang.
a //igual ao var, mas é de forma implícita.
var a //simplesmente declara a variável como qualquer tipo
smallint a
int a
float a
double a
char a
string a
bool a
struct a
dic a // a{ 'b' : 1; 'c' : 2}
tuple a // a()
array a // a[] // a<Array>
const A
enum a
*ponteiro
**ponteiro_de_ponteiro
global int a

--Estruturas de repetição:

for elemento in elementos {
  //procedimento
}

for (int x; x<10; x++) {
  //procedimento
}

while ( x < y ) {
  //procedimento
}

do {
  //procedimento
} while ( x < y )

until( x < y ) {
  yield
  //procedimento

}

//podem ter o método continue e break.

do {

  //procedimento

} until ( x < y )

--Comentários:

#comentário de unica linha

//comentário de unica linha

/* comentário de
*/multiplas linhas

--Funções:
func correr (var a) {
  //faz algo
  return algo
}
.sucess {
}
.error {
}
.then {
}
.catch {
}
.finally {
}

funcao () {
    //do anything
}


--Tratamento de erros
try{
} execept {
} finally {
}

--Fluxo

if (condição) {
} else {
}

if (condicao 1) {
} elif {
}

switch (valor) {
  case 1:
    //faça x
    //break não é necessário
  case 2, 3: 
  default: 
}

unless (condicao) {
}

label a
goto a

--Orientação a objetos:
 class Animal {
   constructor(var a, var b) {
     this.a = a
     this.b = b
   }

  func voar () {
  }
}

class Cachorro extends Animal, Outro {
}

class Gato implements Animal, Outro {
  super(a)
  //permite sobrescrita de métoco
}

gato = Gato(var a, var b) //instanciação

static class Veiculo {
}

abstract class Veiculo {

}

--Documentação:
doc ('texto documentado') //receber um texto simples, caso precise de muitas linhas, passe como parâmetro um arquivo txt.

--Modificadores de acesso:
---em class, os atributos são privados e métodos são privados por padrão. funções em geral são públicas.
---public: blabla
---private: blabla
---protected: blabla

--Métodos padrão

map ()
lambda ()
int(), str(), double(), float(), ...
find_one()
find_all()
exist()
empty()

--Operadores aritimético
-
+
*
^
/
%

--Operadores lógico
==
<=
>=
===
or // ||
and // &&
xor
nor // !||
nand // !&&
not // !

--Operadores de atribuição:


funções:
-pass