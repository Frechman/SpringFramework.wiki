### Введение в Spring Framework.

Spring Framework - один из популярных и широко используемых Java EE фрейморков. С помощью Spring можно создавать различного рода приложения (web, desktop, console и др.). 

Spring Framework это не один какой-то конкретный фреймворк, это платформа, с огромной функциональностью, состоящая из множества модулей. 

![Spring Framework Modules](https://docs.spring.io/spring/docs/4.0.x/spring-framework-reference/html/images/spring-overview.png)

Spring характеризуют как "lightweight" фреймворк, подразумевая, что необходимо написать минимальный объем кода для создания приложения.

Spring Framework построен на основе концепций: **Inversion of Control (IoC)** либо **Dependency Injection (DI)** и **Aspect Oriented Programming (AOP)**.

### IoC
Spring Framework основан на принципе _инверсии управления_ (Inversion of Control). **IoC** также известен как _внедрение зависимостей_ (Dependency Injection).

Для понимания, что такое IoC, DI и какие различия между ними приведу несколько статей на хабре:
 [раз]( https://habr.com/ru/post/131993/), [два](https://habr.com/ru/post/321344/)

Реализация **DI** в Spring основана на двух ключевых концепциях Java - компонентах JavaBean и интерфейсах.