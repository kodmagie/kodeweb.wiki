# Herramientas a usar

* Frontend
    * AngularJS
        * Instalación
        * Requisitos
        * Link
            * Web
            * Documentación
    * Jasmine/PhantomJS/karma
        * Instalación
        * Requisitos
        * Link
            * Web
            * Documentación
    * Require
        * Instalación
        * Requisitos
        * Link
            * Web
            * Documentación
    * Browserify
        * Instalación
        * Requisitos
        * Link
            * Web
            * Documentación
* Backend
    * MariaDB/MySQL
        * Instalación
        * Requisitos
        * Link
            * Web
            * Documentación
    * NodeJS
        * Instalación
        * Requisitos
        * Link
            * Web
            * Documentación
    * Sequelize
        * Instalación
        * Requisitos
        * Link
            * Web
            * Documentación
    * Handlebars
        * Instalación http://handlebarsjs.com/installation.html
        * Link
            * Web http://handlebarsjs.com/
            * Documentación: Esta documentación la podemos encontrar en la web, no es un funcionamiento muy            complicado, por lo que su uso es teoricamente sencillo

# Metdologías

La metodología a aplicar en el desarrollo será TDD (Test-Driven Development), no se deberá desarrollar nada sin haber empzado a desarrollar los test.

Pasos a seguir:

* Desarrollamos el Test
* Cuando falla, desarrollamos el código necesario para que el test pase
* Cuando el test pasa se refactorizara el código necesario y limpiamos todo lo que se haya ensuciado
* Volvemos a empezar el ciclo

A nivel de framework usaremos una metodología MVC (Modelo - Vista - Controlador), en el frontend tendremos que tener en cuenta las llamadas ASYNC, para que un mismo componente no realice varias llamadas al mismo endpoint.