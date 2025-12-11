# MOD_6_GRUPAL_2

M6_AE2_ABPRO-Ejercicio grupal[Actividad Evaluada]

Ejercicio grupal
Contexto

Una empresa pequeña quiere organizar sus eventos internos (cumpleaños, juntas, convivencias, fechas clave) mediante una aplicación web donde cada empleado pueda consultar y registrar eventos. Ustedes han sido contratados como equipo para desarrollar una mini agenda compartida.
El objetivo del cliente es tener una herramienta sencilla, con interfaz básica, que funcione en navegador web, con un formulario para registrar eventos y una vista donde se desplieguen organizados por fecha.


Instrucciones

1. Creación del proyecto en equipo

Usen Spring Tool Suite (STS) para crear el proyecto con spring-boot-starter-web.

Dividan responsabilidades: configuración inicial, capa de servicios, controladores, vistas, pruebas.

Agreguen las dependencias necesarias para JSP o Thymeleaf, logging, pruebas y empaquetado en pom.xml.

2. Configuración base del proyecto

Establezcan los siguientes puntos en application.properties:

Ruta de vistas

Puerto personalizado

Configuración del log

Documenten qué propiedades agregaron y por qué.

3. Definición de modelo y beans

Creen una clase Evento con los campos: titulo, fecha, descripcion, responsable.

Marquen la clase como un Bean e identifiquen qué anotaciones están utilizando y su propósito.

4. Capa de servicio e inyección

Implementen una clase AgendaServiceImpl que gestione la lógica (almacenar, listar, buscar eventos).

Usen @Service para declarar la clase y @Autowired para inyectarla en el controlador.

El servicio debe contener una estructura tipo lista simulando una base de datos.

5. Controladores y peticiones

Creen un controlador que contenga al menos tres rutas:

Mostrar formulario (GET)

Recibir y validar el formulario (POST)

Mostrar eventos agrupados por día (GET)

Manejen correctamente los parámetros de las solicitudes y el paso de datos a la vista.

6. Diseño de vistas y lógica en JSP/Thymeleaf

Elaboren:

Un formulario para registrar eventos

Una vista para mostrar eventos agrupados

Utilicen JSTL o Thymeleaf con:

c:out o ${} para mostrar información

c:if y c:choose para validaciones

c:forEach para iterar eventos

Apliquen funciones útiles como formateo de fechas o manejo de cadenas si es necesario.

7. Pruebas unitarias

Implementen una clase de prueba con @SpringBootTest que valide:

Agregado de eventos

Recuperación de eventos por fecha

8. Empaquetado del proyecto

Ejecuten mvn package para generar un archivo WAR.

Asegúrense de que el empaquetado incluya todas las configuraciones necesarias para su despliegue.


Entrega

Archivo zip o enlace a Github con el código.
Duración: 1 jornada de clases.
Ejecución: Grupal.
