# Wiki de UTN App - Gestor de Documentos con Firebase

¡Bienvenido a la wiki de la aplicación **UTN App - Gestor de Documentos con Firebase**! Esta wiki está diseñada para proporcionar documentación detallada y guías paso a paso para configurar, utilizar y contribuir a nuestra aplicación. 

## ¿Qué es UTN App?

**UTN App - Gestor de Documentos con Firebase** es una aplicación web desarrollada para simplificar la gestión de documentos de aspirantes a la Tecnicatura Universitaria en Programación en la UTN de San Rafael. Facilita el proceso de carga, revisión y seguimiento de la documentación requerida para la admisión.

## Contenido de la Wiki

Esta wiki se divide en secciones que te ayudarán a comprender y trabajar con UTN App:

1. [**Configuración del Entorno**](https://github.com/CodeSystem2022/UTN-app-firebase-gestor-documentos/wiki/Configuraci%C3%B3n-del-Entorno): Guía paso a paso para preparar tu entorno de desarrollo.
2. [**Guía de Usuario**](https://github.com/CodeSystem2022/UTN-app-firebase-gestor-documentos/wiki/Gu%C3%ADa-de-Usuario): Instrucciones detalladas sobre cómo utilizar la aplicación como aspirante o super usuario.
3. [**Contribución**](https://github.com/CodeSystem2022/UTN-app-firebase-gestor-documentos/wiki/Contribuci%C3%B3n): Información para colaboradores que deseen mejorar o expandir la aplicación.
4. [**Preguntas Frecuentes**](https://github.com/CodeSystem2022/UTN-app-firebase-gestor-documentos/wiki/Preguntas-Frecuentes): Respuestas a preguntas comunes sobre UTN App.
5. [**Recursos Adicionales**](https://github.com/CodeSystem2022/UTN-app-firebase-gestor-documentos/wiki/Recursos-Adicionales): Enlaces y referencias útiles para el desarrollo y la gestión de proyectos similares.

# Desarrollo de UTN App - Pasos a Seguir

## Paso 1: Coordinación y Planificación

El viaje de desarrollo de la UTN App comenzó con la coordinación de nuestro equipo y la planificación del proyecto. Estas son algunas de las actividades clave que realizamos:

- **[Búsqueda de la Necesidad](#necesidad):** Identificamos la necesidad de la UTN de San Rafael de simplificar la gestión de documentos para los aspirantes a la Tecnicatura Universitaria en Programación.

- **[Definición del Equipo](#equipo):** Formamos un equipo comprometido con la visión del proyecto, compuesto por dos compañeros.

- **[Investigación Inicial](#investigacion):** Realizamos investigaciones iniciales para comprender las necesidades de los aspirantes y los requisitos específicos de la UTN.

- **[Establecimiento de Objetivos](#objetivos):** Definimos nuestros objetivos y metas para el proyecto, con un enfoque en la creación de un sistema eficiente de gestión de documentos.

## Paso 2: Acuerdos y Documento Funcional

Una vez que tuvimos una comprensión clara de nuestros objetivos, procedimos a formalizar acuerdos y crear un documento funcional que sentó las bases del proyecto:

- **[Acuerdos de Colaboración](#colaboracion):** Establecimos acuerdos formales de colaboración con la UTN de San Rafael para garantizar una colaboración efectiva y asegurar el acceso a los recursos necesarios.

- **[Brief Inicial](#brief):** Elaboramos un brief inicial que describía el propósito y los objetivos de la aplicación, proporcionando una visión clara del proyecto a la UTN.

- **[Documento Funcional](#documento):** Desarrollamos un documento funcional detallado que describía exhaustivamente las características, los flujos de trabajo y los requisitos técnicos de la aplicación, asegurando que estuviera alineada con las necesidades de la UTN.

## Paso 3: Diseño y Desarrollo

Con la planificación en su lugar, avanzamos en el diseño y desarrollo de la UTN App:

- **[Diseño de Interfaz de Usuario](#diseno):** Nuestro equipo de diseño trabajó arduamente en la creación de una interfaz de usuario atractiva y de fácil uso, tanto para aspirantes como para super usuarios.

- **[Desarrollo de la Aplicación](#desarrollo):** Nuestro equipo de desarrollo utilizó tecnologías como Node.js, HTML, CSS y Firebase para construir la aplicación desde cero, asegurando su rendimiento y seguridad.

## Paso 4: Pruebas y Refinamiento

Antes del lanzamiento, realizamos pruebas exhaustivas y refinamos la aplicación para garantizar su calidad y usabilidad:

- **[Pruebas de Usabilidad](#usabilidad):** Reclutamos a usuarios reales para probar la aplicación y recopilar valiosos comentarios que nos permitieron realizar mejoras.

- **[Corrección de Errores](#errores):** Abordamos cualquier error o problema que surgió durante las pruebas, garantizando un funcionamiento sin problemas.

## Paso 5: Lanzamiento y Mantenimiento

Finalmente, llegamos al lanzamiento de la UTN App:

- **[Implementación](#implementacion):** Implementamos la aplicación en un entorno de producción, asegurando su disponibilidad para los usuarios.

- **[Capacitación y Soporte](#capacitacion):** Proporcionamos capacitación a los super usuarios de la UTN de San Rafael y ofrecemos soporte continuo para garantizar su éxito continuo.

Este proceso de desarrollo nos llevó desde la idea inicial hasta la creación de una herramienta útil y eficiente para la gestión de documentos de aspirantes. Continuamos mejorando UTN App y te invitamos a unirte a nosotros en este emocionante viaje.

# Estructura del Proyecto

## Frontend:
1. Utiliza [React](https://reactjs.org/), un framework de frontend, para crear la interfaz de usuario.
2. Implementa rutas de navegación para permitir a los usuarios moverse por la aplicación de manera eficiente.
3. Utiliza HTML, CSS y JavaScript para desarrollar componentes interactivos y una interfaz atractiva.
4. Implementa la [autenticación de usuarios](#autenticación) en el frontend, permitiendo que los aspirantes se registren y accedan a su propia información y documentos.

## Backend:
1. Utiliza [Node.js](https://nodejs.org/) junto con [Express.js](https://expressjs.com/) para crear el backend de la aplicación.
2. Implementa la [lógica de autenticación y autorización](#autenticación) para garantizar que los usuarios solo puedan ver y modificar su propia información.
3. Configura [Firebase](https://firebase.google.com/) para manejar la base de datos y el almacenamiento de documentos.

## Base de Datos:
1. Utiliza [Firebase Firestore](https://firebase.google.com/docs/firestore) para almacenar la información de los aspirantes, incluyendo sus datos personales y el estado de su documentación.
2. Define una estructura de datos que incluya campos como apellido, nombre, DNI, localidad, provincia, país, estado de documentación y más.
3. Define índices y consultas eficientes para optimizar el rendimiento de la base de datos.

## Almacenamiento de Documentos:
1. Utiliza [Firebase Storage](https://firebase.google.com/docs/storage) para que los aspirantes puedan cargar sus documentos en formato PDF o JPG.
2. Implementa una estructura de carpetas organizadas por usuario para almacenar los documentos de manera ordenada.

## Autenticación:
1. Utiliza [Firebase Authentication](https://firebase.google.com/docs/auth) para gestionar la autenticación de usuarios con sus correos electrónicos.
2. Configura las [reglas de seguridad de Firebase](https://firebase.google.com/docs/rules) para garantizar que los usuarios solo puedan acceder a su propia información y documentos.
3. Incluye opciones de recuperación de contraseña y autenticación de dos factores, si es necesario.

## Roles y Permisos:
1. Define roles de usuario, como "aspirante" y "super usuario".
2. Implementa un sistema de permisos para controlar quién puede ver y modificar qué información en la aplicación.
3. Los super usuarios tendrán acceso completo a todos los datos y podrán marcar el estado de documentación y aprobación.

## Tabla de Datos:
1. En la interfaz de usuario, crea una tabla que muestre la información de los aspirantes.
2. Utiliza librerías de tablas o frameworks de UI para ordenar y mostrar los datos de manera eficiente.
3. Permite que los super usuarios actualicen el estado de la documentación y aprobación directamente desde la tabla.

## Seguridad:
1. Asegúrate de implementar medidas de seguridad sólidas para proteger los datos de los usuarios y la aplicación en general.
2. Realiza pruebas de seguridad y asegúrate de que la aplicación esté protegida contra ataques CSRF, XSS y SQL injection.
3. Utiliza HTTPS para conexiones seguras.

## Pruebas y Despliegue:
1. Realiza pruebas exhaustivas para garantizar que la aplicación funcione correctamente.
2. Implementa pruebas unitarias y de integración para verificar la funcionalidad de cada componente.
3. Despliega la aplicación en un servidor web, como [Firebase Hosting](https://firebase.google.com/docs/hosting) u otro servicio de hosting preferido.
4. Automatiza el proceso de implementación para facilitar actualizaciones futuras.

## Documentación y Soporte:
1. Proporciona documentación clara y completa para los super usuarios y aspirantes sobre cómo usar la aplicación.
2. Establece un sistema de soporte o contacto para resolver problemas y responder preguntas de los usuarios.
3. Incluye documentación para desarrolladores sobre la estructura del proyecto y cómo realizar mantenimiento.

Esta estructura abarca todos los aspectos clave del desarrollo de la aplicación y proporciona una guía sólida para el proyecto. Asegúrate de personalizarla según las necesidades específicas de tu aplicación y proyecto.



