<h1>Projeto da disciplina CET-058-2019.1:
 <p>Projeto realizado por Marcos Vinícius Fortuna Figueiredo e Gabriel Figueiredo Goes para disciplina de compiladores<br \> CET-058 do curso de ciências da computação ministrado pelo professor Mathias Brito.
<p>

<h1>Linguagem escolhida:
     <p> 
           A linguagem escolhida para a realização do compilador será a linguagem de programação c,
       devido <br \>a um melhor conhecimento dos desenvolvedores do projeto com esta linguagem, 
       e pelo fato da<br \> linguagem ser bem definida e utilizada ao longo dos anos.
     <p>

<h1>Definições da Linguagem:
<h1>Hello world em c:
<p>
<pre>int main(void){<\pre>
     <code>printf("hello world!");
     return 0;
<\code>}
<\p>
<h1> Tipos de dados no c:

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

<h1>Como declarar uma variável:


  int variavel=10;
  char caractere = 'a' ou "a";
  float real = 0.01;
  double real = 1512130.123123;
  int *ponteiro = &variavel;

<h1>Operadores:
<h2>Aritméticos:

   |Operador  |Finalidade   |Exemplo|
   |:--------:|:------------|:-----:|
   |"+"       |Adição       |5+2    |
   |"-"       |Subtração    |5-2    |
   |"*"       |Multiplicação|5*2    |
   |"/"       |Divisão      |5/2    |
   |"%"       |Resto        |5%2    |
   
>[!NOTE]
>Lembrando que o operador de resto da divisão só é valido para números inteiros
<h2>Relacionais:

Operador|Significado
|:------:|:-------------|
|">"     |Maior Que     |
|"<"     |Menor Que     |
|">="    |Maior ou Igual|
|"<="    |Menor ou Igual|
|"=="    |Igual a       |
|"!="    |Diferente de  |

<h2>Lógicos:

|Operador|Nome|
|:------:|:---|
|&&      |And |
| \|\|   |Or  |
|!       |Not |

<h2>Lógicos Bit a Bit:
   
|Operador|Função|
|:------:|:-----|
|&       |And(E)|
|\|      |Or(ou)|
|^       |Xor   |
|~       |Not   |
|">>"    |Deslocamento a direita|
|"<<"    |Deslocamento a esquerda|
## operador Ternário:
<p> Sintaxe: (Condição? True_value: false_value);</p>

<p> 
<code>int main()
{
   int x=1, y ;
   y = ( x ==1 ? 2 : 0 ) ;
   printf("x value is %d\n", x);
   printf("y value is %d", y);<\code>
}
</p>

## Operadores de incremento e decremento:

<p>
Operadores de incremento são usados para aumentar o valor da variável em um<br />
e operadores de decremento são usados para diminuir o valor da variável em um<br />
em programas em c.<br \>
</p>
-Exemplo:
Operador de incremento: ++ i; i ++; ,
Operador de decremento: - - i; Eu - - ;


## Operadores especiais:

|Operadores|Descrição                 |
|:--------:|:-------------------------|
|&         |obtém endereço da variável|
|*         |ponteiro para uma variável|
|sizeof()  | tamanho da variável      |
# Controle Condicional:
<p> O grupo de instruções é executado quando a condição é verdadeira.</p>
|Declaração |Sintaxe                      |
|:---------:|:----------------------------|
|if         |if (condição) {declarações; }|
|if else    |if (condição) {declarações; }|
|           |else{Statement3; Statement4;}|
|if aninhado|if (condição) {declarações; }|
|           |elseif(condição){Statement3; |
|           |Statement4;}                 |


<h1>Referências:
<a href="https://fresh2refresh.com/c-programming/">Fresh 2 Refresh/ c programming
<a href="https://pt.wikibooks.org/wiki/Programar_em_C/Operadores">WikiLivros-Programar em C/Operadores






