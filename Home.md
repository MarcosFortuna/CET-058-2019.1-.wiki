<h1>Projeto da disciplina CET-058-2019.1:
 <p>Projeto realizado por Marcos Vinícius Fortuna Figueiredo e Gabriel Figueiredo Goes para disciplina de compiladores
 CET-058 do curso de ciências da computação ministrado pelo professor Mathias Brito.
<p>

# Conceitos

## Compilador:

<p>Um <a href="http://www.dca.fee.unicamp.br/~eleri/ea876/04/cap3.pdf">compilador</a> é um programa de sistema que traduz um programa descrito em
uma linguagem de alto nível para um programa equivalente em código de máquina
para um processador. Em geral, um compilador não produz diretamente o código de
máquina mas sim um programa em linguagem simbólica (assembly) semanticamente
equivalente ao programa em linguagem de alto nível. O programa em linguagem
simbólica é então traduzido para o programa em linguagem de máquina através de
montadores.</p>

## Análise Léxica:
<p><a href="https://pt.wikibooks.org/wiki/Constru%C3%A7%C3%A3o_de_compiladores/An%C3%A1lise_l%C3%A9xica">Análise léxica</a> é o processo de analisar a entrada de linhas de caracteres (tal como o código-fonte de um programa de computador) e produzir uma sequência de símbolos chamado "símbolos léxicos" (lexical tokens), ou somente "símbolos" (tokens), que podem ser manipulados mais facilmente por um parser (leitor de saída). O componente do compilador responsável pela execução desse processo é conhecido como Analisador léxico.

O analisador léxico, ou scanner como também é chamado, faz a varredura do programa fonte caractere por caractere e, traduz em uma sequência de símbolos léxicos ou tokens. É nessa fase que são reconhecidas as palavras reservadas, constantes, identificadores e outras palavras que pertencem a linguagem de programação. O analisador léxico executas outras tarefas como por exemplo o tratamento de espaços, eliminação de comentários, contagem do número de linhas que o programa possui e etc.</p>

## Análise sintática:
<p>Um <a href="https://pt.wikipedia.org/wiki/Analisador_sint%C3%A1tico_LR">analisador sintático</a> LR (também chamado parser LR) é um algoritmo de análise sintática para gramáticas livres de contexto. Ele lê a entrada de texto da esquerda para a direita e produz uma derivação mais à direita . Outro termo usado é analisador sintático LR(x), no qual x refere-se à quantidade de símbolos posteriores ao símbolo atual (ainda não consumidos da entrada) que são usados para tomar decisões na análise. Geralmente esse valor é 1, sendo omitido. Uma gramática livre de contexto é chamada LR(x) se existe uma analisador sintático LR(x) para ela.

Um analisador sintático LR é dito um analisador sintático de ascendente (bottom-up) pois ele tenta deduzir as produções da gramática a partir dos nós folha da árvore. Várias linguagens de programação são descritas por uma gramática LR(1), ou pelo menos parecida, e por isso os analisadores sintáticos LR são geralmente usados por compiladores para realizar a análise sintática do código fonte. </p>

## Análise semântica:
<p>A <a href="https://pt.wikipedia.org/wiki/An%C3%A1lise_sem%C3%A2ntica">análise semântica</a> trata a entrada sintática e transforma-a numa representação mais simples e mais adaptada a geração de código. Esta camada do compilador fica igualmente encarregada de analisar a utilização dos identificadores e de ligar cada uma delas a sua declaração. Nesta situação verificar-se se o programa respeita as regras de visibilidade e de porte dos identificadores. Além disso, é também esperado que no processo da compilação verifique se cada expressão definida tem um tipo adequado conforme as regras próprias da linguagem.

O objetivo da análise semântica é trabalhar nesse nível de inter-relacionamento entre partes distintas do programa. As tarefas básicas desempenhadas durante a análise semântica incluem a verificação de tipos, a verificação do fluxo de controle e a verificação da unicidade da declaração de variáveis. Dependendo da linguagem de programação, outros tipos de verificações podem ser necessários.</p>
# Ferramentas utilizadas:

<p> O projeto foi feito utilizando o sistema operacional Linux Ubuntu  versão 18.4. Para a realização do projeto é necessário a criação de analisadores léxicos, sintáticos e semânticos, para realização deste processo vamos utilizar ferramentas para auxiliar este processo, que serão explicados abaixo: </p>


## Flex/Lex:
<p><a href="https://en.wikipedia.org/wiki/Flex_(lexical_analyser_generator)">Flex</a> (fast lexical analyzer generator) é uma alternativa de software livre e de código aberto à lex. É um programa de computador que gera analisadores léxicos (também conhecidos como "scanners" ou "lexers"). É freqüentemente usado como a implementação de lex juntamente com o gerador de analisador Berkeley Yacc em sistemas operacionais derivados de BSD ou junto com o GNU Bison  em portas *BSD  e em distribuições Linux.</p>

