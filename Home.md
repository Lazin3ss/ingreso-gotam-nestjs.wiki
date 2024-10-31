Bienvenido a la documentación del sistema de gestión de empleados.

# Base de Datos

La base de datos se maneja mediante SQLite y Sequelize (en NestJS). En el proyecto, al iniciar el backend, se creará un archivo llamado "database.db", con la cual NestJS se comunicará mediante modelos provistos por Sequelize. Es posible migrar a otra base de datos de manera muy sencilla cambiando el dialecto y las opciones de inicialización.

Diagrama Entidad-Relación de la base de datos:

![](https://github.com/Lazin3ss/ingreso-gotam-nestjs/blob/main/docs/diagamaer.png)
