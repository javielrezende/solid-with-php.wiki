### Coesão
Uma classe coesa é aquela que implementa somente o que faz sentido para o seu domínio.

### Encapsulamento
Saber que não se trata apenas de usar atributos privados com seus getters e setters. Um codigo encapsulado utiliza interfaces para expôr funcionalidades sem expor o seu funcionamento interno.

### Acoplamento
Utilizar mais interfaces e sem fazer que classes dependam de outras classes concretas. Isso diminui drastimamente um acoplamento.

# SOLID

S -> Single Responsibility Principle
O -> Open Closed Principle
L -> Liskov Substitution Principle
I -> Interface Segregation Principle
D -> Dependency Inversion Principle

## Single Responsibility Principle
Só porque tu pode não significa que tu deva fazer!
Uma classe deve ser responsável por apenas uma coisa. Deve ser alterada apenas quando essa sua única responsabilidade precisar ser alterada.

## Open Closed Principle
Entidade de software devem estar abertas para expansão mas fechadas para modificações.

## Liskov Substitution Principle
A qualquer momento, deve poder ser substituida uma classe base por uma derivada sua, sem que nada seja quebrado. Se a classe B extende da A o tipo, a implementação, o retorno, devem ser respeitados. O tipo já é verificado pelas idea's. Porém a implementação deve ser analisada no codigo, ou seja, se um método retorna uma url válida, por mais que seja apenas uma string, o método que sobreescreve deve respeitar o princípio, retornar também uma url válida, e não apenas uma string.

## Interface Segregation Principle
Uma classe não deve ser obrigada a implementar métodos que não utilizará.
Uma classe deve implementar uma interface e utilizar todos os seus métodos. Caso algum método não seja necessário a sua implementação, deverá ser colocada em outra interface.

## Dependency Inversion Principle
Abstrações não devem depender de implementações. Implementações devem depender de abstrações.
Classes concretas DEVEM depender de classes ABSTRATAS e INTERFACES. Mas não o inverso.