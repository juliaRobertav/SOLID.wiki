ISP

Interface Segregation Principle

Princípio da Segregação da Interface — Uma classe não deve ser forçada a implementar interfaces e métodos que não irão utilizar.
​

Esse princípio basicamente diz que é melhor criar interfaces mais específicas ao invés de termos uma única interface genérica.
​

Quando você aplica o princípio de herança, fazendo uma classe herdar da outra, sua classe filha é obrigada a implementar os métodos da classe pai e como você já deve estar imaginando, isso vai contra os princípios do SOLID, pois não é nada interessante que uma classe implementa métodos que não é útil para ela.

Com o princípio de segregação de interface, é possível implementar somente o que importa para as nossas classes.
​

**Exemplo**


![farmacia](https://lh5.googleusercontent.com/g8HNT64eocXBJWdowsdcZmYqTGRKdyd5FfDc2mZ6iK_Ad33_I9vB09MERLEPbF4fTw2Cs82qOmUKeQRDX0nt0BDUxgcXVFd9nC-sHQ3UJiboNPRkYYI7C7o-Px5hz3TZCNwXdjAQ)
​


    Exemplos de Código

​
* Exemplo Boa Prática:

![oque fazer](https://community.revelo.com.br/content/images/size/w1000/2022/10/solid7.png)


* Permitindo isolar os comportamentos das aves de maneira correta:


* Exemplo de Má Prática:


![nao fazer](https://community.revelo.com.br/content/images/size/w1000/2022/10/solid6.png)


* Fica evidente como atribuímos comportamentos genéricos para todas as demais classes. A Classe Pinguim, por exemplo, acabou sendo forçada a ter o método “setAltitude”, situação que não deveria acontecer pois os pinguins não voam.