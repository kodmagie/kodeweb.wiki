# Análisis del servidor

El frontend se comunicará con backend, por JSON y Sockets en algún que otro caso.

Intentaremos unsar Elasticache de Amazon para mantener datos de usuarios a nivel de servidor, para que las llamadas sean mas personalizadas según las interactuaciónes que ha realizado el usuario.

Usaremos una base de dato MySQL y el ORM sequelize.

Un problema encontrado en Sequeliza es la dificultad de la creación de tablas y de las migraciones.

Verificar si se tendrá que potenciar este sistemas para que sea robusto y fiable, ademas de facilitar su usabilidad.