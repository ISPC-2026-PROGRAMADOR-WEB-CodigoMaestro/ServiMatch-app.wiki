## Plan de Pruebas

Documento que define el alcance, estrategia, criterios, recursos y planificación de las pruebas realizadas sobre la aplicación.

🔗 [Plan de Pruebas](https://docs.google.com/document/d/1uBQ7p8ChyTgsMKgVcYG57hkZEZA6Fnu-/edit?usp=sharing&ouid=103762791842985726387&rtpof=true&sd=true)

## Casos de Prueba

Planilla que contiene los Test Cases definidos para los diferentes módulos de la aplicación, incluyendo resultados esperados, resultados obtenidos, estado y trazabilidad.

🔗 [Planilla de Casos de Prueba](https://docs.google.com/spreadsheets/d/1gdPcKl1IQxRM3Sz-pLgHwtNbnVV5TA8d/edit?usp=sharing&ouid=103762791842985726387&rtpof=true&sd=true)

## Evidencias de Pruebas

Carpeta que contiene las capturas y evidencias obtenidas durante la ejecución de los casos de prueba

🔗 [Evidencias de Pruebas](https://drive.google.com/drive/folders/1J8vk4CowDA2XRA7AAVZLmEuL4FVREjU_?usp=drive_link)

## Reporte de Bugs

Documento que contiene los defectos detectados durante la ejecución de las pruebas.

🔗 [Reporte de Bugs](https://docs.google.com/document/d/15uxTOQeDWPmEhPNbjLJTcaBKfQ8Dd9nGGot--2GBD2c/edit?usp=sharing)

## Tablero Kanban

Tablero utilizado para realizar el seguimiento de las Historias de Usuario, tareas y bugs durante el desarrollo y proceso de testing.

🔗 [Kanban - ServiMatch](https://github.com/orgs/ISPC-2026-PROGRAMADOR-WEB-CodigoMaestro/projects/3)

## Pruebas Unitarias – JUnit + Mockito

Se utilizó JUnit para comprobar el funcionamiento de las validaciones de Login y Registro, y Mockito para simular dependencias y evaluar distintos escenarios sin depender del backend.

* **Herramientas utilizadas:** JUnit 4 y Mockito.
* **Pruebas implementadas:** 15 tests unitarios.
* **Login:** 6 tests.
* **Registro:** 9 tests.
* **Módulos evaluados:** Login y Registro.
* **Evidencias:** https://drive.google.com/drive/folders/1azrFq8HL328XEMvnvbSUvpBDY4Zd5u1A?usp=drive_link


## Pruebas de API - MockWebServer

Se utilizó MockWebServer para simular respuestas HTTP de la API de Django y verificar el comportamiento de Retrofit ante solicitudes exitosas y errores del servidor, sin depender del backend.

* **Herramientas utilizadas:** JUnit 4, Retrofit y MockWebServer.
* **Pruebas implementadas:** 5 tests automatizados.
* **Módulo evaluado:** Obtención de ubicaciones.
* **Evidencias:** https://drive.google.com/drive/folders/1oDr6K21cdg_JADi5YrprE3bVbW79aFsn?usp=drive_link


## Pruebas de API – Postman y Newman

Se utilizaron Postman y Newman para realizar pruebas automatizadas de caja negra sobre la API REST de Django desplegada en Railway, verificando el funcionamiento de los endpoints, las respuestas HTTP, las validaciones de datos y el manejo de errores.

- **Herramientas utilizadas:** Postman, Newman y Newman Reporter HTML Extra.
- **Pruebas implementadas:** 55 solicitudes configuradas con validaciones automatizadas.
- **Métodos HTTP evaluados:** GET, POST, PUT, PATCH y DELETE.
- **Módulos evaluados:** Autenticación, Usuarios, Roles, Oficios, Ubicaciones, Profesionales, Contacto y Experiencias Laborales.
- **Escenarios evaluados:** consultas, registros, actualizaciones, eliminaciones, validaciones de datos, recursos inexistentes, autenticación y autorización.
- **Automatización:** actualización dinámica de variables y ejecución encadenada de solicitudes.
- **Evidencias:** https://drive.google.com/drive/folders/17uYvh3u5raz8_WPbhbzH0zD0MJRc0RCO?usp=drive_link


## Pruebas instrumentadas – Espresso + Screen Objects

Se utilizó Espresso para realizar pruebas automatizadas de interfaz de usuario sobre la aplicación móvil, verificando el funcionamiento de los flujos críticos, la navegación entre pantallas, la interacción con los componentes visuales y la comunicación con el backend Django.

- **Herramientas utilizadas:** Espresso.
- **Pruebas implementadas:** 3 pruebas instrumentadas con validaciones automatizadas.
- **Módulos evaluados:** Login, Registro y Contacto.
- **Escenarios evaluados:** inicio de sesión exitoso, registro exitoso de usuario y envío exitoso del formulario de contacto.
- **Patrones implementados:** Screen Objects y AAA (Arrange, Act, Assert).
- **Evidencias:** https://drive.google.com/drive/folders/19ePFvSK9hrWsFWBN5i1z0Enw3PvSt7hF?usp=sharing


## Pruebas de Accesibilidad – Accessibility Scanne

Se realizaron pruebas de accesibilidad, con el objetivo de verificar que la interfaz sea clara, fácil de utilizar y accesible para diferentes usuarios, evaluando la navegación, la visualización de los elementos y la interacción con las pantallas.

- **Herramientas utilizadas:** Accessibility Scanne.
- **Pruebas implementadas:** Verificación de elementos visuales, navegación, legibilidad y facilidad de interacción.
- **Aspectos evaluados:** Contraste de colores, tamaño de textos, botones, etiquetas y accesibilidad de los componentes.
- **Módulos evaluados:** Registro, Login, Dasboard, Dashboard Admin, Contacto y Perfil.
- **Evidencias:** https://drive.google.com/drive/folders/1x4MFKilzMF6N94fcjShVFZWc-33-Dds8?usp=drive_link
