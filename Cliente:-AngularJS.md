## Creación de un controlador simple en AngularJS
* Se crea el controlador de la vista de tareas dentro de la carpeta public/js/controllers
```
var my_angular_app = angular.module('my_angular_app',[]);

my_angular_app.controller("home_controller", function($scope){
	var socket = io();
	$scope.title = "Lista de Tareas";
	$scope.taskList = [];
	$scope.newTask = "";
	
	socket.on("tasks_list", function(params){
		$scope.taskList = params;
		$scope.newTask = "";
		$scope.$apply();
	});
	socket.on("task_added", function(params){
		alert(params.message);
		socket.emit("get_tasks_list");
	});
	socket.on("task_updated", function(params){
		alert(params.message);
		socket.emit("get_tasks_list");
	});
	
	$scope.addTask = function()
	{
		socket.emit("add_task", {
			task : $scope.newTask,
			done : false
		});
	};
	socket.emit("get_tasks_list");
	
	$scope.taskStatusChanged = function(task)
	{
		socket.emit("update_task", task);
	};
});
```
## Creación de la vista
* Bajar [AngularJS](https://angularjs.org/) y guardar el archivo en la carpeta public/js/lib
* Actualizar el archivo `index.html` para que utilice AngularJS
```
<html>
	<head>
		<script src="js/lib/angular.min.js"></script>
		<script src="/socket.io/socket.io.js"></script>
		<script src="js/controllers/core.js"></script>
	</head>
	<body ng-app="my_angular_app">
		<div ng-controller="home_controller">
			<h1>{{title}}</h1>	
			<input type="text" ng_model="newTask"/>
			<button type="button" ng_click="addTask()">Agregar</button>
			<hr></hr>
			<ul ng-repeat="t in taskList">
				<li><input type="checkbox" ng-model="t.done" ng-change="taskStatusChanged(t)"/>{{t.task}}</li>
			</ul>
		</div>
	</body>
</html>
```
 