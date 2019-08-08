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
<br />

```cpp
int main(void){<\pre>
    printf("hello world!");
    return 0;
```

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

```cpp
  int variavel=10;
  char caractere = 'a' ou "a";
  float real = 0.01;
  double real = 1512130.123123;
  int *ponteiro = &variavel;
```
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

```cpp
int main()
{
   int x=1, y ;
   y = ( x ==1 ? 2 : 0 ) ;
   printf("x value is %d\n", x);
   printf("y value is %d", y);<\code>
}
```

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

#Loop condicional:


<h1>Referências:
<p>
<a href="https://fresh2refresh.com/c-programming/">Fresh 2 Refresh/ c programming <br />
<a href="https://pt.wikibooks.org/wiki/Programar_em_C/Operadores">WikiLivros-Programar em C/Operadores
</p>






