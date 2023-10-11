LCP

Liskov Substitution Principle
​

Princípio da substituição de Liskov — Uma classe derivada deve ser substituível por sua classe base.
​

"Se S é um subtipo de T, então os objetos do tipo T, em um programa, podem ser substituídos pelos objetos de tipo S sem que seja necessário alterar as propriedades deste programa."
​

Na prática, todas as classes filhas (que foram implementadas através de uma herança) devem manter os mesmos comportamentos da classe pai. Isto é, classes derivadas podem ser substitutas de suas classes base, ou ainda: toda e qualquer classe derivada pode ser usada como se fosse a classe base.


**Exemplo**


![pessoa](https://lh6.googleusercontent.com/i5tFuN7zfLKp0Gj9U10GLpFRteVOddUAIixPDqICaI3NEGasQSjSBGH6CeXNxyLUiVikkjB50DGg3jrA05BFjNfihoKX7l63Q2usg2JLEKD2VzmuCPmFoCTnggA05MUIOTcwcRmD)


    Exemplos Código

​
![codigo](https://community.revelo.com.br/content/images/size/w1000/2022/10/solid5.png)