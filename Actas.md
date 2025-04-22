# Acta 1

:clock1130: Enero 28, 2025

## :office: Participantes
- Jorge Blanco Sánchez
- Pablo Urones Clavera
- Marcelo Díez Domínguez
- Bruno Isla Sierra
- Guillermo Villacorta Moro

## :ok_hand: Decisiones

- Rama __Main__ para el proyecto principal
- Una rama __Develop__ para el desarrollo de funcionalidades 
- Una rama por usuario

## :construction: Reparto

- Verificar los diferentes modelos LLM e investigar como se podrían implementar

***

# Acta 2

:clock1130: Febrero 4, 2025

## :office: Participantes
- Jorge Blanco Sánchez
- Pablo Urones Clavera
- Marcelo Díez Domínguez
- Bruno Isla Sierra
- Guillermo Villacorta Moro

## :ok_hand: Decisiones

- Repartimos en issues la creación de la documentación.
- El proyecto se desarrollará desde cero (la plantilla dada), pero tomando referencias o fragmentos de código de los proyectos del año anterior.

## :construction: Reparto

- Guillermo Villacorta Moro -> [Sección 3: Contexto y alcance](https://github.com/Arquisoft/wichat_es1b/issues/3) y [Sección 8: Conceptos transversales](https://github.com/Arquisoft/wichat_es1b/issues/8)
- Bruno Isla Sierra -> [Sección 2: Restricciones de arquitectura](https://github.com/Arquisoft/wichat_es1b/issues/2) y [Sección 9: Decisiones de arquitectura](https://github.com/Arquisoft/wichat_es1b/issues/9)
- Jorge Blanco Sánchez -> [Sección 6: Vista de ejecución](https://github.com/Arquisoft/wichat_es1b/issues/6) y [Sección 7: Vista de despliegue](https://github.com/Arquisoft/wichat_es1b/issues/7)
- Pablo Urones Clavera -> [Sección 4: Estrategia de solución](https://github.com/Arquisoft/wichat_es1b/issues/4) y [Sección 10: Requisitos de calidad](https://github.com/Arquisoft/wichat_es1b/issues/10)
- Marcelo Díez Domínguez -> [Sección 1: Introducción y metas](https://github.com/Arquisoft/wichat_es1b/issues/1) y [Sección 5: Vista bloques de construcción](https://github.com/Arquisoft/wichat_es1b/issues/5)
- Todos -> [Sección 12: Glosario](https://github.com/Arquisoft/wichat_es1b/issues/12)


***

# Acta 3

:clock1130: Febrero 11, 2025

## :office: Participantes
- Bruno Isla Sierra
- Guillermo Villacorta Moro
- Jorge Blanco Sánchez
- Marcelo Díez Domínguez


## :ok_hand: Decisiones

- El recibidor de la clave API privada es Bruno.
- Se decide que la base de datos, de tipo mongo-db, se accederá a través de Docker, y no instalándola en cada ordenador.

## :construction: Reparto

- A lo largo de la semana, revisar la documentación para la entrega, y crear el archivo de deployment de docker.
- Decidir la máquina virtual en la que desplegar la aplicación en la nube.


***

# Acta 4

:clock1130: Febrero 18, 2025

## :office: Participantes
- Jorge Blanco Sánchez
- Guillermo Villacorta Moro
- Bruno Isla Sierra
- Pablo Urones Clavera
- Marcelo Díez Domínguez


## :ok_hand: Decisiones

- Cada microservicio se desarrollará en carpetas separadas, siguiendo el modelo planteado en el repositorio.
- Mejorar la documentación según lo comentado por Jose Emilio Labra Gayo:
  - Personalizar la página: Añadir logotipo.
  - Añadir ChattySW a los stakeholders.
  - Mejorar escenarios de calidad (Revisar teoría de la asignatura).
  - Añadir LLM API a los apartados necesarios.
  - Cambiar las Decisiones Arquitectónicas: Deben reflejar las decisiones del GitHub.
    - Añadir apartado de decisiones en Wiki del repositorio.
  - Revisar Restricciones:
    - Sobra restricción de React y Node.js.
    - Sobra restricción de Bases de datos (MongoDB).
    - Falta restricción sobre LLM API.
  - Revisar Deuda técnica: se puede añadir que nos basamos en documentación del año pasado, pero que la información coincide con la práctica actual.
  - Cambiar las vistas de bloques para añadir LLM API.
  - Revisar glosario: Sobran términos técnicos.
- Usaremos el LLM de Empathy AI (Documentado en Wiki).
- Jorge y Guillermo van a hacer un "boceto" de la base de datos para su uso e implementación.


## :construction: Reparto

- Revisar los apartados de decisiones para mejorar lo comentado.

***

# Acta 5

:clock1130: Febrero 25, 2025

## :office: Participantes
- Jorge Blanco Sánchez
- Guillermo Villacorta Moro
- Bruno Isla Sierra
- Pablo Urones Clavera
- Marcelo Díez Domínguez


## :ok_hand: Decisiones
- Cada servicio tendrá su propia base de datos según el modelo.
- El modelo de datos seguirá el diagrama mostrado en la sección [MongoDB esquema](https://github.com/Arquisoft/wichat_es1b/wiki/MongoDB-esquema) de [Wiki](https://github.com/Arquisoft/wichat_es1b/wiki)
- Se crearán los siguientes servicios:
  - Creación de preguntas
  - Historial de preguntas 
  - Historial de partidas del usuario



## :construction: Reparto
- Guille y Jorge se centrarán en el desarrollo del [servicio LLM](https://github.com/Arquisoft/wichat_es1b/issues/29)
- Pablo y Bruno se encargarán del servicio de [generación de preguntas](https://github.com/Arquisoft/wichat_es1b/issues/30)

***

# Acta 6

:clock1130: Marzo 4, 2025

## :office: Participantes
- Jorge Blanco Sánchez
- Guillermo Villacorta Moro
- Bruno Isla Sierra
- Pablo Urones Clavera
- Marcelo Díez Domínguez


## :ok_hand: Decisiones

 - Bruno y Pablo,  crearán el microservicio de consulta de histórico de preguntas, y terminarán el servicio de generación de preguntas.
 - Marcelo, realizará la GUI básica de la aplicación.
 - Guillermo y Jorge, terminarán la GUI de la implementación del LLM.

***

# Acta 7

:clock1130: 11 de marzo de 2025

## :office: Participantes
- Jorge Blanco Sánchez
- Bruno Isla Sierra
- Pablo Urones Clavera
- Marcelo Díez Domínguez

En esta sesión, después de haber revisado nuestro projecto y ver que la dinámica del equipo era positiva, nos hemos sentado a plantear qué le falta a nuestro proyecto, y qué queremos implementar y mejorar para el siguiente entregable, así como a largo plazo.

Se crean múltiples issues con todo lo hablado a implementar y mejorar.

## :ok_hand: Decisiones

 - Bruno y Pablo crearán un servicio para guardar las preguntas respondidas en un game, y como mínimo se planteará un servicio para calcular y llegar a mostrar estadísticas de un jugador.
 - Jorge seguirá mejorando y ajustando los parámetros del LLM y de la GUI del chatbot.

***

# Acta 8

:clock1130: 18 de marzo de 2025

## :office: Participantes
- Jorge Blanco Sánchez
- Bruno Isla Sierra
- Guillermo Villacorta Moro
- Marcelo Díez Domínguez

Se consulta y revisa las razones por las que las peticiones a la LLM de Empathy han dejado de funcionar, siendo la principal sospecha que nuestra clave ha 
sido baneada, o que su servicio está caído.
Se planifica la realización de tests de 'historias de usuario' para antes del próximo entregable.

## :ok_hand: Decisiones

- Se decide proteger la rama develop y master para requerir pull requests con al menos una revisión para pushear merges, de tal forma que se eviten accidentes.
- Se seguirá trabajando en los distintos apartados que estaban siendo desarrollados por cada uno. Jorge continuará con las optimizaciones del LLM, Bruno con las categorías de preguntas y en su caso estadísticas de usuario, y Guillermo mirará la interfaz visual para aplicar mejoras.
- Marcelo comenzará con la vista del perfil de usuario.

# Acta 9

:clock1130: 25 de marzo de 2025

## :office: Participantes
- Jorge Blanco Sánchez
- Bruno Isla Sierra
- Guillermo Villacorta Moro
- Marcelo Díez Domínguez
- Pablo Urones Clavera

Esta semana se ha realizado estas tareas:
* Se ha añadido la funcionalidad de estadísticas de los usuarios.
* Se ha añadido la función de jugar en diferentes categorías.
* Se ha cambiado el diseño de Home.
* Se ha mejorado la generación de preguntas para que sea más dinámico y con más variedad de preguntas.
* Se han mejorado los test para subir la cobertura.

## :ok_hand: Decisiones

- Acabar las historias de usuario para el próximo entregable.
- Mejorar los test generales de toda la aplicación. Sobre todo de Game y AnimatedCharacter, ya que son las únicas <80% de cobertura.


# Acta 10

:clock1130: 1 de abril de 2025

## :office: Participantes
- Jorge Blanco Sánchez
- Bruno Isla Sierra
- Guillermo Villacorta Moro
- Marcelo Díez Domínguez
- Pablo Urones Clavera

En esta sesión se revisa el tercer entregable de la aplicación, siendo las impresiones favorables, aunque se recomienda mejorar la documentación.
Se decide eliminar al componente Marcelo por falta de interés y esfuerzo en el trabajo.

## :ok_hand: Decisiones
En las próximas semanas, se hará como mínimo el siguiente reparto:
- Pablo: pruebas de carga con Gatling.
- Bruno: sistema de distintas dificultades para el juego, cambiando tiempo y número de preguntas.
- Jorge: Volver a hacer desde cero los tests e2e, y dejarlos bien hechos.
- Guillermo: reforma de la interfaz gráfica del 'in-game'.


# Acta 11

:clock1130: 8 de abril de 2025

## :office: Participantes
- Jorge Blanco Sánchez
- Bruno Isla Sierra
- Guillermo Villacorta Moro
- Pablo Urones Clavera

Se nos explican varias tecnologías para perfilar y analizar las métricas de nuestra aplicación, las cuales se deberán utilizar y personalizar.
Ya se hizo todo el trabajo planificado la última semana en solo una semana, así que se planean tareas nuevas.

## :ok_hand: Decisiones
 - En las próximas semanas, se configurará el Graphana para que tenga un aspecto personalizado.
 - Se cambia el tamaño de RAM de la máquina virtual de Azure a 2 GB, para intentar evitar que se caiga continuamente.
 - Se realizarán las pruebas de estrés de la aplicación.


# Acta 12

:clock1130: 22 de abril de 2025

## :office: Participantes
- Jorge Blanco Sánchez
- Bruno Isla Sierra
- Guillermo Villacorta Moro
- Pablo Urones Clavera

Se nos revisa el estado actual del proyecto y se nos da algún consejo, aunque en general no queda mucho más que cambiar.

## :ok_hand: Decisiones
 - Se decide intentar implementar durante estos días la funcionalidad de partidas multijugador (uno contra uno, dos jugadores reales), utilizando web sockets.
 - Una vez implementado lo anterior nos centraremos en cubrir coverage y limpiar el proyecto en general para dejarlo presentable.
 - Bruno configurará el Graphana y el Prometeus para tenerlo personalizado.
 - Guillermo y Jorge se pondrán con las funcionalidades PVP.
 - Pablo empezará a cubrir coverage con tests.

