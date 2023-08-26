## a. Se define el framework para pruebas 
Cypress
- Pruebas de Interfaz de Usuario (UI)
- Pruebas de Funcionalidad
Justificación:
Dado que ABC Jobs se esfuerza por proporcionar una experiencia de usuario dinámica y amigable, es crucial que todas las interacciones en la interfaz web y móvil sean fluidas y estén libres de errores. Cypress nos ayudará a realizar pruebas de extremo a extremo en un entorno real, validando tanto los elementos de la interfaz como las transacciones que ocurren en el backend.

JMeter
- Pruebas de Rendimiento
- Pruebas de Estrés
Justificación:
ABC Jobs espera poder manejar una alta concurrencia de usuarios y ofrecer un servicio 7x24x365. Por lo tanto, es fundamental someter al sistema a pruebas de rendimiento para verificar su capacidad para manejar la carga proyectada. JMeter nos permitirá simular múltiples usuarios y analizar el rendimiento del sistema bajo diversas condiciones de carga.

Postman
- Pruebas de API
- Validación de Integración
Justificación:
Postman es fundamental para probar la correcta interacción entre diferentes partes del sistema y asegurar la integridad de los datos durante su transmisión. Dado que ABC Jobs tiene un enfoque fuerte en la integración con otros sistemas y servicios, Postman es indispensable para validar estos procesos.

Para cumplir con los requisitos de escalabilidad, disponibilidad, confidencialidad, integridad y facilidad de modificación, aplicaremos pruebas automatizadas en múltiples niveles utilizando estos frameworks. Las métricas y resultados se analizarán de manera continua para ajustar y mejorar el sistema. Con estos frameworks de pruebas automatizadas, ABC Jobs estará mejor posicionado para ofrecer un sistema de gestión de talento en TI robusto, eficiente y de alta calidad.

## b. Se define el framework para el componente web, alineado con test e internacionalización 

Para el proyecto ABC Jobs, un sistema integral de gestión de talento en tecnología de la información, se propone utilizar Angular como framework para el desarrollo del frontend. Angular es especialmente apto para este tipo de aplicaciones de gran envergadura debido a su modularidad, escalabilidad y fuertes características de seguridad. Al tratarse de un proyecto con diversas funcionalidades complejas como pruebas en tiempo real, análisis de datos para emparejamiento de candidatos, y una presencia global que requiere multi-idioma e internacionalización, Angular brinda un conjunto de herramientas robustas que facilitan estas tareas. Para la capa de pruebas, se sugiere usar Karma junto con Jasmine, que ofrece un ambiente de pruebas unitarias fácil de configurar y que se integra bien con Angular. Estas tecnologías nos permiten mantener una alta calidad en el código, algo crucial dadas las especificaciones de rendimiento y seguridad del proyecto.

En el aspecto de seguridad, podríamos considerar frameworks como OWASP ZAP o Snyk para realizar pruebas de seguridad automatizadas que aseguren que tanto los datos de las empresas como de los candidatos estén seguros. Para la internacionalización, Angular viene con su propio módulo i18n que facilita la traducción del contenido de la aplicación a múltiples idiomas, algo esencial para ABC Jobs que busca tener una presencia global. 

## c. Se define el framework para el componente móvil, alineado con test e internacionalización 

El framework del componente móvil para el proyecto ABC Jobs debe centrarse en ofrecer una solución integral, flexible y segura que permita abordar todas las facetas del ciclo de vida de la intermediación de talento en tecnologías de la información (TI). Utilizaremos Angular para el desarrollo frontend, que ofrece robustez y una rica biblioteca de componentes de UI, facilitando la creación de una experiencia de usuario fluida y agradable. Para el testing, integraremos Espresso para pruebas de UI y Android Monkey para pruebas de estrés y aleatorias en la aplicación. Firebase Test Lab ofrecerá un entorno de pruebas automatizadas en múltiples dispositivos y versiones del sistema operativo. Para el monitoreo del rendimiento de la aplicación, usaremos Android Studio Profiler. Para asegurar la calidad en un entorno global, implementaremos frameworks de internacionalización como i18n para Angular, lo que permitirá a los usuarios configurar la herramienta en su idioma preferido de manera eficiente. Además, enfocaremos esfuerzos en la seguridad, utilizando herramientas como OWASP ZAP y Checkmarx para realizar pruebas de penetración y revisión del código en busca de vulnerabilidades.

## d. Se define el ambiente cloud para backend, herramientas para test 

Para el desarrollo de ABC Jobs, se utilizará un enfoque de arquitectura orientado a microservicios desplegados en la nube a través de Google Cloud Platform (GCP). El ambiente en la nube permitirá escalabilidad y alta disponibilidad, alineándose con los requisitos de servir a múltiples usuarios de forma concurrente y de disponibilidad 7x24x365. GCP ofrece una variedad de servicios administrados que facilitan el desarrollo, desde bases de datos como Firestore para un almacenamiento NoSQL, hasta servicios de computación como App Engine y Kubernetes Engine para desplegar los microservicios. Además, se aprovecharán las capacidades de Google Cloud Functions para funciones sin servidor que necesitan ejecutarse en respuesta a eventos específicos, lo cual es crucial para cumplir con los requisitos de tiempo de respuesta para las evaluaciones adaptativas. Para las pruebas, se utilizará una combinación de Google Cloud Test Lab y herramientas CI/CD (Integración Continua/Entrega Continua) como Jenkins, que se integra bien con GCP, para realizar pruebas automáticas tanto en el backend como en el frontend.

