# Bienvenidos al taller de NodeJS y AngularJS!

Esta wiki hace parte de la presentación del taller que encuentran en la sección de documentos. Aquí encontraran el código necesario para completar el taller así como la solución completa del mismo. 

## Creación de un proyecto NodeJS básico
Para crear un nuevo proyecto de Node, se utiliza la aplicación npm que nos permite administrar las dependencias y la creación de código.   
* Crear una carpeta para el proyecto. El nombre no debe tener mayúsculas    
* Abrir la consola e ir a la carpeta anteriormente creada    
* Inicializar la aplicación a través de npm    
   ```
   > npm init
   ```
Este comando va a crear el archivo `package.json` que contiene toda la información del proyecto. Los valores por defecto son adecuados para este ejercicio. Para ello, solo oprima enter en cada pregunta que le hagan.    
* Usar npm para instalar las dependencias.   
   ```
   > npm install express socket.io --save
   ```
Este comando va a crear el directorio `node_modules` que contiene todas las dependencias.   
* Crear toda la jerarquía de carpetas para el proyecto.   
   ```
   -my_page
   |_ my_modules
   |_ node_modules
   |_ public
     |_ js
       |_ controllers
       |_ lib
     |_views
   ```
* Crear el archivo `index.js`.   
   ```
   // Create express application
   var express = require('express');
   var app = express();
   
   // Serving static files (http://expressjs.com/starter/static-files.html)
   app.use(express.static(__dirname + '/public'));
   // Routing for express (http://expressjs.com/guide/routing.html)
   app.get('/', function(req, res) {
   	res.sendFile(__dirname + '/public/views/index.html');
   });
   
   // Start app and listen on port 3000 for connections
   var server = app.listen(3000, function () {
     var host = server.address().address;
     var port = server.address().port;

  console.log('Example app listening at http://%s:%s', host, port);
});
```
* Crear el archivo `index.html` dentro de la carpeta `views`   
```
<html>
	<head>
		
	</head>
	<body>
		Hola Mundo!
	</body>
</html>
```
* Iniciar el servidor   
```
> node index.js
```
### Manejo de datos: módulo database_connector.js
* Crear el modulo `database_connector.js`dentro de la carpeta `my_modules`  
```
// Object to save tasks. The key is the task name
var tasksList = {};

/**
 * Adds a new task to the tasks list 
 * @param {Object} newTask new task object
 * @param {Object} callback function to call when operation is finished
 */
var addTask = function(newTask, callback)
{
	console.log("adding task ");
	console.log(newTask);
	if(tasksList[newTask.task])
		callback(false);
	else
	{
		tasksList[newTask.task] = newTask;
		callback(true);
	}
};
/**
 * Updates a task in the tasks list 
 * @param {Object} taskToEdit task to be edited
 * @param {Object} callback function to call when operation is finished
 */
var updateTask = function(taskToEdit, callback)
{
	console.log("updating task ");
	console.log(taskToEdit);
	if(!tasksList[taskToEdit.task])
		callback(false);
	else
	{
		tasksList[taskToEdit.task].done = taskToEdit.done;
		callback(true);
	}
};

/**
 * Returns the tasks list 
 * @param {Object} callback function to call when operation is finished
 */
var getTasks = function(callback)
{
	callback(tasksList);
};

module.exports = {
	addTask : addTask,
	getTasks : getTasks,
	updateTask : updateTask,
};
```
* Agregar la dependencia del modulo creado dentro de `index.js`
```
//Add custom dependencies
var db_connector = require("./my_modules/database_connector.js");
```
### Comunicación: Manejo de WebSockets
* Agregar el código para usar WebSockets en `index.js`
```
// Creates io for sockets
var io = require('socket.io')(server);	//Binds socket to http server
io.on('connection', function(socket) {
	//console.log("Connected. Id: " + socket.id);
	
	socket.on("get_tasks_list", function(){
		db_connector.getTasks(function(tasks){
			socket.emit("tasks_list", tasks);	
		});
		
	});
	
	socket.on("add_task", function(task){
		db_connector.addTask(task, function(success){
			var message = "";
			if(success)
				message = "La tarea fue agregada";
			else
				message = "La tarea ya existe";
			socket.emit("task_added", {
				success : success,
				message : message
			});
		});
	});
	
	socket.on("update_task", function(task){
		db_connector.updateTask(task, function(success){
			var message = "";
			if(success)
				message = "La tarea se actualizo";
			else
				message = "La tarea no se actualizo";
			socket.emit("task_updated", {
				success : success,
				message : message
			});
		});
	});
});
```