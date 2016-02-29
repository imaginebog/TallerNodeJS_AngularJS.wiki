**Bienvenidos al taller de NodeJS y AngularJS!**

Esta wiki hace parte de la presentación del taller que encuentran en la sección de documentos. Aquí encontraran el código necesario para completar el taller así como la solución completa del mismo. 

## Creación del proyecto NodeJS
Para crear un nuevo proyecto de Node, se utiliza la aplicación npm que nos permite administrar las dependencias y la creación de código.   
1. Crear una carpeta para el proyecto. El nombre no debe tener mayúsculas    
2. Abrir la consola e ir a la carpeta anteriormente creada    
3. Inicializar la aplicación a través de npm    
```
> npm init
```
Este comando va a crear el archivo `package.json` que contiene toda la información del proyecto. Los valores por defecto son adecuados para este ejercicio. Para ello, solo oprima enter en cada pregunta que le hagan.    
4. Usar npm para instalar las dependencias.   
```
> npm install express socket.io --save
```
Este comando va a crear el directorio `node_modules` que contiene todas las dependencias.   
5. Crear toda la jerarquía de carpetas para el proyecto.   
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
6. Crear el archivo `index.js`.   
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
7. Crear el archivo `index.html` dentro de la carpeta `views`
```
<html>
	<head>
		
	</head>
	<body>
		Hola Mundo!
	</body>
</html>
```
8. Iniciar el servidor
```
> node index.js
```
