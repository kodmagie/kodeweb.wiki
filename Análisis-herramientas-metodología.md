# Herramientas a usar

* Frontend
    * Bower
    * AngularJS
    * Jasmine/PhantomJS/karma
    * Require
* Backend
    * NodeJS
    * Sequelize
    * Handlebars

# Metdologías

La metodología a aplicar en el desarrollo será TDD (Test-Driven Development), no se deberá desarrollar nada sin haber empzado a desarrollar los test.

Pasos a seguir:

* Desarrollamos el Test
* Cuando falla, desarrollamos el código necesario para que el test pase
* Cuando el test pasa se refactorizara el código necesario y limpiamos todo lo que se haya ensuciado
* Volvemos a empezar el ciclo

A nivel de framework usaremos una metodología MVC (Modelo - Vista - Controlador), en el frontend tendremos que tener en cuenta las llamadas ASYNC, para que un mismo componente no realice varias llamadas al mismo endpoint.