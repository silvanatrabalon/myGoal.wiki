# Project Settings and first execution 
**1-** Creamos una folder **myproject**, y dentro una folder **backend**

**2-** En la carpeta **backend** corremos en la terminal ` npm init -y ` 

_Crea archivo package.json que nos va servir para definir los módulos que vamos a utilizar en el proyecto, módulos de producción, que son los paquetes de npm, necesarios para que nuestra app funcione, módulos de desarrollo, son eso literalmente, los que necesitamos usar durante el desarrollo._

**3-** Ejecutamos en la terminal `npm i graphql-yoga mongoose` 

_//Nos va a permitir crear un servidor graphql y conectarnos a mongoDB_

**4-** Ejecutamos en la terminal` npm i @babel/cli @babel/core @babel/node @babel/preset-env nodemon -D`

_**babel** nos permite utilizar código moderno de javascript y luego convertir ese código a uno que sea soportado por el entorno en donde voy a ejecutarlo. **babel cli** permite ejecutar comandos de babel desde consola. **babel core** es en sí el módulo babel principal. **babel node** para interpretar código de node usando babel.** babel preset-env** nos brinda las últimas características de JS. **nodemon** reinicia/refresca el servidor cada vez que se guarda un cambio en el código. **- D** es para las dependencias de desarrollo_

**5-** Creamos la folder **src** y dentro el archivo **index.js** 

_// Es el encargado de arrancar el servidor_

**6-** Editamos el **package.json**, y definimos un script **dev** para ejecutar el proyecto con **nodemon** desde **src/index.js**
Además agregamos la configuración para que se ejecute con **babel** y no con node, por si quisiéramos usar código moderno de JS que haya que convertir luego. A partir de ahora podemos ejecutar el proyecto con el comando: `npm run dev`

` "scripts": {`
    `"dev": "nodemon src/index.js --exec babel-node"`
  `}`

_Ejecutar si quieres `npm run dev` con un **console.log('hello word')** en **index.js** y guardar para ver en consola cómo se refresca automáticamente._

**7-** Para agregar nuestra configuración de babel, crear un archivo **.babelrc** en donde le decimos que el código que debe interpretar es el relacionado con javascript.

`{`
  `"presets": [`
    `["@babel/env"]`
  `]`
`}`

**8-** Crear files en **SRC folder**
* **server.js** encargado de tener la configuración de graphQL-yoga
* **database.js** donde definimos la  conexión con la base de datos
* **folder models**, donde definimos los modelos de los datos que vamos a estar guardando en mongoBD

**9- **En **server.js** es en donde vamos a crear nuestra instancia para el server de graphql. 
Importar el módulo que nos permite crear un server en graphql y lo instanciamos definiendo en donde queremos guardar nuestros archivos con las type definitions y resolvers, guardamos la instanciación en una constante que vamos a exportar para que nuestro server pueda ser usado fuera del file.

`import {GraphQLServer} from 'graphql-yoga'`

`export const server = new GraphQLServer({`

`}) `

**10-** En la folder de **graphql**
Creamos el file **schema.graphql** que contendrá nuestro **typeDefinitions**, type **Query **y type **Mutations**.
Y creamos una folder **resolvers**, con los files** Query.js** y **Mutations.js** y un **index.js** para unir ambos.

**11-** Una vez que tenemos la estructura en donde van a estar los files de nuestra graphQL API, podemos importarlas desde el file **server.js**
 Para importar el schema de graphql dentro de nuestra instancia, podemos utilizar el módulo **PATH** de node, que nos brinda las rutas absolutas con la variable **__dirname** (dirección actual en donde está nuestro proyecto) y además nos brinda un método **join** que nos permite unir esa ruta absoluta con la folder de nuestro proyecto que queremos importar.
Importamos entonces a la propiedad los **typeDefs** en nuestro nuevo server que acabamos de instanciar, desde la carpeta de **graphql**, el archivo que contiene el esquema de nuestra API.
Importamos los **resolvers** para la propiedad del server del mismo nombre.

`import {GraphQLServer} from 'graphql-yoga'
import path from 'path'
import resolvers from './graphql/resolvers'`

`export const server = new GraphQLServer({
  typeDefs: path.join(__dirname, 'graphql/schema.graphql'),
  resolvers 
}) `

**12-** En **index.js**
Importamos la instancia del server. Ejecutamos el método **start** definiendo el puerto que vamos a utilizar

`import {server} from './server'`
`import'./database'`
`server.start({port: 3200}, (port) => {`
  `console.log('Server on port', port.port)`
`})`

**13-** En **schema.graphql** definimos el tipo de dato que devuelve **Query**, que es **greet**, de tipo **String**.
`type Query {greet: String!}`

_Es posible que VSCode no reconozca la sintaxis, para resaltar podemos instalar este [plugin](https://marketplace.visualstudio.com/items?itemName=Prisma.vscode-graphql)_

**14-** Creamos una query en la forlder **resolvers**:

`const export default Query = {greet(){ return 'Hello' }}`
_Cuando el cliente consulte greet(), nuestra api le responderá con nuestra query._

**15-** Importamos nuestra **Query.js** en el **resolvers/index.js** para que cuando el server importe nuestro **schema.graphql** (primero el **resolver/index.js**) encuentre qué importar y pueda funcionar.

`import Query from './Query'`
`export default {`
  `Query`
`}`

**16-** Vamos al navegador, visitamos el **localhost:3100** y podemos ejecutar nuestra query y ver nuestro server en node.js ejecutando la API de graphQL por primera vez
`query {greet}`