## Flujo de trabajo
Se utilizar Github Flow para la gestion de la ramas de los distintos repositorios que conforman el proyecto

#### Repositorios
  - Frontend: https://github.com/wilson1234567891962/Andes---ProyectoWeb
  - Backend: https://github.com/wilson1234567891962/ProyectoAndes-Backend

#### Ramas
- Main: Esta rama contiene toda las funcionalidades que progresivamene se van a desplegar
- Feature: Esta rama es una copia de main en donde se implementara una nueva funcionalidad o mejorar
  
#### Detalle de Github Flow
![githubflow](https://user-images.githubusercontent.com/32424414/229367540-29a80850-e871-4ed4-89a0-d88baaeec560.png)

#### Acuerdos
- Cada vez que se requiere una implementacion, se debe crear una nueva rama **feature** a partir de **main**
- Para integrar los cambios de **feature** al codigo principal, se debera crear un pull request
- Para que un pull request sea aprobado, debera ser revisado por otro integrante del equipo
- En caso haya errores en al integracion continua y despliege, el integrante que trabajo sobre la rama debera revisarlo


## Estrategia de versionamiento
#### Numeración
Cada nueva version tendra el foramto semantico MAJOR.MINOR.PATCH. Mayor detalle [aqui](https://semver.org/lang/es/)

#### Etiquetado de versiones
Se creara un tag en Github asosicado el ultimo commit que contenga los cambios integrados que formen parte de la nueva version de la aplicacion

#### Publicacion
Se publicara de forma periodica los cambios que se vayan integrando al proyecto para que los integrantes del equipo puedan verlo reflejado y se puede agregar funcionalidades debidamente implementadas sobre la rama principal de los repositorios 