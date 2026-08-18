# GourmetGo

Plataforma digital para la gestión de reservas y órdenes anticipadas en restaurantes.

##  Descripción

GourmetGo es un sistema diseñado para facilitar la interacción entre clientes,
restaurantes y administradores.

La plataforma permite a los clientes buscar restaurantes, consultar menús,
realizar reservas, crear órdenes anticipadas y consultar el estado de sus pagos.

Los propietarios pueden administrar sus restaurantes, menús, reservas y órdenes,
mientras que los administradores supervisan las operaciones generales del sistema.

## Funcionalidades

### Clientes

- Registro y autenticación de usuarios.
- Búsqueda y consulta de restaurantes.
- Consulta de menús.
- Creación y gestión de reservas.
- Creación de órdenes anticipadas.
- Consulta del estado de pagos.
- Publicación de reseñas.
- Consulta del historial de actividades.

### Propietarios de restaurantes

- Gestión de información del restaurante.
- Gestión de menús.
- Gestión de reservas.
- Gestión de órdenes.
- Actualización del estado de las órdenes.
- Moderación de reseñas.

### Administradores

- Supervisión general de la plataforma.
- Gestión y supervisión de restaurantes.
- Supervisión de reservas y órdenes.
- Gestión de pagos.
- Moderación de contenido.

## Arquitectura

El sistema utiliza una arquitectura en tres capas:

### Presentation Layer

Se encarga de recibir las solicitudes HTTP mediante los Controllers
y devolver las respuestas en formato JSON.

### Business Logic Layer

Contiene los Services responsables de:

- Reglas de negocio.
- Validaciones.
- Gestión de estados.
- Procesamiento de reservas y órdenes.
- Auditoría y trazabilidad.

### Data Access Layer

Contiene los Repositories encargados de la comunicación con la base de datos
mediante Entity Framework Core.

## API Backend

La API REST funciona como el núcleo central de GourmetGo.

Las aplicaciones Web y Desktop consumen los servicios de la API mediante
comunicación HTTP/JSON.

La API centraliza:

- Usuarios
- Restaurantes
- Reservas
- Órdenes
- Pagos
- Reseñas
- Notificaciones
- Auditoría

Esto permite mantener las reglas de negocio centralizadas y evitar
duplicación de lógica entre las aplicaciones cliente.

## Aplicaciones

### Web

Aplicación orientada principalmente a los clientes para interactuar con
los restaurantes y gestionar sus reservas y órdenes.

### Desktop

Aplicación orientada a propietarios de restaurantes y administradores
para realizar tareas de gestión y supervisión.

## Tecnologías

- C#
- ASP.NET Core
- .NET 8
- ASP.NET Core Web API
- Entity Framework Core
- SQL Server
- Blazor / ASP.NET Core
- .NET WinForms
- HTTP / JSON
- Arquitectura en tres capas

## Base de Datos

El sistema utiliza SQL Server como motor de base de datos y Entity Framework
Core como ORM.

La base de datos almacena información relacionada con:

- Usuarios
- Restaurantes
- Menús
- Reservas
- Órdenes
- Pagos
- Reseñas
- Notificaciones
- Auditoría

## Seguridad

El sistema contempla autenticación y autorización basada en roles para
diferenciar los permisos de:

- Cliente
- Propietario
- Administrador

Los endpoints protegidos deben validar la autenticación y los permisos
correspondientes.

## Gestión de Reservas

El sistema valida la disponibilidad antes de crear una reserva.

El flujo general es:

1. El cliente selecciona restaurante, fecha y hora.
2. El sistema valida la disponibilidad.
3. Se crea la reserva.
4. Se registra la operación.
5. El cliente recibe la confirmación.

## Gestión de Órdenes

Los clientes pueden realizar órdenes anticipadas desde el menú del restaurante.

Las órdenes manejan diferentes estados durante su ciclo de vida:

- Aceptada
- En preparación
- Lista
- Entregada

Los cambios de estado son registrados y notificados al cliente.

## Pagos

La versión actual utiliza un sistema de pago lógico.

Esto significa que registra y valida el estado del pago asociado a una orden,
pero no incluye una integración con una pasarela de pago externa.

## Notificaciones y Auditoría

El sistema registra acciones importantes para garantizar la trazabilidad
de las operaciones.

También contempla notificaciones internas para eventos como:

- Confirmaciones.
- Cancelaciones.
- Cambios de estado.
- Errores.

## Decisiones Arquitectónicas

Una de las principales decisiones fue centralizar la lógica de negocio en
la API REST.

Esto permite:

- Evitar duplicación de reglas.
- Facilitar el mantenimiento.
- Mejorar la escalabilidad.
- Permitir diferentes aplicaciones cliente.
- Facilitar futuras integraciones.

La arquitectura también permite incorporar en el futuro nuevas interfaces,
como una aplicación móvil o pasarelas de pago externas.


## Objetivo

Crear una plataforma organizada y escalable para gestionar las operaciones
principales de restaurantes, centralizando las reglas de negocio y
permitiendo el acceso mediante diferentes aplicaciones cliente.

## Proyecto académico

Proyecto desarrollado como parte de la asignatura **Programación II**.

### Equipo

- Yailyn Santana — App Web
- Perla Matos — App Desktop
