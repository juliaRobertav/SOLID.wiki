DIP

Dependency Inversion Principle

Dependa de abstrações e não de implementações
​
​

“Módulos de alto nível não devem depender de módulos de baixo nível. Ambos devem depender da abstração.”
​

“Abstrações não devem depender de detalhes. Os detalhes devem depender das abstrações.”
​

A ideia é que isolemos nossa classe atrás de um limite formado pelas abstrações que dela dependem. Se os detalhes por trás dessas abstrações mudarem, nossa classe ainda continuará segura. Isso ajuda a manter o acoplamento baixo, além de tornar nosso projeto mais fácil de ser alterado, permitindo testar coisas isoladamente.


**Exemplo**

![casa](https://lh5.googleusercontent.com/Ii6PaO2List-tpCcEumTskL-RYglFWQ_gUb-MTAZUnxZ_ivkMu3RIgOeiBhsjLRj47rvLz8y-1UYp3wLhPdY0YQNOKDtbPnvXxQWSmQWo6i2XrGRXNTQ1rcHtgJ7GKTTA6EEoXJH)


    Exemplos de código

​
* Exemplo Má Prática:


![nao fazer](https://community.revelo.com.br/content/images/size/w1000/2022/10/solid8.png)



* A classe Carro depende da classe Engine
* O código irá funcionar, mas e se quisermos adicionar outro tipo de motor, digamos um motor a diesel? Isso exigirá a refatoração da classe Carro


* Exemplo Boa Prática:


![fazer](https://community.revelo.com.br/content/images/size/w1000/2022/10/solid9.png)


![fazer](https://community.revelo.com.br/content/images/2022/10/solid10.png)


* Agora podemos conectar qualquer tipo de Engine que implemente a interface Engine à classe carro