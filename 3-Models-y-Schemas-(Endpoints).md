# Models y Schemas - Endpoints
**1-** En la folder **models**, creamos un file **task.js**

**2-** Importamos schema y models desde mongoose para definir un esquema, y a partir de ese esquema definir un modelo de dato.

`import {Schema, model} from 'mongoose'`


`const taskSchema = new Schema({`
  `title: {`
    `type: String,`
    `required: true`
  `},`
  `content: {`
    `type: String,`
    `required: true`
  `},`
  `author: {`
    `type: String,`
    `required: true`
  `}`
`})`

`export default model('Task', taskSchema);`

**3-** Para crear el endpoint, vamos a **graphql.schema** para primero definir el **schema/type** que van a manipular nuestros endpoints. Dentro de query también vamos a poder consultar por una lista de task

`type Query{`
  `greet: String!`
  `task: [Task!] `
`}`

`type Mutation {`
  `createTask(title: String!, content: String, author: String!): Task `
  `removeTask(_id: ID!): String!`
`}`

`type Task {`
  `_id: ID! `
  `title: String! `
  `content: String`
  `author: String! `
`}`

**4-** En **resolvers/Query.js** vamos a agregar una consulta para ver nuestras **Task**, y para ello necesitamos ver nuestra estructura de la base de datos, entonces usamos los **models** que acabamos de crear. Importamos el model de **task**.

`import Task from '../../models/Task'`

`const Query = {`
  `task: async () => {`
    `return await Task.find()`
  `}`
`}`

`export default Query;`


**5-** En **resolvers/Mutations.js** creamos el endpoint que nos permita crear una nueva **Task ** (exportar mutations en el **resolvers/index.js**)

`import Task from '../../models/Task'`

`const Mutation = {`
  `createTask: async (_, {title, content, author}) => { `
    `const newTask = new Task({title, content, author});`
    `return await newTask.save()`
  `}`
`};`

**6-** Ejecutar la Query y Mutation en el servidor

`mutation { createTask(title:'first title', content: 'firts content', author: 'silvana') {`
`_id`
`title`
`content`
`author`
`}} `
