# MongoDB Settings
**1-** Descargar e Instalar [MongoDB](https://www.mongodb.com/try/download/community) 
**2-** En la terminal corremos el comando `mongod `
**3-** En el caso de que nos muestre un mensaje de que no se reconoce el comando:
* Configurar la variable de entorno, para ello dentro de los archivos de programa buscamos la folder de **mongoDB** y copiamos el path` C:\Program Files\MongoDB\Server\4.2\bin` Para agregarlo a las variables de entorno en la configuración del sistema
* Crear una carpeta llamada **data **dentro del disco C y otra carpeta dentro de data llamada **db**
**4-** Para iniciar y correr el servicio ejecutamos **mongo start** y **mongod**

# DB connection
**1-** En el file **database.js** creamos la conexión a la base de datos

`import mongoose from 'mongoose'`

`mongoose.connect("mongodb://localhost/graphqlreactdb", { `
  `useNewUrlParser: true, `
  `useUnifiedTopology: true `
`})`
  `.then(() => console.log("database is connected"))`
  `.catch(err => console.log(err))`

**2-** Para que la la base de datos se conecte cuando iniciamos el servidor, en el file **index.js** importamos nuestra conexión
import'./database'