### Instalação:
    
<p>Para a instalação no Ubuntu se faz necessário realizar os seguintes passos:</p>
 
<ol>
  <li> Abra o terminal do Ubuntu.</li>
  <li>Execute as seguintes instruções:</li>
  <li>sudo apt-get update</li>
  <li>sudo apt-get install flex</li>
</ol>

## GNU Bison:
<p><a href="https://en.wikipedia.org/wiki/GNU_Bison">Bison</a> é um gerador de analisador que faz parte do Projeto GNU. Bison lê uma especificação de uma linguagem livre de contexto, avisa sobre quaisquer ambiguidades de análise e gera um analisador (em C , C ++ ou Java ) que lê sequências de tokens e decide se a seqüência está de acordo com a sintaxe especificada pela gramática. Os analisadores gerados são portáveis: eles não requerem nenhum compilador específico. Bison por padrão gera analisadores LALR (1), mas também pode gerar analisadores LR , IELR (1) e GLR canônicos.</p>

### Instalação:
<p>Para a instalação no Ubuntu se faz necessário realizar os seguintes passos:</p>
 
<ol>
  <li> Abra o terminal do Ubuntu.</li>
  <li>Execute as seguintes instruções:</li>
  <li>sudo apt-get update</li>
  <li>sudo apt-get install bison</li>
</ol>
<h1>Linguagem escolhida:
     <p> 
           A linguagem escolhida para a realização do compilador será a linguagem de programação c,
       devido <br \>a um melhor conhecimento dos desenvolvedores do projeto com esta linguagem, 
       e pelo fato da<br \> linguagem ser bem definida e utilizada ao longo dos anos.
     </p>
    
## C:

<p><a href="https://pt.wikipedia.org/wiki/C_(linguagem_de_programa%C3%A7%C3%A3o)">C</a> é uma linguagem de programação compilada de propósito geral, estruturada, imperativa, procedural, padronizada por Organização Internacional para Padronização (ISO), criada em 1972 por Dennis Ritchie na empresa AT&T Bell Labs para desenvolvimento do sistema operacional Unix </p>


<h1>Definições da Linguagem:
<h2>Hello world em c:
<p> Exemplo:</p>

```cpp
int main(void){<\pre>
    printf("hello world!");
    return 0;
```

<h2> Tipos de dados no c:

|Tipo de dado      | Significado            |
|:---------------- | :----------------------|
|char              | caractere              | 
|shor int          | inteiro curto          |  
|int               | inteiro                | 
|unsigned int      | inteiro sem sinal      |  
|long int          | inteiro longo          |  
|unsigned long int | inteiro longo sem sinal| 
|float             | flutuante              | 
|double            | flutuante duplos       | 
|long double       | flutuante duplo longo  | 

<h2>Como declarar uma variável:
<p>Sintaxe:tipo nome (inicializar opcional);</p>
```cpp
  int variavel;
  char caractere = 'a' ou "a";
  float real = 0.01;
  double real = 1512130.123123;
  int *ponteiro = &variavel;
```
<h2>Operadores:
<h3>Aritméticos:

   |Operador  |Finalidade   |Exemplo|
   |:--------:|:------------|:-----:|
   |"+"       |Adição       |5+2    |
   |"-"       |Subtração    |5-2    |
   |"*"       |Multiplicação|5*2    |
   |"/"       |Divisão      |5/2    |
   |"%"       |Resto        |5%2    |
   
>[!NOTE]
>Lembrando que o operador de resto da divisão só é valido para números inteiros
<h3>Relacionais:

Operador|Significado
|:------:|:-------------|
|">"     |Maior Que     |
|"<"     |Menor Que     |
|">="    |Maior ou Igual|
|"<="    |Menor ou Igual|
|"=="    |Igual a       |
|"!="    |Diferente de  |

<h3>Lógicos:

|Operador|Nome|
|:------:|:---|
|&&      |And |
| \|\|   |Or  |
|!       |Not |

<h3>Lógicos Bit a Bit:
   
|Operador|Função|
|:------:|:-----|
|&       |And(E)|
|\|      |Or(ou)|
|^       |Xor   |
|~       |Not   |
|">>"    |Deslocamento a direita|
|"<<"    |Deslocamento a esquerda|

### operador Ternário:
<p> Sintaxe: (Condição? True_value: false_value);</p>

```cpp
int main()
{
   int x=1, y ;
   y = ( x ==1 ? 2 : 0 ) ;
   printf("x value is %d\n", x);
   printf("y value is %d", y);<\code>
}
```

### Operadores de incremento e decremento:

<p>
Operadores de incremento são usados para aumentar o valor da variável em um<br />
e operadores de decremento são usados para diminuir o valor da variável em um<br />
em programas em c.<br \>
</p>
-Exemplo:
Operador de incremento: ++ i; i ++; ,
Operador de decremento: - - i; Eu - - ;


