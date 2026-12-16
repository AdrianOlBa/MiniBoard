

https://github.com/user-attachments/assets/c614d523-826e-4db3-9b6c-180057d69155

# MiniBoard

MiniBoard es una aplicación web tipo Kanban para gestionar tareas, proyectos y trabajo colaborativo en tiempo real.
Este proyecto es una version ajustada del proyecto de fin de curso de DAW.

## Descripción general

MiniBoard está pensado para escenarios donde varios usuarios necesitan colaborar en la misma planificación visual. En lugar de usar un único listado de tareas, el sistema ofrece una vista tipo tablero con columnas y tarjetas, muy similar a herramientas de gestión ágil.

Cada tablero puede representar un proyecto o un espacio de trabajo concreto, y dentro de él los usuarios pueden:

- crear columnas con distintos estados.
- añadir tarjetas con contenido, títulos y color.
- editar tarjetas y columnas.
- mover tarjetas entre columnas.
- reordenar columnas y elementos.
- invitar a otros usuarios.
- controlar permisos según el rol del usuario.
- actualizar los cambios en tiempo real.

## Objetivo del proyecto

El objetivo principal de MiniBoard es ofrecer una solución ligera y funcional para gestionar tareas colaborativas. Y aplicar conceptos de desarrollo web:

- separación de codigo por modulos segun su funcion.
- autenticación con JWT.
- comunicación en tiempo real con WebSockets.
- persistencia de datos con PostgreSQL.
- gestión de permisos por usuario.
- Aislamiento basico en el desarrollo (docker para la DB).

## Stack tecnológico

### Frontend
- HTML5
- CSS3
- Bootstrap 5
- JavaScript ES Modules
- SortableJS para drag-and-drop
- Socket.IO client para comunacion en tiempo real.

### Backend
- Node.js
- Express
- Socket.IO
- Sequelize como modelo de datos.
- JWT (JSON Web Tokens) para autenticacion.
- PostgreSQL en contenedor
- API en contenedor separado

### Frontend
El cliente web se estructura en módulos para separar claramente la vista de los controladores y modelos. La app inicia determinando si el usuario tiene sesión activa y, según esa condición, renderiza la pantalla de login o la home del usuario.

La lógica del frontend se divide en:

- view: componentes visuales y renderizado DOM
- controller: manejo de eventos y coordinación de acciones
- model: llamadas a la API y comunicación con sockets
- utilities: apoyo para cookies, autenticación y utilidades generales

### Backend
El backend está construido con Express y expone una API REST para gestionar usuarios, tableros, invitaciones y permisos. Además, utiliza Socket.IO para sincronizar cambios en tiempo real entre clientes conectados al mismo tablero.

Esto permite que una acción como mover una tarjeta o editar un título se refleje inmediatamente para todos los usuarios del mismo proyecto.


## Funcionalidades principales

### Registro e inicio de sesión
El usuario puede crear una cuenta y luego iniciar sesión usando correo y contraseña. El backend valida las credenciales y genera un token JWT si la autenticación es correcta.


https://github.com/user-attachments/assets/65456df9-8d81-4080-9112-1a2d75ca9440



https://github.com/user-attachments/assets/45eccbf5-167b-4db3-aa80-e547829d90bf


### Home de tableros
La home principal muestra los tableros disponibles para el usuario. Desde aquí se puede:

- crear un tablero nuevo,
- abrir un tablero existente,
- marcar tableros como favoritos,
- eliminar tableros,
- consultar invitaciones pendientes.


https://github.com/user-attachments/assets/c019e2d5-0083-4cab-8a46-31273a6f60a5


### Gestión de columnas
Dentro del tablero, el usuario puede:

- crear nuevas columnas,
- eliminar columnas,
- cambiar el título de una columna,
- reorganizar el orden de las columnas.

### Gestión de tarjetas
Las tarjetas representan las tareas. Se pueden:

- crear nuevas tarjetas,
- editar su contenido,
- cambiar su título,
- cambiar su color,
- moverlas entre columnas,
- eliminar tarjetas,
- reordenarlas dentro de una columna.





https://github.com/user-attachments/assets/5ff2a8ba-ceac-4452-a09b-abcd55ffa919



https://github.com/user-attachments/assets/778d3d6a-7142-4a8c-b36a-fbecfd0db371







### Invitaciones y colaboración
Los usuarios pueden invitar a otros miembros a un tablero. La invitación se gestiona desde la aplicación y puede aceptarse o rechazarse. Esto permite crear un entorno colaborativo con varios participantes.






https://github.com/user-attachments/assets/120916c8-1b55-49bf-8e83-45247fda781c


https://github.com/user-attachments/assets/6dec600f-63d4-4806-8ab5-a024ace3c597


https://github.com/user-attachments/assets/38435488-14b8-4047-a9eb-d94783a8c9bb



https://github.com/user-attachments/assets/fef0ac31-0cf7-4eb7-8441-d125d8d86df5



https://github.com/user-attachments/assets/03b15a08-f86d-4929-9d4f-4d401a701917



https://github.com/user-attachments/assets/6d1750a9-2eed-4d4a-8b8f-fd1352218dee



### Vista colaborativa en tiempo real
Los cambios en el tablero se reflejan inmediatamente en todos los clientes conectados. Si un usuario cambia el contenido de un tablero, otros usuarios pueden verlo sin tener que refrescar la pantalla.
