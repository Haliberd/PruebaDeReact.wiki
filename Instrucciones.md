Para correr este prototipo es necesario tener instalado primero npm, mysql y mongoDB.
Existen distintos tutoriales para realizar estas acciones, sin embargo, se destaca la necesidad de "desbindear" mysql y mongodb de ser necesario (o sea, instalar dichas bases de datos en una maquina distinta a la que correrá el servidor de backend).

Dado a que no este repositorio no contiene las dependencias, es necesario utilizar la instrucción

**npm i**

dentro de la carpeta frontend y backend. Esta instrucción instalará las dependencias necesarias para el correcto funcionamiento.

En caso de que se este usando Windows para montar el servidor de backend, es necesario el usar primero la siguiente instrucción

**npm install --global windows-build-tools**

necesaria para hacer funcionar la librería bcrypt. En caso contrario, puede considerar el informar al equipo desarrollador para cambiar la librería bcrypt por su versión alternativa bcryptjs.

La carpeta database contiene un script de MySQL, es necesario correr este script para poder cargar la BD necesaria para este proyecto.

***

Para correr el servidor por parte de backend es necesario posicionarse en la carpeta backend y utilizar la siguiente instrucción

**npm run dev**

lo cual montará el backend en el puerto 5000.
Cabe destacar de que primero es necesario el cambiar la IP de los siguientes archivos, para que las conexiones se puedan realizar de forma correcta.
* database/db.js
* config/mongoDB.config.js



***


Para correr el servidor por parte de frontend es necesario el entrar en la carpeta frontend

**npm start**

lo cual montará el frontend en el puerto 3000.
Cabe destacar de que primero es necesario el cambiar la IP de los siguientes archivos, para que las conexiones se puedan realizar de forma correcta.* 
* /.env.local


