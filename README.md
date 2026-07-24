# SmartTask Hito 1

SmartTask Hito 1 es un proyecto Java orientado al modelado de dominio puro y pruebas unitarias.

El objetivo es gestionar tareas utilizando una arquitectura limpia, separando la lógica de negocio de cualquier tecnología externa como bases de datos, frameworks o interfaces web.

## Arquitectura

El proyecto utiliza un enfoque de dominio puro inspirado en Clean Architecture y Ports & Adapters.

La lógica principal se encuentra en:

```text
src/main/java/cl/smarttask/domain

domain
├── model
├── service
├── repository
└── exception

Model
Contiene las entidades del dominio:
Task
NormalTask
UrgentTask
Priority

Service
Contiene la lógica de negocio:
TaskService

Repository
Define el puerto de persistencia:
TaskRepository
El dominio depende de esta interfaz y no de una base de datos concreta.

Exception
Contiene excepciones de negocio:
TaskNotFoundException
DuplicateTaskException
InvalidTaskException


Testing
Las pruebas unitarias utilizan:
JUnit 5
Mockito
JaCoCo
Los tests siguen el patrón AAA:
Arrange
Act
Assert

ejecucion de pruebas:
mvn clean test

reporte:
mvn jacoco:report

--------------------------------
# Maven
target/

# Java
*.class

# VS Code
.vscode/

# Logs
*.log

# Sistema operativo
.DS_Store
Thumbs.db
---------------------------------