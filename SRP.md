# SRP

## Single Responsibility Principle
​

### Princípio da Responsabilidade Única
​

**Uma classe deve ter um, e somente um, motivo para mudar.**

​
Deve ter apenas um objetivo, ou seja, ela deve possuir apenas uma função ou funções similares.
Esse princípio não se aplica apenas a classes, mas também a métodos e funções.
​


![Exemplo - Show](https://lh5.googleusercontent.com/bnOKpj0r26LtSHptFQuRZ668LJy7phqB6n5EBwSp2dg-o2GZvOuV2Sh9RSG8pORJcdHcoHxEKNh5geDOMgnfq3cRNQY1OkO46f2hHRJZBEk8xBuOCrogVIoVXNWIKhqSX_X-Wtj4)

Em um show, as responsabilidades são compartilhadas com um objetivo, nesse caso, produzir música de qualidade.
​
O princípio da responsabilidade única é justamente esse, fazer com que uma única classe execute funções que tem haver com aquela classe.

    Exemplos de código

​

    Exemplo de boa prática:

![Boa Prática](https://community.revelo.com.br/content/images/size/w1000/2022/10/solid2.png)

    Cada classe tem uma única responsabilidade claramente definida.

​

    Exemplo de má prática:

![Má prática](https://community.revelo.com.br/content/images/size/w1000/2022/10/solid1.png)

* Aqui temos lógica de autenticação do usuário e lógica de validação de cargo misturados.  Vamos supor que ocorra um problema com o método “temCargo”, não só os usuários não vão conseguir realizar o login no sistema, mas todas as funções relacionadas a esse método deixarão de funcionar, assim como o método “usuarioValido”.