### Operadores especiais:

|Operadores|Descrição                 |
|:--------:|:-------------------------|
|&         |obtém endereço da variável|
|*         |ponteiro para uma variável|
|sizeof()  | tamanho da variável      |
## Controle Condicional:
```cpp
int main(){
   if(condicao){
   // intruções
   }
   else if(condição){
   // intruções do if aninhado
   }
   else{
    // intruções
   }
}
```
<p> O grupo de instruções é executado quando a condição é verdadeira.<br /> Caso seja falso ele parte para os outros blocos de instrução.</p>

## Laço condicional:
<p>As instruções de controle de loop em C são usadas para executar operações de loo<br />p até que a condição especificada seja verdadeira. O controle sai das instruções de loop <br />quando a condição se torna falsa.<br />Existem 3 tipos de instruções de laço em c, são elas:</p>

### 1. for

```cpp
   for(i = 0; i < 10; i++){
        \\instruções
   }
```
### 2. while

```cpp
   i=0;
   while(i < 10){
        \\instruções
        i++;
   }
```
### 3.do  while

```cpp
   i = 0;
   do{
   // intruções
   i++;
   }while(i<10);
```
## Controle de caso:

<p>As instruções usadas para executar apenas um bloco específico de instruções em uma série<br /> de blocos são chamadas de instruções de controle de caso.<br />

Existem 4 tipos de instruções de controle de caso na linguagem C. Eles são:<br />
</p>

### 1.switch e break:

  <p> switch case é usado para executar apenas instruções de caso específicas com base na expressão do switch<br />
      break é usado para terminar instruções de laço e suas instruções subsequentes   
</p>

  ```cpp
      switch(value)
   {
     case 1:
     //intruções
     break;
 
     case 2:
     //intruções
     break;
 
     case 3:
     //intruções
     break;
 
     case 4:
     //intruções
     break;
 
     default :
     //intruções;
   }
  ```
### 2.continue:
<p>
     É utilizada para continuar as instruções de um laço condicional.Logo as instruções da iteração atual depois 
     do<br/>continue são ignoradas e a iteração recomeça novamente.
</p>

```cpp

 for(i=0;i<10;i++)
   {
     if(i==5 || i==6)
     {
       // instruções
       continue;
     }
     // instruções
 ```

 ### 3.goto:
<p>
     As instruções goto são usadas para transferir o fluxo normal de um programa para o rótulo especificado no programa.
</p>

 ```cpp
int main(){
   int i;
   for(i=0;i<10;i++)
     {
   if(i==5)
   {
     //instruções
     goto Capivara;
   }
  //instruções
}
 
Capivara : //instruções
}
 ```
## Tipos de qualificação no c:
<p>Existem 2 tipos de qualificadores disponíveis em C:</p>
   
### 1.const: 

<p>são como as variáveis normais porém não podem ter seu valor modificado.</p>


 ```cpp
   const int valor = 360;
 ```

### 2.volatile:

<p> Quando uma variável é volátil o programa pode ou não alterar o valor dela, mas esse valor é variavel<br /> e pode ser alterado sem qualquer atribuição feita pelo programa  
</p>

 ```cpp
  volatile int relogio;
 ```
## Strings:
  
<ul>
  <li>C Strings são nada mais que array de caracteres terminados com caractere nulo ('\ 0').</li>
  <li>Este caractere nulo indica o final da string.</li>
  <li>As cadeias são sempre colocadas entre aspas duplas. Visto que o caractere é colocado entre aspas simples em C.</li>
</ul>

```cpp
int main ()
{
   char string[20] = "fresh2refresh.com"; \\declaração da string
 
   printf("The string is : %s \n", string );
   return 0;
}
```

## Função:
<ul>
<li>Declaração de função ou protótipo - Informa ao compilador sobre o nome da função, os parâmetros da função e o tipo de dados do valor de retorno.</li>
<li>Chamada de função - Chama a função real</li>
<li>Definição de função - contém todas as instruções a serem executadas.</li>
</ul>

```cpp
//declaração da função
float square ( float x );                               
// inicio da função principal
int main( )               
{
    float m, n ;
    printf ( "\nEnter some number for finding square \n");
    scanf ( "%f", &m ) ;
    //chamada da função
    n = square ( m ) ;                      
    printf ( "\nSquare of the given number %f is %f",m,n );
}
 
float square ( float x )   // Definição da função
    float p ;
    p = x * x ;
    return ( p ) ;
}
```

<h1>Referências:
<p>
<a href="https://fresh2refresh.com/c-programming/">Fresh 2 Refresh/ c programming</a> <br />
<a href="https://pt.wikibooks.org/wiki/Programar_em_C/Operadores">WikiLivros-Programar em C/Operadores</a>
</p>






