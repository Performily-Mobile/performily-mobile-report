<style>
  img { max-width: 100%; max-height: 820px; page-break-inside: avoid; break-inside: avoid; }
</style>

<p align="center">
  <img src="assets/Chapter-1/logo-upc.png" alt="Universidad Peruana de Ciencias Aplicadas" width="80">
</p>

<h3 align="center">Universidad Peruana de Ciencias Aplicadas</h3>
<h4 align="center">Carrera de Ingeniería de Software</h4>

<p align="center">
  <b>1ACC0238</b><br>
  Aplicaciones para Dispositivos Móviles<br>
  <b>NRC</b> 4951
</p>

<h2 align="center">Informe del Trabajo Final</h2>

<p align="center">
  <b>Docente</b><br>
  Mayta Guillermo, Jorge Luis
</p>

<p align="center">
  <b>Equipo</b><br>
  Performily
</p>

<p align="center">
  <b>Proyecto</b><br>
  Flowboard
</p>

<p align="center"><b>Integrantes</b></p>

<p align="center">
<div align="center">

<table align="center" style="display: table; width: auto; margin: 0 auto; border: none;">
  <tr>
    <td style="border: none; padding: 2px 16px;"><b>Código</b></td>
    <td style="border: none; padding: 2px 16px;"><b>Apellidos y Nombres</b></td>
  </tr>
  <tr>
    <td style="border: none; padding: 2px 16px;">u202412270</td>
    <td style="border: none; padding: 2px 16px;">Ávila De La Cruz, Darío Fabián</td>
  </tr>
  <tr>
    <td style="border: none; padding: 2px 16px;">u202412663</td>
    <td style="border: none; padding: 2px 16px;">Diaz Villalba, Diego Alonso</td>
  </tr>
  <tr>
    <td style="border: none; padding: 2px 16px;">u202411799</td>
    <td style="border: none; padding: 2px 16px;">Esquicha Alcántara, Diego Alonso</td>
  </tr>
  <tr>
    <td style="border: none; padding: 2px 16px;">u202419655</td>
    <td style="border: none; padding: 2px 16px;">Galvez Meza, Salym Pool</td>
  </tr>
  <tr>
    <td style="border: none; padding: 2px 16px;">u202410478</td>
    <td style="border: none; padding: 2px 16px;">Vasquez Llave, Oscar Lizandro</td>
  </tr>
</table>

</div>
</p>


<p align="center">
  Período 202620<br>
  Noviembre 2026
</p>

<div style="page-break-after: always;"></div>

# Registro de Versiones del Informe

| Versión | Fecha | Autor | Descripción de modificación |
| :-----: | :---: | :---- | :-------------------------- |
| v1.0 | 31/08/2026 | Vasquez Llave, Oscar Lizandro | Creación del repositorio del informe en la organización de GitHub del equipo y definición de la estructura de secciones. Elaboración de la carátula, el Registro de Versiones y la tabla de contenidos. |
| v1.1 | 02/09/2026 | Vasquez Llave, Oscar Lizandro | Redacción del Capítulo I. Startup Profile con la descripción de la startup, la misión, la visión y los perfiles de los cinco integrantes. |
| v1.2 | 04/09/2026 | Vasquez Llave, Oscar Lizandro | Elaboración del Solution Profile. Antecedentes y problemática aplicando la técnica de las 5W y 2H, puntos que debe resolver la solución, objetivos y restricciones del proyecto. |
| v1.3 | 06/09/2026 | Vasquez Llave, Oscar Lizandro | Incorporación del Lean UX Process completo: Problem Statements, los cinco tipos de Assumptions, Hypothesis Statements y Lean UX Canvas. Descripción de los segmentos objetivo. |
| v1.4 | 07/09/2026 | Esquicha Alcántara, Diego Alonso | Elaboración de la sección de Objetivos SMART con el plan de desarrollo profesional post graduación de cada integrante y su matriz de criterios. |
| v1.5 | 09/09/2026 | Galvez Meza, Salym Pool | Análisis competitivo con el Competitive Analysis Landscape de tres competidores y las estrategias y tácticas frente a la competencia. Revisión de contenido a cargo de Vasquez Llave, Oscar. |
| v1.6 | 10/09/2026 | Diaz Villalba, Diego Alonso | Diseño de las entrevistas para los dos segmentos objetivo, con preguntas demográficas, de contexto laboral y de comportamiento. |
| v1.7 | 12/09/2026 | Ávila De La Cruz, Darío Fabián | Registro de entrevistas con los datos de cada entrevistado y sus resúmenes, y análisis de entrevistas con sustento estadístico por segmento. |
| v1.8 | 13/09/2026 | Ávila De La Cruz, Darío Fabián | Needfinding. User Personas, User Task Matrix, User Journey Mapping y Empathy Mapping elaborados en UXPressia. |
| v1.9 | 14/09/2026 | Diaz Villalba, Diego Alonso y Galvez Meza, Salym Pool | Big Picture EventStorming del dominio y Ubiquitous Language con los términos del negocio en inglés y su glosa en español. |
| v1.10 | 15/09/2026 | Diaz Villalba, Diego Alonso, Ávila De La Cruz, Darío Fabián y Galvez Meza, Salym Pool | Requirements specification. User Stories con criterios de aceptación en Gherkin, Impact Mapping y Product Backlog priorizado. |
| v1.11 | 16/09/2026 | Esquicha Alcántara, Diego Alonso | Strategic-Level Domain-Driven Design. Candidate Context Discovery, Domain Message Flows Modeling y los siete Bounded Context Canvases. |
| v1.12 | 17/09/2026 | Diaz Villalba, Diego Alonso | Context Mapping y Software Architecture con los diagramas de contexto, contenedores y despliegue de C4 Model elaborados en Structurizr. |
| v1.13 | 17/09/2026 | Esquicha Alcántara, Diego Alonso, Galvez Meza, Salym Pool y Oscar Vasquez | Tactical-Level Domain-Driven Design de los siete bounded contexts con sus cuatro capas, diagramas de componentes, diagramas de clases del Domain Layer y diagramas de base de datos. |
| v1.14 | 07/10/2026 | Vasquez Llave, Oscar Lizandro | Solution UI/UX Design. Desarrollo del Product Design, Style Guidelines, General Style Guidelines, Information Architecture, Organization Systems, Labelling Systems, SEO Tags and Meta Tags, Searching Systems, Navigation Systems, Landing Page UI Design, Landing Page Wireframe, Landing Page Mock-up, Mobile Applications UX/UI Design, Mobile Applications Wireframes, Mobile Applications Wireflow Diagrams, Mobile Applications Mock-ups, Mobile Applications User Flow Diagrams y Mobile Applications Prototyping. |
| v1.15 | 07/10/2026 | Ávila De La Cruz, Darío Fabián | Information Architecture. Organization Systems, Labelling Systems, SEO Tags and Meta Tags, Searching Systems y Navigation Systems con el mapa de navegación de la aplicación móvil. Mobile Applications Wireflow Diagrams de los seis user goals (UG-01 a UG-06). |
| v1.16 | 07/10/2026 | Esquicha Alcántara, Diego Alonso | Mobile Applications UX/UI Design. Mobile Applications Wireframes de las 83 pantallas por bounded context y Mobile Applications Mock-ups sobre el sistema de diseño, ambos elaborados en Figma. |
| v1.17 | 08/10/2026 | Galvez Meza, Salym Pool | Mobile Applications User Flow Diagrams (UF-01 a UF-06) y Mobile Applications Prototyping con el prototipo navegable en Figma. Sprint Backlog 1 y Testing Suite Evidence for Sprint Review (Unit Tests y Acceptance Tests en Gherkin). |
| v1.18 | 08/10/2026 | Diaz Villalba, Diego Alonso | Product Implementation & Validation. Software Configuration Management: Software Development Environment Configuration, Source Code Management, Source Code Style Guide & Conventions y Software Deployment Configuration. |
| v1.19 | 08/10/2026 | Vasquez Llave, Oscar Lizandro | Landing Page & Mobile Application Implementation. Sprint 1, Sprint Planning 1, Aspect Leaders and Collaborators, Execution Evidence for Sprint Review del Landing Page y de la aplicación nativa, y Team Collaboration Insights during Sprint. |
| v1.20 | 08/10/2026 | Esquicha Alcántara, Diego Alonso | Development Evidence for Sprint Review con los commits del Sprint 1 de los repositorios del Landing Page, el RESTful API y la aplicación nativa.|
| v1.21 | 08/10/2026 | Diaz Villalba, Diego Alonso | Services Documentation Evidence for Sprint Review con los endpoints documentados con OpenAPI y Swagger UI, y Software Deployment Evidence for Sprint Review en GitHub Pages, Render y Aiven. |
| v1.22 | 09/10/2026 | Galvez Meza, Salym Pool | Validation Interviews. Diseño de Entrevistas con la guía de preguntas por tema para el Landing Page. Actualización del Project Report Collaboration Insights con el reparto de esta entrega. |
| v1.23 | 09/10/2026 | Ávila De La Cruz, Darío Fabián | Registro de Entrevistas de validación con sus capturas y resúmenes, y Evaluaciones según heurísticas de Usability, Inclusive Design e Information Architecture con la escala de severidad y las recomendaciones. |
| v1.24 | 09/10/2026 | Diaz Villalba, Diego Alonso | Conclusiones y recomendaciones del Sprint 1 y del Capítulo III, y revisión final del informe. |
| v1.25 | 12/11/2026 | Esquicha Alcántara, Diego Alonso | Inicio de la entrega AV2. Sprint 2: Sprint Planning 2 con el Sprint 1 Review Summary, el diagnóstico de la calificación del TB1, el Sprint 1 Retrospective Summary, el Sprint Goal y la Sprint Velocity. |
| v1.26 | 12/11/2026 | Ávila De La Cruz, Darío Fabián | Aspect Leaders and Collaborators del Sprint 2 y Sprint Backlog 2 con 37 Engineering Tasks estimadas entre 4 y 8 horas, y el tablero del Sprint 2 en Trello. |
| v1.27 | 12/11/2026 | Esquicha Alcántara, Diego Alonso | Development Evidence for Sprint Review con los commits del Sprint 2 de los repositorios del RESTful API, la aplicación nativa y la aplicación Flutter. |
| v1.28 | 12/11/2026 | Galvez Meza, Salym Pool | Testing Suite Evidence for Sprint Review con los Acceptance Tests en Gherkin de IAM y de la paginación de solicitudes, y Execution Evidence for Sprint Review con las capturas de la aplicación nativa y de la aplicación Flutter. |
| v1.29 | 12/11/2026 | Diaz Villalba, Diego Alonso | Services Documentation Evidence for Sprint Review con los endpoints nuevos y modificados del Sprint 2 documentados con OpenAPI y Swagger UI. |
| v1.30 | 12/11/2026 | Vasquez Llave, Oscar Lizandro | Software Deployment Evidence for Sprint Review del Sprint 2: variables de entorno de JWT, migraciones con Flyway y endpoint de salud del API en Render. |
| v1.31 | 12/11/2026 | Diaz Villalba, Diego Alonso | Team Collaboration Insights during Sprint del Sprint 2 con los commits por integrante y los analíticos de los tres repositorios. |
| v1.32 | 12/11/2026 | Diaz Villalba, Diego Alonso | Evaluaciones según heurísticas de la versión del Sprint 2 de la aplicación nativa y de la aplicación Flutter, con seis problemas identificados, su severidad y sus recomendaciones. |
| v2.0 | 29/11/2026 | Diaz Villalba, Diego Alonso | Inicio de la entrega TB2. Corrección de los comentarios del docente sobre el AV2: resolución del conflicto de integración que rompía la tabla del Student Outcome, tamaño homogéneo de las fotografías de los integrantes, alto máximo de las imágenes para que no se corten entre páginas y depuración del texto de plantilla del Video About-the-Product. Rutas de imágenes con "/" y columna Sprint en el Product Backlog. |
| v2.1 | 29/11/2026 | Diaz Villalba, Diego Alonso | Sprint 3: Sprint Planning 3, Aspect Leaders and Collaborators y Sprint Backlog 3 con su tablero en Trello. |
| v2.2 | 29/11/2026 | Diaz Villalba, Diego Alonso | Development Evidence y Testing Suite Evidence for Sprint Review del Sprint 3, con los Unit Tests de la aplicación Flutter y los criterios de aceptación en Gherkin de Request y Workspace. |
| v2.3 | 29/11/2026 | Diaz Villalba, Diego Alonso | Execution, Services Documentation, Software Deployment Evidence y Team Collaboration Insights del Sprint 3, y pasos de Firebase App Distribution en la sección 4.1.4. |
| v2.4 | 29/11/2026 | Diaz Villalba, Diego Alonso | Seguimiento de los problemas de la evaluación heurística del Sprint 2, versión final de las conclusiones con el roadmap, Glosario y Bibliografía organizada por categorías. |
| v3.0 | 30/11/2026 | Ávila De La Cruz, Darío Fabián | Registro de las entrevistas de validación de la versión final (TB2) con los segmentos de Recursos Humanos y colaboradores, y renumeración de las figuras de las evaluaciones. |
| v3.1 | 30/11/2026 | Vasquez Llave, Oscar Lizandro | Actualización del Video About-the-Product a su versión final. |
| v3.2 | 30/11/2026 | Diaz Villalba, Diego Alonso | Incorporación del trabajo de Benefits del Sprint 3 (tareas, commits, pruebas y Gherkin), Student Outcome del TB2 de todos los integrantes, versión final del Video App Validation, y conclusiones con los hallazgos de la validación final. |

<div style="page-break-after: always;"></div>

# Project Report Collaboration Insights

El informe del proyecto se elabora de forma colaborativa en un repositorio de la organización pública de GitHub del equipo, aplicando GitFlow y Conventional Commits para su creación y evolución. La URL del repositorio del informe es la siguiente:

Repositorio del informe: https://github.com/Performily-Mobile/performily-mobile-report

Para la entrega del **AV1**, el trabajo se distribuyó de modo que cada integrante asumiera secciones completas y respondiera por su contenido. Vasquez Llave, Oscar Lizandro creó el repositorio, definió la estructura de secciones y desarrolló el Capítulo I en su totalidad. Esquicha Alcántara, Diego Alonso elaboró los Objetivos SMART y la perspectiva estratégica y táctica del Domain-Driven Design. Galvez Meza, Salym Pool desarrolló el análisis competitivo, el Ubiquitous Language, el Product Backlog y las capas de infraestructura y los diagramas de código de cada bounded context. Diaz Villalba, Diego Alonso se encargó del diseño de entrevistas, el EventStorming, las User Stories, el Context Mapping y los diagramas de arquitectura de software. Ávila De La Cruz, Darío Fabián condujo el registro y el análisis de entrevistas, todo el Needfinding y el Impact Mapping.

Para la entrega del **TB1**, el informe se amplió con los Capítulos III y IV, las conclusiones y la evidencia del Sprint 1, y cada integrante volvió a asumir secciones completas. Vasquez Llave, Oscar Lizandro elaboró las Style Guidelines, el diseño del Landing Page, el Sprint Planning 1, la evidencia de ejecución y los Team Collaboration Insights. Ávila De La Cruz, Darío Fabián elaboró la Information Architecture, los Wireflow Diagrams, el registro de las entrevistas de validación y las evaluaciones según heurísticas. Esquicha Alcántara, Diego Alonso elaboró los wireframes y los mock-ups de las aplicaciones móviles y la evidencia de desarrollo con los commits del Sprint 1. Galvez Meza, Salym Pool elaboró los User Flow Diagrams, el prototipo, el Sprint Backlog 1, la evidencia de pruebas y el diseño de las entrevistas de validación. Diaz Villalba, Diego Alonso elaboró la configuración de software (entorno, código fuente, convenciones y despliegue), la documentación de los servicios, la evidencia de despliegue y las conclusiones.

La implementación del Sprint 1 se organizó por bounded context: cada integrante lideró uno o dos de punta a punta, desde el API hasta las pantallas de la aplicación nativa, según la matriz de la sección 4.2.1.2. Cada integrante trabajó sobre su propia rama y las incorporaciones al informe se integraron en la rama develop del repositorio. Las Figuras 1 y 2 presentan los analíticos de colaboración y de commits del repositorio del informe y del equipo.

Para la entrega del **AV2**, el informe se amplió con la sección 4.2.2 correspondiente al Sprint 2 y con la evaluación según heurísticas de la versión del Sprint 2, y el trabajo se repartió entre los cinco integrantes. Esquicha Alcántara, Diego Alonso elaboró el Sprint Planning 2 y la evidencia de desarrollo con los commits de los tres repositorios de software, y consolidó la sección en el repositorio del informe. Ávila De La Cruz, Darío Fabián elaboró la matriz de líderes y colaboradores y el Sprint Backlog 2 con su tablero en Trello. Galvez Meza, Salym Pool elaboró la evidencia de pruebas y de ejecución. Vasquez Llave, Oscar Lizandro elaboró la evidencia de despliegue. Diaz Villalba, Diego Alonso elaboró la documentación de los servicios, los Team Collaboration Insights del Sprint y la evaluación según heurísticas de las aplicaciones nativa y Flutter. El contenido de la sección 4.2.2 se construyó a partir del trabajo de los cinco integrantes en los repositorios del RESTful API, la aplicación nativa y la aplicación Flutter, cuyo detalle por integrante se presenta en la sección 4.2.2.9.

La implementación del Sprint 2 mantuvo la organización por bounded context según la matriz de la sección 4.2.2.2: Ávila De La Cruz, Darío Fabián lideró IAM y Attendance, Diaz Villalba, Diego Alonso lideró Request y el despliegue, Vasquez Llave, Oscar Lizandro lideró la base de la aplicación Flutter, Workspace y el Dashboard, Galvez Meza, Salym Pool lideró Benefits y Esquicha Alcántara, Diego Alonso lideró Payroll.

Para la entrega del **TB2**, el informe se amplió con la sección 4.2.3 correspondiente al Sprint 3, el seguimiento de los problemas de la evaluación heurística del Sprint 2, el Glosario y la versión final de las conclusiones, la bibliografía y los anexos. Además, se atendieron los comentarios del docente sobre el AV2: se resolvió el conflicto de integración que rompía la tabla del Student Outcome, se homologó el tamaño de las fotografías de los integrantes, se limitó el alto de las imágenes para que no se corten entre páginas y se depuró el texto de plantilla de la sección del Video About-the-Product. Diaz Villalba, Diego Alonso elaboró estas correcciones y la sección del Sprint 3 a partir del historial de los repositorios de software. Por su parte, Ávila De La Cruz, Darío Fabián registró las entrevistas de validación de la versión final y Vasquez Llave, Oscar Lizandro actualizó el Video About-the-Product.

La implementación del Sprint 3 se organizó según la matriz de la sección 4.2.3.2: Vasquez Llave, Oscar Lizandro lideró las secciones pendientes de la aplicación Flutter (Wellbeing, la vista del colaborador y las notificaciones) y el rediseño de ambas aplicaciones, y Diaz Villalba, Diego Alonso lideró las pruebas automatizadas y el despliegue en Firebase App Distribution.

**Figura 1:** *Analíticos de colaboración y commits del repositorio del informe*

![Analíticos de colaboración del repositorio del informe](assets/Chapter-1/commit-informe.png)

*Nota.* Actividad de colaboración y registro de commits del repositorio del informe. Elaboración propia.

**Figura 2:** *Analíticos de colaboración y commits del repositorio del equipo*

![Analíticos de colaboración del repositorio del equipo](assets/Chapter-1/commit-equipo.png)

*Nota.* Distribución de contribuciones y commits realizados por los integrantes. Elaboración propia.

<div style="page-break-after: always;"></div>

# Student Outcome

El curso contribuye al cumplimiento del Student Outcome ABET:

**ABET - EAC - Student Outcome 7**

**Criterio:** La capacidad de adquirir y aplicar nuevos conocimientos según sea necesario, utilizando estrategias de aprendizaje apropiadas.

En el siguiente cuadro se describe las acciones realizadas y enunciados de conclusiones por parte del grupo, que permiten sustentar el haber alcanzado el logro del ABET – EAC - Student Outcome 7.

| Criterio específico | Acciones realizadas | Conclusiones |
| :---- | :---- | :---- |
| Actualiza conceptos y conocimientos necesarios para su desarrollo profesional y en especial para su proyecto en soluciones de software. | **Ávila De La Cruz, Darío Fabián**<br>**AV1:** Estudió las buenas prácticas de conducción de entrevistas de investigación y las aplicó en el registro de entrevistas a los dos segmentos objetivo. Aprendió a construir User Personas, User Task Matrix, User Journey Maps y Empathy Maps en UXPressia, herramienta que no había utilizado antes, y derivó cada característica de los arquetipos del análisis estadístico de las entrevistas registradas. Incorporó además la técnica de Impact Mapping para vincular los objetivos de negocio con las historias de usuario.<br>**TB1:** Para la elaboración del backend y frontend, desarrolló el bounded context Attendance, comprendiendo la integración de sus reglas de negocio, servicios, persistencia y pantallas de consulta de asistencia. En el informe estudió los sistemas de organización, etiquetado, búsqueda y navegación de la Information Architecture y los aplicó al mapa de navegación de la aplicación, además de elaborar los wireflows de los seis user goals. También aprendió a evaluar con heurísticas de Usability, Inclusive Design e Information Architecture usando una escala de severidad, y la aplicó al registro y análisis de las entrevistas de validación.<br>**AV2:** Para implementar el bounded context IAM aprendió a configurar Spring Security con autenticación por token JWT, la revocación de tokens al cerrar sesión y la creación de cuentas a partir de los eventos del ciclo de vida del colaborador. Incorporó Flyway para versionar el esquema de la base de datos y, en la aplicación nativa, aprendió a guardar la sesión en almacenamiento cifrado y a enviar el token con un interceptor. Además, aprendió Flutter y Dart para portar Attendance a la aplicación multiplataforma.<br>**TB2:** Participó como colaborador en el planteamiento de las mejoras del Sprint 3, aportando ideas a partir de lo observado en las entrevistas anteriores, y condujo las entrevistas de validación de la versión final con una analista de Recursos Humanos y dos colaboradores. En ellas aprendió a observar el uso de la aplicación en el celular del propio usuario y a registrar sus sugerencias para el roadmap.<br>**Diaz Villalba, Diego Alonso**<br>**AV1:** Adquirió el manejo de la técnica de Big Picture EventStorming y la aplicó para modelar el dominio del problema junto con el equipo. Estudió la redacción de criterios de aceptación bajo la estructura Gherkin y la aplicó en las User Stories, incluidas las Technical Stories del RESTful API. Aprendió a modelar arquitectura de software con C4 Model en Structurizr, elaborando los diagramas de contexto, contenedores y despliegue de la solución.<br>**TB1:** Para la elaboración del backend y frontend, desarrolló el bounded context Request, aplicando sus reglas de negocio en el API y construyendo las interfaces para la creación, seguimiento y aprobación de solicitudes. En el informe aprendió a documentar los endpoints del RESTful API con OpenAPI y Swagger UI, a fijar el entorno de desarrollo y las convenciones del equipo (GitFlow, Conventional Commits y Semantic Versioning) y a desplegar el API con Docker en Render y MySQL en Aiven, y el Landing Page en GitHub Pages.<br>**AV2:** Aprendió a implementar paginación, filtrado y ordenamiento en el RESTful API con value objects de paginación e índices en la base de datos, y a consumir esas respuestas paginadas en la aplicación nativa. Aprendió Flutter y Dart para portar Request e IAM a la aplicación multiplataforma, incluido el almacenamiento seguro de la sesión con flutter_secure_storage. También aplicó la evaluación según heurísticas sobre la versión del Sprint 2 de ambas aplicaciones.<br>**TB2:** Aprendió a escribir pruebas automatizadas en Flutter con `flutter_test`: Unit Tests de los value objects y las entidades de Request y Workspace, y pruebas de los casos de uso con fakes escritos a mano, que permiten comprobar cada flujo sin llamar al API. También aprendió a escribir los criterios de aceptación en archivos `.feature` de Gherkin enlazados a las pruebas que los cubren, con 141 pruebas y 77 escenarios en total, y a distribuir la aplicación con Firebase App Distribution.<br><br>**Esquicha Alcántara, Diego Alonso**<br>**AV1:** Estudió el enfoque estratégico de Domain-Driven Design y aplicó las técnicas de Candidate Context Discovery y Domain Message Flows Modeling para identificar y delimitar los siete bounded contexts del dominio. Aprendió a elaborar Bounded Context Canvases siguiendo el proceso iterativo de definición, destilación de reglas de negocio, análisis de capacidades, captura de dependencias y crítica de diseño. Incorporó además los patrones tácticos de agregados, entidades y objetos de valor en las capas de dominio, interfaz y aplicación.<br>**TB1:** Para la elaboración del backend y frontend, desarrolló el bounded context Payroll, implementando la gestión de boletas de pago y sus vistas de consulta y descarga para los usuarios. En el informe elaboró los wireframes de las 83 pantallas de 360 x 800dp y los mock-ups sobre el sistema de diseño en Figma, y organizó la evidencia de commits de los tres repositorios del Sprint 1.<br>**AV2:** Aprendió Flutter y Dart para portar el bounded context Payroll a la aplicación multiplataforma, respetando la misma arquitectura por capas de la aplicación nativa: carga y validación de boletas, publicación del periodo, estado de pago por área y consulta de boletas propias. Como feature de aprendizaje autónomo, aprendió a usar el paquete local_auth para verificar la identidad del colaborador con huella, rostro o el bloqueo del dispositivo antes de mostrar su remuneración. En el informe consolidó la evidencia del Sprint 2 y organizó el Sprint Backlog 2 en Trello.<br>**TB2:** Participó como colaborador en la definición de las propuestas de mejora del Sprint 3, aportando ideas para Payroll y la vista del colaborador a partir de lo que aprendió al implementar ese bounded context en los Sprints anteriores, y revisó que las mejoras propuestas respondieran a los problemas de la evaluación heurística.<br>**Galvez Meza, Salym Pool**<br>**AV1:** Aprendió a construir un Competitive Analysis Landscape y un análisis FODA orientado a la competencia para sustentar la propuesta de valor del producto. Estudió la definición de un Ubiquitous Language y lo consolidó con los términos del negocio en inglés y su glosa en español. Adquirió el manejo de la notación de diagramas de clases UML con especificación de scope y multiplicidad, y de diagramas de diseño de base de datos con constraints, aplicándolos a los siete bounded contexts.<br>**TB1:** Para la elaboración del backend y frontend, desarrolló los bounded contexts Wellbeing y Benefits, implementando la gestión de indicadores ambientales, beneficios y saldo de vacaciones, junto con sus respectivas interfaces. En el informe aprendió a descomponer las User Stories en tasks por capa para armar el Sprint Backlog, a escribir pruebas unitarias con JUnit sobre las reglas de negocio de mayor riesgo y a redactar Acceptance Tests en Gherkin. También elaboró los user flows, el prototipo navegable en Figma y el diseño de las sesiones de validación.<br>**AV2:** Aprendió Flutter y Dart para portar el bounded context Benefits a la aplicación multiplataforma, incluida una caché local del saldo de vacaciones para mostrarlo aunque falle la conexión. En el RESTful API aprendió a exponer un endpoint de salud que verifica la conexión con la base de datos y responde a GET y HEAD, de modo que el servicio desplegado pueda monitorearse.<br>**TB2:** Mejoró Benefits en la aplicación Flutter: el modo sin conexión ahora solo se activa cuando el servidor no responde, las fechas usan el reloj de días hábiles de Lima, se agregó pull to refresh y los avisos se anuncian a los lectores de pantalla. Además, aprendió a escribir 51 pruebas de los casos de uso de Benefits y del repositorio sin conexión usando fakes, y los criterios de aceptación en Gherkin de US37 a US42.<br>**Vasquez Llave, Oscar Lizandro**<br>**AV1:** Estudió y aplicó la técnica de las 5W y 2H para delimitar el problema, y el Lean UX Process de la tercera edición para elaborar el Problem Statement bajo la plantilla de brand new initiative, los cinco tipos de Assumptions, los Hypothesis Statements y el Lean UX Canvas. Investigó de forma autónoma las alternativas de desarrollo móvil nativo y cross-platform, y sustentó con literatura académica la elección del stack declarado en las restricciones tecnológicas del proyecto.<br>**TB1:** Para la elaboración del backend y frontend, desarrolló el bounded context Workspace, implementando la gestión de colaboradores, áreas, posiciones, documentos y organigrama, así como sus pantallas de administración y autogestión. En el informe consolidó el sistema de diseño sobre Material Design 3 (tipografía, colores con verificación de contraste WCAG 2.1 y retícula de 8dp), construyó y publicó el Landing Page con selector de idioma y navegación accesible, y planificó el Sprint 1 con la matriz de líderes y colaboradores.<br>**AV2:** Aprendió a estructurar una aplicación Flutter desde cero: inyección de dependencias, proveedor de sesión, navegación por rol con una pila independiente por pestaña y un sistema de diseño propio, que sirvió de base al resto del equipo. Portó Workspace y el panel de Recursos Humanos a Flutter. En la aplicación nativa completó la vista del colaborador con su panel de inicio y la pestaña de boletas, y unificó los componentes compartidos del sistema de diseño.<br>**TB2:** Aprendió a construir en Flutter un sistema de apariencia configurable, con paletas, fondos y tarjetas de vidrio guardados en el dispositivo, a proteger las boletas con `local_auth` y a armar un centro de notificaciones con los casos de uso de varios bounded contexts. En la aplicación nativa aplicó un sistema de diseño compartido y el ingreso con huella con credenciales cifradas por una llave ligada a la biometría, y configuró un workflow de GitHub Actions para compilar la versión de iOS.<br><br> | **AV1:** El equipo verificó que el desarrollo de una solución móvil bajo Domain-Driven Design exige incorporar conocimientos que no formaban parte de su formación previa, y que ese aprendizaje debe ocurrir antes de escribir la primera línea de código. Las técnicas de Lean UX, EventStorming, C4 Model y el modelado táctico se estudiaron de forma autónoma a partir de fuentes especializadas y se aplicaron de inmediato sobre el dominio del proyecto, lo que permitió validar la comprensión en un contexto real en lugar de quedarse en la teoría. El equipo concluye que la actualización de conocimientos resulta más efectiva cuando se organiza alrededor de un artefacto concreto que debe producirse, porque obliga a resolver las ambigüedades que una lectura superficial deja pasar.<br><br>**TB1:** El desarrollo de los bounded contexts permitió aplicar los conocimientos de arquitectura, programación backend, persistencia y diseño frontend en funcionalidades completas. El equipo concluye que dividir el trabajo por contextos facilita la especialización y, al mismo tiempo, exige mantener contratos, reglas de negocio y criterios de interfaz coherentes para integrar el producto. La elaboración de los Capítulos III y IV mostró que repartir el informe por secciones obliga a cada integrante a aprender la técnica antes de documentarla: Information Architecture, wireframes y mock-ups, Swagger UI, JUnit y Gherkin se estudiaron y se aplicaron sobre el producto real. El equipo concluye que documentar lo que se construyó confirma qué se entendió y qué falta por aprender.<br><br>**AV2:** El Sprint 2 obligó al equipo a aprender una segunda tecnología móvil, Flutter con Dart, y a aplicarla de inmediato sobre los mismos bounded contexts ya validados en la aplicación nativa. Al mismo tiempo, la incorporación de IAM con JWT y de la paginación exigió estudiar seguridad y diseño de APIs. El equipo concluye que portar una solución ya entendida a una nueva tecnología es una forma efectiva de aprenderla, porque el dominio y las reglas de negocio ya están claros y el esfuerzo se concentra en la herramienta nueva.<br><br>**TB2:** El Sprint 3 llevó al equipo a incorporar prácticas que no había usado en los Sprints anteriores: pruebas automatizadas en la aplicación Flutter, criterios de aceptación en Gherkin guardados junto al código y un workflow de compilación en GitHub Actions. El equipo concluye que cerrar un producto no es solo agregar funcionalidades, sino asegurar con pruebas y con consistencia lo que ya se construyó.<br> |
| Reconoce la necesidad del aprendizaje permanente para el desempeño profesional y el desarrollo de proyectos en soluciones de software. | **Ávila De La Cruz, Darío Fabián**<br>**AV1:** Reconoció que los arquetipos construidos por inferencia carecen de sustento, lo que lo llevó a rehacer el análisis de entrevistas con porcentajes y a trazar cada característica de los User Personas hasta su origen en las respuestas registradas. Identificó la necesidad de mantenerse actualizado en métodos de investigación de usuarios para que los hallazgos sostengan las decisiones de producto.<br>**TB1:** Reconoció que implementar Attendance exige seguir aprendiendo sobre sincronización de marcaciones, cálculo de estados y presentación de información laboral de forma consistente entre backend y frontend. Las entrevistas de validación le mostraron que observaciones como reducir los textos secundarios o evitar términos técnicos solo aparecen al probar el producto con usuarios, por lo que reconoce que la evaluación con usuarios y con heurísticas debe repetirse en cada Sprint.<br>**AV2:** Reconoció que agregar seguridad por token cambia el contrato de todos los endpoints y obliga a ajustar ambas aplicaciones, por lo que debe seguir estudiando autenticación, autorización y manejo de sesiones expiradas. También reconoció que pasar de Kotlin a Flutter exige aprender un nuevo lenguaje y otro modelo de estado sin perder las reglas de negocio ya validadas.<br>**TB2:** Reconoció que validar con usuarios reales al final de cada iteración muestra necesidades que el equipo no había previsto, como aumentar el tamaño de la letra o registrar la asistencia desde la aplicación, por lo que seguirá aprendiendo técnicas de investigación de usuarios y de evaluación de usabilidad.<br>**Diaz Villalba, Diego Alonso**<br>**AV1:** Al modelar la arquitectura reconoció que su conocimiento previo de diagramas se limitaba a UML, y asumió el estudio de C4 Model como un nivel de abstracción distinto y complementario. Identificó que la evolución de las herramientas de modelado exige una actualización continua para poder comunicar decisiones de arquitectura a audiencias técnicas y no técnicas.<br>**TB1:** Reconoció que Request requiere aprender continuamente sobre workflows, validaciones, notificaciones y coordinación entre los roles solicitante y aprobador para mantener una experiencia coherente. Reconoció que el despliegue exige estudiar las reglas de cada plataforma antes de usarla: la exigencia de llave primaria en Aiven se descubrió tarde y obligó a corregir el esquema, así que seguirá aprendiendo sobre infraestructura y entrega continua.<br>**AV2:** Reconoció que la paginación cambió la forma en que las aplicaciones consumen los listados y que los cambios transversales del API deben planificarse antes de que las aplicaciones los usen. La evaluación heurística del Sprint 2 le mostró problemas que no se veían al programar, como pantallas sin integrar o una recuperación de acceso sin contacto real, por lo que seguirá evaluando el producto en cada Sprint.<br>**TB2:** Reconoció que las pruebas solo protegen lo que cubren y que en un equipo deben correr de forma automática en cada Pull Request, por lo que seguirá aprendiendo sobre integración continua con GitHub Actions y sobre pruebas de widgets y de integración en Flutter.<br><br>**Esquicha Alcántara, Diego Alonso**<br>**AV1:** Reconoció que la seguridad de la información que expone la solución no se resuelve con conocimientos generales, y asumió el estudio de los controles del OWASP Mobile Application Security Verification Standard para sustentar las decisiones de almacenamiento cifrado y autenticación del contexto de identidad. Identificó que el desarrollo seguro demanda una actualización permanente frente a la aparición de nuevas vulnerabilidades.<br>**TB1:** Reconoció que Payroll requiere mantenerse actualizado en protección de documentos, control de acceso y manejo de información sensible durante todo el ciclo de desarrollo. Reconoció que mantener la coherencia entre los wireframes, los mock-ups y la aplicación implementada exige seguir aprendiendo del sistema de diseño y de la accesibilidad, porque el diseño se ajusta al pasar a código.<br>**AV2:** Reconoció que llevar una misma funcionalidad a otra plataforma exige aprender sus propios patrones sin cambiar las reglas de negocio, y que la verificación biométrica debe seguir estudiándose para extenderla al inicio de sesión. Al revisar la calificación del TB1 reconoció que la evidencia en dispositivo físico y la concordancia con los User Flows son tan importantes como el código, y que debe seguir aprendiendo a demostrar lo que construye.<br>**TB2:** Reconoció que proponer mejoras a partir de una evaluación heurística exige conocer las pautas de usabilidad y accesibilidad de cada plataforma, y que debe seguir aprendiendo sobre pruebas automatizadas para respaldar su propio bounded context, como lo hicieron sus compañeros con Request, Workspace y Benefits.<br>**Galvez Meza, Salym Pool**<br>**AV1:** Reconoció que el diseño de la persistencia no puede derivarse de forma mecánica del modelo de dominio, y estudió cómo un agregado se traduce en tablas, constraints y relaciones sin perder sus invariantes. Identificó que la separación entre el esquema del servidor y el esquema local del dispositivo es una decisión de diseño propia del desarrollo móvil que debe seguir estudiando.<br>**TB1:** Reconoció que Wellbeing y Benefits requieren aprender de manera continua sobre integración de mediciones, clasificación de indicadores, reglas de saldo y visualización accesible de datos para los usuarios. Reconoció que escribir pruebas y user flows exige seguir aprendiendo, porque cada regla de negocio nueva (saldo de vacaciones, umbrales ambientales) cambia los casos que hay que cubrir y las condiciones que decide el sistema.<br>**AV2:** Reconoció que un servicio desplegado necesita monitorearse para saber si está disponible, y que el uso sin conexión de una aplicación móvil exige decidir qué datos guardar localmente y por cuánto tiempo. Seguirá aprendiendo sobre disponibilidad, caché local y sincronización para completar Wellbeing en Flutter en el Sprint 3.<br>**TB2:** Reconoció que el modo sin conexión y la accesibilidad deben probarse en situaciones reales, como una red inestable o un lector de pantalla, y que debe seguir aprendiendo sobre pruebas de integración y sobre las pautas de accesibilidad de Android.<br><br>**Vasquez Llave, Oscar Lizandro**<br>**AV1:** Reconoció que el requisito de incorporar un feature de aprendizaje autónomo exige evaluar tecnologías no abordadas en clase con criterio propio, y no adoptar la primera alternativa disponible. Investigó las opciones de autenticación biométrica en Android y en Flutter, contrastó sus diferencias técnicas y documentó la justificación de la elección, asumiendo que esa capacidad de evaluar e integrar tecnología nueva será permanente en su ejercicio profesional.<br>**TB1:** Reconoció que Workspace exige actualizarse continuamente en gestión de perfiles, jerarquías, documentos y sincronización de datos para sostener una experiencia consistente entre la administración y la autogestión. Reconoció que el Landing Page debe evolucionar con la retroalimentación de los usuarios (menos texto secundario, un botón claro para solicitar una demo) y que debe seguir aprendiendo sobre accesibilidad y SEO para mejorarlo.<br>**AV2:** Reconoció que la base de una aplicación condiciona el trabajo de todo el equipo, por lo que debe seguir aprendiendo sobre arquitectura de aplicaciones Flutter y sistemas de diseño reutilizables. También reconoció que mantener la misma navegación en la aplicación nativa y en la aplicación Flutter exige revisar ambas de forma continua, como mostró la evaluación heurística del Sprint 2.<br>**TB2:** Reconoció que mantener la misma experiencia en dos aplicaciones exige un sistema de diseño compartido y revisar la consistencia en cada cambio, y que funciones como la biometría dependen de permisos y configuraciones de cada plataforma que debe seguir estudiando.<br><br> | **AV1:** El equipo constató que el alcance del proyecto obligó a cada integrante a identificar por sí mismo qué le faltaba saber antes de poder avanzar, y que ese diagnóstico fue tan determinante como el estudio posterior. Las decisiones que se tomaron sin conocimiento suficiente, como la primera versión del análisis de entrevistas o la delimitación inicial del dominio, tuvieron que rehacerse, lo que evidenció el costo de suponer en lugar de aprender. El equipo concluye que el aprendizaje permanente no es una recomendación general sino una condición operativa del desarrollo de software, porque el stack, las técnicas de modelado y los estándares de seguridad cambian a un ritmo que ninguna formación inicial puede cubrir por completo.<br><br>**TB1:** La implementación confirmó que el aprendizaje continúa durante la construcción y no termina con el diseño. El equipo concluye que cada bounded context presenta retos propios de dominio, integración y experiencia de usuario, por lo que la actualización permanente y la revisión entre integrantes son necesarias para entregar funcionalidades backend y frontend confiables. Las entrevistas de validación y la evaluación heurística de la versión del Sprint 1 (cuatro problemas, de severidad 1 a 3) mostraron que el aprendizaje continúa después de entregar una versión, porque los usuarios detectan lo que el equipo ya no ve. El equipo concluye que revisar el producto con usuarios y con heurísticas en cada Sprint es parte del aprendizaje permanente.<br><br>**AV2:** La revisión de la calificación del TB1 y la evaluación heurística de la versión del Sprint 2 mostraron que siempre queda algo por mejorar: evidenciar la aplicación en un dispositivo físico, cumplir los User Flows de mayor prioridad y terminar las pantallas pendientes en Flutter. El equipo concluye que el aprendizaje permanente incluye revisar cada entrega contra lo que se espera de ella y llevar lo aprendido al siguiente Sprint, por lo que en el Sprint 3 completará Wellbeing en Flutter, las notificaciones y la distribución por Firebase App Distribution.<br><br>**TB2:** La evaluación heurística del Sprint 2 y los comentarios del docente sobre el AV2 mostraron que los detalles de presentación, como una sección vacía, un control que no funciona o una imagen cortada, afectan la percepción del producto tanto como sus funcionalidades. El equipo reconoce que debe seguir aprendiendo sobre pruebas, integración continua y distribución de aplicaciones para trabajar como en un entorno profesional.<br> |

<div style="page-break-after: always;"></div>

# Contenido

- [Registro de Versiones del Informe](#registro-de-versiones-del-informe)
- [Project Report Collaboration Insights](#project-report-collaboration-insights)
- [Student Outcome](#student-outcome)
- [Contenido](#contenido)
- [Objetivos SMART](#objetivos-smart)
  - [1. Objetivos SMART: Darío Ávila De La Cruz (u202412270)](#1-objetivos-smart-darío-ávila-de-la-cruz-u202412270)
  - [2. Objetivos SMART: Diego Alonso Díaz Villalba (u202412663)](#2-objetivos-smart-diego-alonso-díaz-villalba-u202412663)
  - [3. Objetivos SMART: Salym Pool Gálvez Meza (u202419655)](#3-objetivos-smart-salym-pool-gálvez-meza-u202419655)
  - [4. Objetivos SMART: Oscar Lizandro Vasquez Llave (u202410478)](#4-objetivos-smart-oscar-lizandro-vasquez-llave-u202410478)
  - [5. Objetivos SMART: Diego Alonso Esquicha Alcántara (u202411799)](#5-objetivos-smart-diego-alonso-esquicha-alcántara-u202411799)
- [Capítulo I: Presentación](#capítulo-i-presentación)
  - [1.1. Startup Profile](#11-startup-profile)
    - [1.1.1. Descripción de la Startup](#111-descripción-de-la-startup)
    - [1.1.2. Perfiles de integrantes del equipo](#112-perfiles-de-integrantes-del-equipo)
  - [1.2. Solution Profile](#12-solution-profile)
    - [1.2.1. Antecedentes y problemática](#121-antecedentes-y-problemática)
    - [1.2.2. Lean UX Process](#122-lean-ux-process)
      - [1.2.2.1. Lean UX Problem Statements](#1221-lean-ux-problem-statements)
      - [1.2.2.2. Lean UX Assumptions](#1222-lean-ux-assumptions)
      - [1.2.2.3. Lean UX Hypothesis Statements](#1223-lean-ux-hypothesis-statements)
      - [1.2.2.4. Lean UX Canvas](#1224-lean-ux-canvas)
  - [1.3. Segmentos objetivo](#13-segmentos-objetivo)
- [Capítulo II: Requirements Development and Software Solution Design](#capítulo-ii-requirements-development-and-software-solution-design)
  - [2.1. Competidores](#21-competidores)
    - [2.1.1. Análisis competitivo](#211-análisis-competitivo)
    - [2.1.2. Estrategias y tácticas frente a competidores](#212-estrategias-y-tácticas-frente-a-competidores)
  - [2.2. Entrevistas](#22-entrevistas)
    - [2.2.1. Diseño de entrevistas](#221-diseño-de-entrevistas)
    - [2.2.2. Registro de entrevistas](#222-registro-de-entrevistas)
    - [2.2.3. Análisis de entrevistas](#223-análisis-de-entrevistas)
  - [2.3. Needfinding](#23-needfinding)
    - [2.3.1. User Personas](#231-user-personas)
    - [2.3.2. User Task Matrix](#232-user-task-matrix)
    - [2.3.3. User Journey Mapping](#233-user-journey-mapping)
    - [2.3.4. Empathy Mapping](#234-empathy-mapping)
    - [2.3.5. Big Picture Event Storming](#235-big-picture-event-storming)
    - [2.3.6. Ubiquitous Language](#236-ubiquitous-language)
  - [2.4. Requirements specification](#24-requirements-specification)
    - [2.4.1. User Stories](#241-user-stories)
    - [2.4.2. Impact Mapping](#242-impact-mapping)
    - [2.4.3. Product Backlog](#243-product-backlog)
  - [2.5. Strategic-Level Domain-Driven Design](#25-strategic-level-domain-driven-design)
    - [2.5.1. EventStorming](#251-eventstorming)
      - [2.5.1.1. Candidate Context Discovery](#2511-candidate-context-discovery)
      - [2.5.1.2. Domain Message Flows Modeling](#2512-domain-message-flows-modeling)
      - [2.5.1.3. Bounded Context Canvases](#2513-bounded-context-canvases)
    - [2.5.2. Context Mapping](#252-context-mapping)
    - [2.5.3. Software Architecture](#253-software-architecture)
      - [2.5.3.1. Software Architecture Context Level Diagrams](#2531-software-architecture-context-level-diagrams)
      - [2.5.3.2. Software Architecture Container Level Diagrams](#2532-software-architecture-container-level-diagrams)
      - [2.5.3.3. Software Architecture Deployment Diagrams](#2533-software-architecture-deployment-diagrams)
  - [2.6. Tactical-Level Domain-Driven Design](#26-tactical-level-domain-driven-design)
    - [2.6.1. Bounded Context: IAM](#261-bounded-context-iam)
      - [2.6.1.1. Domain Layer](#2611-domain-layer)
      - [2.6.1.2. Interface Layer](#2612-interface-layer)
      - [2.6.1.3. Application Layer](#2613-application-layer)
      - [2.6.1.4. Infrastructure Layer](#2614-infrastructure-layer)
      - [2.6.1.5. Bounded Context Software Architecture Component Level Diagrams](#2615-bounded-context-software-architecture-component-level-diagrams)
      - [2.6.1.6. Bounded Context Software Architecture Code Level Diagrams](#2616-bounded-context-software-architecture-code-level-diagrams)
        - [2.6.1.6.1. Bounded Context Domain Layer Class Diagrams](#26161-bounded-context-domain-layer-class-diagrams)
        - [2.6.1.6.2. Bounded Context Database Design Diagram](#26162-bounded-context-database-design-diagram)
    - [2.6.2. Bounded Context: Workspace](#262-bounded-context-workspace)
      - [2.6.2.1. Domain Layer](#2621-domain-layer)
      - [2.6.2.2. Interface Layer](#2622-interface-layer)
      - [2.6.2.3. Application Layer](#2623-application-layer)
      - [2.6.2.4. Infrastructure Layer](#2624-infrastructure-layer)
      - [2.6.2.5. Bounded Context Software Architecture Component Level Diagrams](#2625-bounded-context-software-architecture-component-level-diagrams)
      - [2.6.2.6. Bounded Context Software Architecture Code Level Diagrams](#2626-bounded-context-software-architecture-code-level-diagrams)
        - [2.6.2.6.1. Bounded Context Domain Layer Class Diagrams](#26261-bounded-context-domain-layer-class-diagrams)
        - [2.6.2.6.2. Bounded Context Database Design Diagram](#26262-bounded-context-database-design-diagram)
    - [2.6.3. Bounded Context: Attendance](#263-bounded-context-attendance)
      - [2.6.3.1. Domain Layer](#2631-domain-layer)
      - [2.6.3.2. Interface Layer](#2632-interface-layer)
      - [2.6.3.3. Application Layer](#2633-application-layer)
      - [2.6.3.4. Infrastructure Layer](#2634-infrastructure-layer)
      - [2.6.3.5. Bounded Context Software Architecture Component Level Diagrams](#2635-bounded-context-software-architecture-component-level-diagrams)
      - [2.6.3.6. Bounded Context Software Architecture Code Level Diagrams](#2636-bounded-context-software-architecture-code-level-diagrams)
        - [2.6.3.6.1. Bounded Context Domain Layer Class Diagrams](#26361-bounded-context-domain-layer-class-diagrams)
        - [2.6.3.6.2. Bounded Context Database Design Diagram](#26362-bounded-context-database-design-diagram)
    - [2.6.4. Bounded Context: Request](#264-bounded-context-request)
      - [2.6.4.1. Domain Layer](#2641-domain-layer)
      - [2.6.4.2. Interface Layer](#2642-interface-layer)
      - [2.6.4.3. Application Layer](#2643-application-layer)
      - [2.6.4.4. Infrastructure Layer](#2644-infrastructure-layer)
      - [2.6.4.5. Bounded Context Software Architecture Component Level Diagrams](#2645-bounded-context-software-architecture-component-level-diagrams)
      - [2.6.4.6. Bounded Context Software Architecture Code Level Diagrams](#2646-bounded-context-software-architecture-code-level-diagrams)
        - [2.6.4.6.1. Bounded Context Domain Layer Class Diagrams](#26461-bounded-context-domain-layer-class-diagrams)
        - [2.6.4.6.2. Bounded Context Database Design Diagram](#26462-bounded-context-database-design-diagram)
    - [2.6.5. Bounded Context: Benefits](#265-bounded-context-benefits)
      - [2.6.5.1. Domain Layer](#2651-domain-layer)
      - [2.6.5.2. Interface Layer](#2652-interface-layer)
      - [2.6.5.3. Application Layer](#2653-application-layer)
      - [2.6.5.4. Infrastructure Layer](#2654-infrastructure-layer)
      - [2.6.5.5. Bounded Context Software Architecture Component Level Diagrams](#2655-bounded-context-software-architecture-component-level-diagrams)
      - [2.6.5.6. Bounded Context Software Architecture Code Level Diagrams](#2656-bounded-context-software-architecture-code-level-diagrams)
        - [2.6.5.6.1. Bounded Context Domain Layer Class Diagrams](#26561-bounded-context-domain-layer-class-diagrams)
        - [2.6.5.6.2. Bounded Context Database Design Diagram](#26562-bounded-context-database-design-diagram)
    - [2.6.6. Bounded Context: Payroll](#266-bounded-context-payroll)
      - [2.6.6.1. Domain Layer](#2661-domain-layer)
      - [2.6.6.2. Interface Layer](#2662-interface-layer)
      - [2.6.6.3. Application Layer](#2663-application-layer)
      - [2.6.6.4. Infrastructure Layer](#2664-infrastructure-layer)
      - [2.6.6.5. Bounded Context Software Architecture Component Level Diagrams](#2665-bounded-context-software-architecture-component-level-diagrams)
      - [2.6.6.6. Bounded Context Software Architecture Code Level Diagrams](#2666-bounded-context-software-architecture-code-level-diagrams)
        - [2.6.6.6.1. Bounded Context Domain Layer Class Diagrams](#26661-bounded-context-domain-layer-class-diagrams)
        - [2.6.6.6.2. Bounded Context Database Design Diagram](#26662-bounded-context-database-design-diagram)
    - [2.6.7. Bounded Context: Wellbeing](#267-bounded-context-wellbeing)
      - [2.6.7.1. Domain Layer](#2671-domain-layer)
      - [2.6.7.2. Interface Layer](#2672-interface-layer)
      - [2.6.7.3. Application Layer](#2673-application-layer)
      - [2.6.7.4. Infrastructure Layer](#2674-infrastructure-layer)
      - [2.6.7.5. Bounded Context Software Architecture Component Level Diagrams](#2675-bounded-context-software-architecture-component-level-diagrams)
      - [2.6.7.6. Bounded Context Software Architecture Code Level Diagrams](#2676-bounded-context-software-architecture-code-level-diagrams)
        - [2.6.7.6.1. Bounded Context Domain Layer Class Diagrams](#26761-bounded-context-domain-layer-class-diagrams)
        - [2.6.7.6.2. Bounded Context Database Design Diagram](#26762-bounded-context-database-design-diagram)
- [Capítulo III: Solution UI/UX Design](#capítulo-iii-solution-uiux-design)
  - [3.1. Product design](#31-product-design)
    - [3.1.1. Style Guidelines](#311-style-guidelines)
      - [3.1.1.1. General Style Guidelines](#3111-general-style-guidelines)
    - [3.1.2. Information Architecture](#312-information-architecture)
      - [3.1.2.1. Organization Systems](#3121-organization-systems)
      - [3.1.2.2. Labelling Systems](#3122-labelling-systems)
      - [3.1.2.3. SEO Tags and Meta Tags](#3123-seo-tags-and-meta-tags)
      - [3.1.2.4. Searching Systems](#3124-searching-systems)
      - [3.1.2.5. Navigation Systems](#3125-navigation-systems)
    - [3.1.3. Landing Page UI Design](#313-landing-page-ui-design)
      - [3.1.3.1. Landing Page Wireframe](#3131-landing-page-wireframe)
      - [3.1.3.2. Landing Page Mock-up](#3132-landing-page-mock-up)
    - [3.1.4. Mobile Applications UX/UI Design](#314-mobile-applications-uxui-design)
      - [3.1.4.1. Mobile Applications Wireframes](#3141-mobile-applications-wireframes)
      - [3.1.4.2. Mobile Applications Wireflow Diagrams](#3142-mobile-applications-wireflow-diagrams)
      - [3.1.4.3. Mobile Applications Mock-ups](#3143-mobile-applications-mock-ups)
      - [3.1.4.4. Mobile Applications User Flow Diagrams](#3144-mobile-applications-user-flow-diagrams)
      - [3.1.4.5. Mobile Applications Prototyping](#3145-mobile-applications-prototyping)
- [Capítulo IV: Product Implementation \& Validation](#capítulo-iv-product-implementation--validation)
  - [4.1. Software Configuration Management](#41-software-configuration-management)
    - [4.1.1. Software Development Environment Configuration](#411-software-development-environment-configuration)
    - [4.1.2. Source Code Management](#412-source-code-management)
    - [4.1.3. Source Code Style Guide \& Conventions](#413-source-code-style-guide--conventions)
    - [4.1.4. Software Deployment Configuration](#414-software-deployment-configuration)
  - [4.2. Landing Page \& Mobile Application Implementation](#42-landing-page--mobile-application-implementation)
    - [4.2.1. Sprint 1](#421-sprint-1)
      - [4.2.1.1. Sprint Planning 1](#4211-sprint-planning-1)
      - [4.2.1.2. Aspect Leaders and Collaborators](#4212-aspect-leaders-and-collaborators)
      - [4.2.1.3. Sprint Backlog 1](#4213-sprint-backlog-1)
      - [4.2.1.4. Development Evidence for Sprint Review](#4214-development-evidence-for-sprint-review)
      - [4.2.1.5. Testing Suite Evidence for Sprint Review](#4215-testing-suite-evidence-for-sprint-review)
      - [4.2.1.6. Execution Evidence for Sprint Review](#4216-execution-evidence-for-sprint-review)
      - [4.2.1.7. Services Documentation Evidence for Sprint Review](#4217-services-documentation-evidence-for-sprint-review)
      - [4.2.1.8. Software Deployment Evidence for Sprint Review](#4218-software-deployment-evidence-for-sprint-review)
      - [4.2.1.9. Team Collaboration Insights during Sprint](#4219-team-collaboration-insights-during-sprint)
    - [4.2.2. Sprint 2](#422-sprint-2)
      - [4.2.2.1. Sprint Planning 2](#4221-sprint-planning-2)
      - [4.2.2.2. Aspect Leaders and Collaborators](#4222-aspect-leaders-and-collaborators)
      - [4.2.2.3. Sprint Backlog 2](#4223-sprint-backlog-2)
      - [4.2.2.4. Development Evidence for Sprint Review](#4224-development-evidence-for-sprint-review)
      - [4.2.2.5. Testing Suite Evidence for Sprint Review](#4225-testing-suite-evidence-for-sprint-review)
      - [4.2.2.6. Execution Evidence for Sprint Review](#4226-execution-evidence-for-sprint-review)
      - [4.2.2.7. Services Documentation Evidence for Sprint Review](#4227-services-documentation-evidence-for-sprint-review)
      - [4.2.2.8. Software Deployment Evidence for Sprint Review](#4228-software-deployment-evidence-for-sprint-review)
      - [4.2.2.9. Team Collaboration Insights during Sprint](#4229-team-collaboration-insights-during-sprint)
    - [4.2.3. Sprint 3](#423-sprint-3)
      - [4.2.3.1. Sprint Planning 3](#4231-sprint-planning-3)
      - [4.2.3.2. Aspect Leaders and Collaborators](#4232-aspect-leaders-and-collaborators)
      - [4.2.3.3. Sprint Backlog 3](#4233-sprint-backlog-3)
      - [4.2.3.4. Development Evidence for Sprint Review](#4234-development-evidence-for-sprint-review)
      - [4.2.3.5. Testing Suite Evidence for Sprint Review](#4235-testing-suite-evidence-for-sprint-review)
      - [4.2.3.6. Execution Evidence for Sprint Review](#4236-execution-evidence-for-sprint-review)
      - [4.2.3.7. Services Documentation Evidence for Sprint Review](#4237-services-documentation-evidence-for-sprint-review)
      - [4.2.3.8. Software Deployment Evidence for Sprint Review](#4238-software-deployment-evidence-for-sprint-review)
      - [4.2.3.9. Team Collaboration Insights during Sprint](#4239-team-collaboration-insights-during-sprint)
  - [4.3. Validation Interviews](#43-validation-interviews)
    - [4.3.1. Diseño de Entrevistas](#431-diseño-de-entrevistas)
    - [4.3.2. Registro de Entrevistas](#432-registro-de-entrevistas)
    - [4.3.3. Evaluaciones según heurísticas](#433-evaluaciones-según-heurísticas)
- [Conclusiones y recomendaciones](#conclusiones-y-recomendaciones)
- [Video App Validation](#video-app-validation)
- [Video About-the-Product](#video-about-the-product)
- [Video About-the-Team](#video-about-the-team)
- [Glosario](#glosario)
- [Bibliografía](#bibliografía)

<div style="page-break-after: always;"></div>

# Objetivos SMART

**Plan de Desarrollo Profesional Post-Graduación**

Esta sección presenta el plan de crecimiento profesional continuo para cada integrante del equipo de trabajo, ubicado a continuación del área de *Student Outcome*. Los objetivos han sido estructurados siguiendo la metodología **SMART** (*Specific, Measurable, Attainable, Relevant, Time-bound*), con el propósito de reflejar de forma clara y medible cómo cada integrante planea alcanzar un desarrollo profesional sostenible tras culminar la carrera de Ingeniería de Software.

## 1. Objetivos SMART: Darío Ávila De La Cruz (u202412270)

**Carrera: Ingeniería de Software**
**Perfil Profesional**
Estudiante universitario de Ingeniería de Software con formación en desarrollo de soluciones técnicas eficientes y adaptables utilizando lenguajes de programación como C++ y Python. Destaca por su capacidad de escucha activa para alinear los objetivos del proyecto con las necesidades del equipo y clientes, integrando perspectivas innovadoras. Cuenta con gran adaptabilidad y flexibilidad ante cambios de requerimientos o prioridades durante el ciclo de vida del desarrollo de software.

**Plan de desarrollo**
El plan parte de acreditar formalmente el dominio de Python que ya practica, lo utiliza como respaldo para la postulación a puestos de backend, y a mediano plazo lo extiende hacia el diseño de servicios en la nube, que es el entorno donde hoy se despliega ese tipo de desarrollo.

**Objetivos SMART Post-Graduación**
* **Objetivo SMART 1. Especialización en Backend y Python:**

Obtener la certificación PCAP, Certified Associate in Python Programming, del Python Institute, dentro de los 6 meses posteriores a la graduación, dedicando 10 horas semanales a estudio y resolución de ejercicios, y aprobando el examen oficial cuyo umbral mínimo es 70%.

* **Objetivo SMART 2. Inserción Laboral en Desarrollo C++/Python:**

Conseguir un puesto de Desarrollador de Software Junior orientado a backend o algoritmos dentro de los 4 meses posteriores a la graduación, sosteniendo un promedio de 5 postulaciones semanales a vacantes de C++ o Python y publicando previamente 2 repositorios propios documentados que resuelvan problemas algorítmicos.

* **Objetivo SMART 3. Especialización en servicios en la nube**

Obtener la certificación AWS Certified Developer \- Associate dentro de los 18 meses posteriores a la graduación, destinando 6 horas semanales de preparación y alcanzando al menos el puntaje mínimo de aprobación de 720 sobre 1000 que establece el proveedor.

**Matriz de Criterios SMART**
| Criterio | Objetivo 1. Certificación PCAP | Objetivo 2 (Trabajo Developer) | Objetivo 3. Certificación AWS |
| :---- | :---- | :---- | :---- |
| **S (Específico)** | Certificación PCAP del Python Institute. | Conseguir el puesto de Desarrollador Junior Backend en C++/Python. | Certificación AWS Certified Developer \- Associate. |
| **M (Medible)** | Aprobar el examen oficial con 70% o más. | 5 postulaciones semanales y 2 proyectos en GitHub. | Puntaje de 720 sobre 1000 o superior. |
| **A (Alcanzable)** | 10 horas semanales durante 6 meses, sobre una base previa de Python ya trabajada en la carrera. | El perfil de egresado con portafolio propio cubre los requisitos de una vacante junior. | 6 horas semanales sostenidas, partiendo de la base de programación ya certificada en el objetivo 1. |
| **R (Relevante)** | Acredita ante el mercado el lenguaje que domina. | Convierte la formación en experiencia profesional remunerada. | Extiende el perfil hacia el entorno donde se despliegan los servicios que construye. |
| **T (Temporal)** | 6 meses posteriores a la graduación. | 4 meses posteriores a la graduación. | 18 meses posteriores a la graduación. |

## 2. Objetivos SMART: Diego Alonso Díaz Villalba (u202412663)

**Carrera: Ingeniería de Software**
**Perfil Profesional**
Estudiante universitario de Ingeniería de Software con formación previa en Psicología, lo que le otorga una perspectiva integral para conectar las necesidades humanas con soluciones tecnológicas. Cuenta con competencias en conducción de entrevistas, toma de decisiones fundamentadas e identificación de requerimientos mediante la observación y escucha activa. Se especializa en diseño de software, Experiencia de Usuario (UX), Interfaz de Usuario (UI) y usabilidad.

**Plan de desarrollo**
El plan consolida el perfil híbrido de psicología y diseño de software mediante una credencial reconocida en UX, la respalda con un portafolio de casos reales para la inserción laboral, y a mediano plazo incorpora la investigación de usuarios con métodos cuantitativos, que es la competencia que diferencia a un diseñador de un investigador de producto.

**Objetivos SMART Post-Graduación**
* **Objetivo SMART 1. Certificación Profesional UX/UI:**

Obtener el Google UX Design Professional Certificate dentro de los 6 meses posteriores a la graduación, dedicando 8 horas semanales al desarrollo de los siete cursos que lo componen y completando los tres proyectos de portafolio que exige el programa.

* **Objetivo SMART 2. Inserción Laboral en UX/UI y Requerimientos:**

Conseguir un puesto de UX/UI Designer Junior o Analista de Requerimientos dentro de los 4 meses posteriores a la graduación, publicando previamente un portafolio en Behance o Figma con 3 casos de estudio que documenten el proceso completo desde la investigación hasta el prototipo, y sosteniendo 5 postulaciones semanales.

* **Objetivo SMART 3. Investigación de usuarios con métodos mixtos**

Conducir y documentar, dentro de los 18 meses posteriores a la graduación, al menos 3 estudios de usabilidad con usuarios reales que combinen entrevistas con métricas cuantitativas de tarea, publicando sus hallazgos como casos de estudio y alcanzando en cada uno una muestra mínima de 5 participantes por segmento evaluado.

**Matriz de Criterios SMART**
| Criterio | Objetivo 1. Certificación UX | Objetivo 2. Empleo UX/UI | Objetivo 3. Investigación de usuarios |
| :---- | :---- | :---- | :---- |
| **S (Específico)** | Google UX Design Professional Certificate. | Puesto de UX/UI Designer Junior o Analista de Requerimientos. | Conducción documentada de estudios de usabilidad con métodos mixtos. |
| **M (Medible)** | Siete cursos aprobados y tres proyectos de portafolio completados. | Portafolio con 3 casos de estudio y 5 postulaciones semanales. | 3 estudios publicados, con 5 participantes como mínimo por segmento. |
| **A (Alcanzable)** | 8 horas semanales durante 6 meses, sobre su formación previa en Psicología y su experiencia conduciendo entrevistas. | Portafolio con 3 casos de estudio y 5 postulaciones semanales. | Aplica en el puesto obtenido en el objetivo 2 la técnica de entrevista que ya domina. |
| **R (Relevante)** | Acredita formalmente la especialidad que eligió. | Inicia la línea de carrera en usabilidad y experiencia de usuario. | Distingue su perfil del de un diseñador puramente visual. |
| **T (Temporal)** | 6 meses posteriores a la graduación. | 4 meses posteriores a la graduación. | 18 meses posteriores a la graduación. |

## 3. Objetivos SMART: Salym Pool Gálvez Meza (u202419655)

**Carrera: Ingeniería de Software**
**Perfil Profesional**
Estudiante universitario de Ingeniería de Software caracterizado por su enfoque proactivo, responsabilidad y adaptación a entornos dinámicos. Posee conocimientos en desarrollo web frontend (JavaScript, HTML, CSS), bases de datos y optimización de recursos con C++. Destaca por habilidades blandas como el pensamiento crítico y la escucha activa, aplicadas en el análisis de problemas complejos y la colaboración en equipos orientados a resultados.

**Plan de desarrollo**
El plan acredita primero el manejo de bases de datos relacionales, que es la base sobre la que se apoya el desarrollo web que ya practica, lo emplea para acceder a una posición full-stack, y a mediano plazo suma la capacidad de desplegar y operar lo que construye.

**Objetivos SMART Post-Graduación**
* **Objetivo SMART 1. Acreditación en bases de datos relacionales**

Obtener la certificación Oracle Certified Associate en MySQL o su equivalente vigente dentro de los 6 meses posteriores a la graduación, destinando 8 horas semanales a estudio y práctica de consultas, y aprobando el examen oficial con el puntaje mínimo que establece el proveedor.

* **Objetivo SMART 2. Inserción laboral en desarrollo web**

Conseguir un puesto de Desarrollador Web Junior, frontend o full-stack, dentro de los 4 meses posteriores a la graduación, habiendo desplegado previamente en un servicio público una aplicación web responsiva conectada a base de datos, con su repositorio documentado, y sosteniendo 5 postulaciones semanales.

* **Objetivo SMART 3. Capacidad de despliegue y operación**

Obtener la certificación AWS Certified Cloud Practitioner dentro de los 12 meses posteriores a la graduación y aplicar lo aprendido desplegando al menos 2 aplicaciones propias con integración continua automatizada, destinando 5 horas semanales de preparación.

**Matriz de Criterios SMART**
| Criterio | Objetivo 1. Certificación en bases de datos | Objetivo 2. Empleo web | Objetivo 3. Despliegue en la nube |
| :---- | :---- | :---- | :---- |
| **S (Específico)** | Certificación Oracle Certified Associate en MySQL. | Puesto de Desarrollador Web Junior frontend o full-stack. | Certificación AWS Cloud Practitioner y despliegue con integración continua. |
| **M (Medible)** | Aprobar el examen oficial con el puntaje mínimo del proveedor. | 1 aplicación desplegada y documentada, y 5 postulaciones semanales. | Certificación obtenida y 2 aplicaciones con integración continua funcionando. |
| **A (Alcanzable)** | 8 horas semanales durante 6 meses, sobre el manejo de bases de datos trabajado en la carrera. | La aplicación desplegada evidencia las tres capas ante un reclutador. | 5 horas semanales, con la práctica aplicada sobre proyectos propios ya existentes. |
| **R (Relevante)** | Respalda la capa de datos de las aplicaciones que desarrolla. | Permite ejercer las competencias de JavaScript, HTML, CSS y bases de datos. | Cierra el ciclo de desarrollo, del código al servicio en producción. |
| **T (Temporal)** | 6 meses posteriores a la graduación. | 4 meses posteriores a la graduación. | 12 meses posteriores a la graduación. |

## 4. Objetivos SMART: Oscar Lizandro Vasquez Llave (u202410478)

**Carrera: Ingeniería de Software**
**Perfil Profesional**
Estudiante universitario de Ingeniería de Software con formación en desarrollo de aplicaciones, diseño de interfaces de usuario y gestión de proyectos tecnológicos. Cuenta con conocimientos en HTML, CSS, JavaScript, C++, Figma y control de versiones con Git/GitHub. Se distingue por su iniciativa, capacidad para trabajar en equipos multidisciplinarios y constante motivación por resolver problemas técnicos de forma eficiente.

**Plan de desarrollo**
El plan combina las dos vertientes de su perfil. Acredita primero la competencia en gestión ágil, que es la que le permite coordinar equipos multidisciplinarios, la complementa con la inserción laboral en desarrollo de interfaces, y a mediano plazo suma el desarrollo móvil, que es la especialidad trabajada en este proyecto y la que amplía su alcance más allá del navegador.

**Objetivos SMART Post-Graduación**
* **Objetivo SMART 1. Acreditación en gestión ágil de proyectos**

Obtener la certificación Professional Scrum Master I de Scrum.org dentro de los 5 meses posteriores a la graduación, dedicando 6 horas semanales a estudio de la Guía Scrum y simulacros, y aprobando el examen oficial cuyo umbral mínimo es 85%.

* **Objetivo SMART 2. Inserción laboral en desarrollo de interfaces:**

Conseguir un puesto de Desarrollador Frontend Junior o UI Engineer dentro de los 4 meses posteriores a la graduación, habiendo publicado previamente 2 aplicaciones web interactivas con su repositorio documentado y su versión desplegada accesible, y sosteniendo 5 postulaciones semanales.

* **Objetivo SMART 3. Especialización en desarrollo móvil**

Publicar en Google Play, dentro de los 15 meses posteriores a la graduación, al menos 1 aplicación Android propia desarrollada con Kotlin, destinando 6 horas semanales al aprendizaje del ecosistema Android y alcanzando un mínimo de 100 instalaciones y una calificación promedio de 4 sobre 5.

**Matriz de Criterios SMART**
| Criterio | Objetivo 1. Certificación PSM I | Objetivo 2. Empleo frontend |
| :---- | :---- | :---- |
| **S (Específico)** | Certificación Professional Scrum Master I de Scrum.org. | Puesto de Desarrollador Frontend Junior o UI Engineer. |
| **M (Medible)** | Aprobar el examen oficial con 85% o más. | 2 aplicaciones desplegadas y documentadas, y 5 postulaciones semanales. |
| **A (Alcanzable)** | 6 horas semanales durante 5 meses, sobre la experiencia de coordinación adquirida en los trabajos de equipo de la carrera. | Su manejo de JavaScript, HTML, CSS, Figma y Git cubre el perfil de una vacante junior. |
| **R (Relevante)** | Acredita la vertiente de gestión de su perfil ante equipos multidisciplinarios. | Permite aplicar sus competencias de desarrollo web y diseño de interfaz. |
| **T (Temporal)** | 5 meses posteriores a la graduación. | 4 meses posteriores a la graduación. |

## 5. Objetivos SMART: Diego Alonso Esquicha Alcántara (u202411799)

**Carrera: Ingeniería de Software**
**Perfil Profesional**
Estudiante de Ingeniería de Software enfocado en el desarrollo de soluciones tecnológicas eficientes, escalables y seguras. Destaca por sus marcadas habilidades de liderazgo, comunicación proactiva y trabajo en equipo. Cuenta con conocimientos en C++, C#, sumado a formación en ciberseguridad, análisis de seguridad, fundamentos de seguridad informática y dominio de inglés intermedio. Es adaptable y está orientado a la resolución constante de problemas complejos.

**Plan de desarrollo**
El plan acredita primero los fundamentos de seguridad informática con una credencial de reconocimiento internacional, la aplica en una posición que combine desarrollo backend y seguridad, y a mediano plazo consolida el perfil de desarrollo seguro incorporando prácticas de seguridad al propio ciclo de construcción de software.

**Objetivos SMART Post-Graduación**
* **Objetivo SMART 1. Acreditación en fundamentos de seguridad**

Obtener la certificación CompTIA Security+ dentro de los 6 meses posteriores a la graduación, destinando 10 horas semanales a estudio de los dominios del examen y práctica en laboratorios de análisis de vulnerabilidades, y alcanzando el puntaje mínimo de aprobación de 750 sobre una escala de 100 a 900 que establece el proveedor.

* **Objetivo SMART 2. Inserción laboral en desarrollo seguro**

Conseguir un puesto de Desarrollador Backend Junior en C# o de Analista de Ciberseguridad Junior dentro de los 4 meses posteriores a la graduación, habiendo publicado previamente 1 proyecto propio en C# que documente de forma explícita las prácticas de codificación segura aplicadas, y sosteniendo 5 postulaciones semanales.

* **Objetivo SMART 3. Prácticas de seguridad en el ciclo de desarrollo**

Implementar y documentar, dentro de los 18 meses posteriores a la graduación, una cadena de integración continua que incorpore análisis estático de código y revisión automatizada de dependencias en al menos 2 proyectos, reduciendo a cero las vulnerabilidades de severidad alta y crítica reportadas por las herramientas en cada entrega.

**Matriz de Criterios SMART**
| Criterio | Objetivo 1. Certificación Security+ | Objetivo 2. Empleo backend o seguridad | Objetivo 3. Seguridad en el ciclo de desarrollo |
| :---- | :---- | :---- | :---- |
| **S (Específico)** | Certificación CompTIA Security+. | Puesto de Desarrollador Backend Junior en C# o Analista de Ciberseguridad Junior. | Cadena de integración continua con análisis estático y de dependencias. |
| **M (Medible)** | Puntaje de 750 sobre la escala de 100 a 900. | 1 proyecto con prácticas de codificación segura documentadas y 5 postulaciones semanales. | 2 proyectos con la cadena implementada y cero vulnerabilidades altas o críticas por entrega. |
| **A (Alcanzable)** | 10 horas semanales durante 6 meses, sobre su formación previa en fundamentos de seguridad informática. | Su manejo de C# junto con la base de seguridad cubre ambos perfiles de vacante. | 2 proyectos con la cadena implementada y cero vulnerabilidades altas o críticas por entrega. |
| **R (Relevante)** | Es la credencial de entrada reconocida en el mercado de seguridad. | Permite ejercer las dos vertientes de su perfil sin renunciar a ninguna. | Traduce el conocimiento de seguridad en una práctica verificable de desarrollo. |
| **T (Temporal)** | 6 meses posteriores a la graduación. | 4 meses posteriores a la graduación. | 18 meses posteriores a la graduación. |

<div style="page-break-after: always;"></div>

# Capítulo I: Presentación

## 1.1. Startup Profile

### 1.1.1. Descripción de la Startup

Somos Performily, una startup conformada por estudiantes de la Universidad Peruana de Ciencias Aplicadas (UPC). Esta iniciativa surge con el propósito de desarrollar soluciones tecnológicas orientadas a facilitar los procesos de gestión del vínculo laboral dentro de las organizaciones.

La razón de ser de nuestra startup radica en la necesidad de contar con herramientas que permitan a las personas gestionar de manera eficiente sus actividades y flujos de trabajo, lo cual favorece la mejora del clima laboral e impulsa un entorno productivo dentro de la organización. Nuestra meta es brindar a los usuarios una herramienta que les permita tener control práctico y accesible de las gestiones de diferentes áreas empresariales mediante soluciones digitales intuitivas.

Con Flowboard, Performily lleva esa propuesta al dispositivo que el colaborador ya tiene en el bolsillo. La decisión de construir el producto como una experiencia móvil no es un cambio de tecnología sino un cambio de alcance: buena parte del personal de una organización no dispone de una computadora corporativa durante su jornada, por lo que una plataforma que solo vive en el navegador de escritorio deja fuera precisamente al segmento que más depende del área de Recursos Humanos para conocer su propia información laboral.

**Misión:** Crear soluciones tecnológicas innovadoras que faciliten la gestión de personas en las organizaciones y promuevan la eficiencia laboral y la sostenibilidad, poniendo la información del vínculo laboral al alcance del colaborador desde su propio dispositivo móvil.

**Visión:** Consolidarnos hacia el año 2029 como una startup referente en soluciones móviles para la gestión de colaboradores y el impulso de la eficiencia en los procesos internos, para contribuir a una sociedad con entornos laborales más profesionales, transparentes y organizados.

### 1.1.2. Perfiles de integrantes del equipo

Los perfiles profesionales de los cinco integrantes se presentan mediante las Figuras 3 a 7, junto con la información académica y la descripción de sus competencias.

**Figura 3:** *Perfil de Darío Ávila De La Cruz*

<p align="center"><img src="assets/Chapter-1/perfil-dario.png" alt="Perfil de Darío Ávila De La Cruz" width="180" height="180" style="object-fit: cover;"></p>

*Nota.* Fotografía de perfil del integrante Darío Ávila De La Cruz. Elaboración propia.

**Figura 4:** *Perfil de Salym Galvez Meza*

<p align="center"><img src="assets/Chapter-1/perfil-salym.png" alt="Perfil de Salym Galvez Meza" width="180" height="180" style="object-fit: cover;"></p>

*Nota.* Fotografía de perfil del integrante Salym Galvez Meza. Elaboración propia.

**Figura 5:** *Perfil de Diego Alonso Esquicha Alcántara*

<p align="center"><img src="assets/Chapter-1/perfil-esquicha.png" alt="Perfil de Diego Alonso Esquicha Alcántara" width="180" height="180" style="object-fit: cover;"></p>

*Nota.* Fotografía de perfil del integrante Diego Alonso Esquicha Alcántara. Elaboración propia.

**Figura 6:** *Perfil de Oscar Lizandro Vasquez Llave*

<p align="center"><img src="assets/Chapter-1/perfil-oscar.png" alt="Perfil de Oscar Lizandro Vasquez Llave" width="180" height="180" style="object-fit: cover;"></p>

*Nota.* Fotografía de perfil del integrante Oscar Lizandro Vasquez Llave. Elaboración propia.

**Figura 7:** *Perfil de Diego Alonso Diaz Villalba*

<p align="center"><img src="assets/Chapter-1/perfil-diego.png" alt="Perfil de Diego Alonso Diaz Villalba" width="180" height="180" style="object-fit: cover;"></p>

*Nota.* Fotografía de perfil del integrante Diego Alonso Diaz Villalba. Elaboración propia.

| Integrante | Carrera | Perfil |
| :---- | :---- | :---- |
| Darío Ávila De La Cruz (u202412270) | Ingeniería de Software | Mi nombre es Darío Ávila, soy estudiante universitario de la carrera de Ingeniería de Software, cursando el 6.º ciclo. Cuento con conocimientos en lenguajes de programación C++ y Python, lo que me permite desarrollar soluciones técnicas eficientes y adaptables. Practico la escucha activa para comprender a fondo las necesidades tanto del equipo como de los clientes, asegurando que los objetivos se alineen con las expectativas. Además, busco soluciones innovadoras que integren distintas perspectivas, fomentando la colaboración y la creatividad. Soy flexible ante cambios inesperados en los proyectos, adaptándome rápidamente a nuevas prioridades o requerimientos. |
| Diego Alonso Diaz Villalba (u202412663) | Ingeniería de Software | Cuento con formación en Psicología y actualmente curso la carrera de Ingeniería de Software, lo que me permite integrar habilidades humanas con conocimientos técnicos. Tengo experiencia en la conducción de entrevistas, la identificación de necesidades mediante observación y escucha activa, así como en la toma de decisiones fundamentadas. Me interesa especialmente el diseño de software, con énfasis en el análisis de requerimientos, la experiencia de usuario (UX), la interfaz de usuario (UI) y la usabilidad de las aplicaciones. Me motiva crear soluciones tecnológicas que no solo sean funcionales, sino también intuitivas y accesibles para los usuarios. |
| Salym Pool Galvez Meza (u202419655) | Ingeniería de Software | Soy Salym Galvez, una persona con sólidas habilidades blandas como el pensamiento crítico y la escucha activa, lo que me permite analizar situaciones para encontrar soluciones efectivas y potenciar el trabajo en equipo. Me adapto con facilidad a distintos entornos, soy proactivo, responsable y orientado a resultados. En el aspecto técnico, cuento con conocimientos en C++ enfocados en la optimización de recursos, así como en el levantamiento de bases de datos y el desarrollo de sitios web utilizando JavaScript, HTML y CSS. Busco siempre aprender cosas nuevas para crecer profesionalmente y aportar valor práctico y técnico en cada proyecto en el que participo. |
| Diego Alonso Esquicha Alcántara (u202411799) | Ingeniería de Software | Soy Diego Esquicha, tengo 20 años, estudio Ingeniería de Software en la Universidad Peruana de Ciencias Aplicadas. Cuento con conocimientos en arquitectura de software y C++. Me considero una persona responsable, disciplinada y perseverante, con capacidad para afrontar retos y adaptarme a diferentes situaciones. Me caracterizo por mi compromiso, resiliencia y puntualidad, además de mi constante interés por seguir aprendiendo y mejorar mis habilidades. |
| Oscar Lizandro Vasquez Llave (u202410478) | Ingeniería de Software | Soy estudiante de Ingeniería de Software con formación en desarrollo de aplicaciones y gestión de proyectos tecnológicos. Cuento con conocimientos en C++, HTML, CSS, JavaScript, diseño de interfaces de usuario con Figma y uso de herramientas de control de versiones como Git. Me destaco por mi compromiso para aprender nuevas tecnologías, además de mis habilidades para trabajar en equipo y adaptarme a diferentes entornos. Tengo capacidad para analizar y resolver problemas técnicos de forma eficiente. Poseo iniciativa para proponer mejoras, disposición para colaborar en proyectos multidisciplinarios y motivación por adquirir nuevos conocimientos que fortalezcan mi desarrollo profesional. |

## 1.2. Solution Profile

### 1.2.1. Antecedentes y problemática

Para delimitar el problema, el equipo aplicó la técnica de las 5W y 2H, cuyo resultado se presenta a continuación.

* **What (Qué):** La gestión del talento humano enfrenta una crisis de eficiencia caracterizada por una profunda carga burocrática y una dependencia crítica de procesos manuales. Esta problemática central se ve agravada por el uso de métodos empíricos y la ausencia de planificación estratégica en las organizaciones, lo que obliga a los gestores a operar basándose exclusivamente en la experiencia personal. Esta estructura burocrática y el uso de herramientas obsoletas desencadenan síntomas directos que afectan la salud organizacional. El síntoma más visible es el incremento de la presión sobre el personal, ya que la alta presión y el estrés perjudican drásticamente la productividad de los empleados, lo que dificulta su desarrollo. Al carecer de recursos adecuados para realizar tareas repetitivas, surge una alta incidencia de malas prácticas en las condiciones laborales, un fenómeno que afecta al 50% de las organizaciones en América Latina, según destacan Bautista et al. (2020). A este cuadro se suma un segundo problema que las soluciones existentes no atienden, que es el canal por el que la información laboral llega al trabajador. Los sistemas de gestión de personas se conciben como plataformas de escritorio pensadas para el área de Recursos Humanos, mientras que el personal operativo, comercial y de campo no dispone de una computadora corporativa durante su jornada. El resultado es que la información sobre vacaciones, beneficios, boletas y solicitudes solo resulta accesible por intermediación de un tercero, aun cuando el trabajador porta consigo un dispositivo capaz de mostrársela. En el Perú, el 90,9% de la población de 6 y más años de edad utiliza un teléfono celular y el 89,0% de los usuarios de Internet accede al servicio a través de ese dispositivo (INEI, 2025b), lo que confirma que el canal móvil es el de mayor alcance real dentro de la fuerza laboral. La insatisfacción del trabajador aparece como una consecuencia inevitable de este sistema arcaico. Ortiz et al. (2024) advierten que cuando la alineación entre las metas estratégicas de la institución y las habilidades de los trabajadores es débil o inexistente, la evaluación del desempeño es percibida de manera negativa por el personal, reduciendo su productividad general. Esto erosiona el compromiso hacia la empresa y genera un clima organizacional donde la desmotivación puede conducir a resultados más negativos. En este contexto, la revisión sistemática de Tejada (2025) confirma que depender de procesos tradicionales hace imposible alcanzar los planes y metas trazadas por las entidades. Por lo tanto, para recuperar la celeridad operativa y eliminar la burocracia, resulta imperativo automatizar los procedimientos ligados a la gestión de los recursos humanos a través de herramientas tecnológicas adecuadas y, sobre todo, disponibles en el dispositivo que el colaborador realmente usa.
* **When (Cuándo):** La problemática se presenta de manera constante a lo largo de todo el ciclo de gestión del recurso humano en procesos como el registro y actualización de datos del personal, el control diario de asistencia y puntualidad, la publicación periódica de boletas y la gestión de beneficios laborales, sobre todo cuando el registro de estos datos es manual. Asimismo, se intensifica en situaciones que involucran la solicitud y aprobación de vacaciones, licencias o permisos, donde la dependencia de procesos manuales genera retrasos acumulativos. De igual forma, el problema se evidencia con mayor impacto en periodos de cierre de nómina, donde la carga operativa aumenta y los errores se vuelven más frecuentes. El componente móvil del problema aparece en momentos precisos. Ocurre cuando el colaborador está fuera de la oficina y necesita confirmar su saldo de vacaciones antes de comprometerse con un viaje, cuando el jefe de área recibe una solicitud mientras se encuentra en reunión o en campo, y cuando el analista de Recursos Humanos debe responder una consulta de la gerencia sin estar frente a su computadora.
* **Where (Dónde):** La problemática ocurre dentro de las organizaciones que carecen de sistemas digitales integrados para la gestión de recursos humanos, donde se emplean herramientas dispersas como hojas de cálculo, documentos físicos y sistemas aislados que no comparten información entre sí. En el Perú este escenario tiene respaldo estadístico. El estudio de madurez digital de EY Perú (2024) ubica apenas al 9% de las organizaciones peruanas en un estado avanzado, mientras que el 73% se encuentra en estado encaminado y el 17% permanece en estado incipiente, con un índice nacional de 61.46 puntos sobre 100. Dicho de otro modo, más de nueve de cada diez organizaciones del país todavía tienen procesos pendientes de digitalizar, y el área de Recursos Humanos suele estar entre las últimas de la fila porque no se percibe como un área crítica del negocio. Geográficamente, el foco inicial del proyecto es Lima Metropolitana y Callao, donde se concentra el 46.5% de las empresas del país (INEI, 2025a). Físicamente, el problema no ocurre en un solo lugar: ocurre en el escritorio del analista de Recursos Humanos, pero también en el almacén, la tienda, la obra y la ruta, donde el colaborador no tiene más terminal que su teléfono.
* **Who (Quién):** Los afectados directos son, en primer lugar, los trabajadores quienes experimentan desconfianza y frustración al no contar con acceso directo a su información, el estado de sus solicitudes o la claridad sobre sus beneficios, lo que deteriora su experiencia y compromiso laboral. En segundo lugar está el área de RRHH, la cual enfrenta una sobrecarga administrativa crítica al tener que resolver consultas repetitivas y gestionar procesos ineficientes que consumen tiempo valioso. Dentro del primer grupo existe un subperfil de interacción baja pero crítica, el jefe o gerente de área con personal a cargo, de quien depende que el flujo de solicitudes avance.
* **Why (Por qué):** La problemática persiste porque las organizaciones carecen de una transformación digital efectiva que integre sus procesos en una plataforma centralizada, lo que obliga a depender de sistemas fragmentados y métodos manuales que vulneran la integridad de los datos. Esta situación se agrava por una marcada resistencia al cambio y la carencia de competencias digitales en el personal, lo que impide que la información laboral fluya con transparencia y agilidad. Por lo tanto, se generan cuellos de botella en las aprobaciones, errores frecuentes en la gestión de beneficios y una incapacidad estructural para realizar análisis estratégicos o predictivos sobre el capital humano. Además, la ausencia de flujos automatizados y de una fuente única de verdad limita la capacidad de RRHH para dejar de ser un área meramente operativa y convertirse en un socio estratégico para la toma de decisiones. A esas causas se suma una razón de diseño. Las soluciones disponibles se construyeron para el escritorio del especialista y no para el bolsillo del trabajador, de modo que la asimetría de información se mantiene incluso en organizaciones que ya digitalizaron sus procesos internos.
* **How (Cómo):** El problema se manifiesta mediante una gestión operativa basada en métodos convencionales y registros físicos que entorpecen la agilidad organizacional. Los procesos de asistencia, solicitudes de licencias y entrega de boletas dependen de la verificación manual y el reingreso constante de datos en archivos aislados. Al respecto, Feriandy (2025) explica que el uso de estas herramientas obsoletas limita la capacidad de análisis y retrasa la atención de requerimientos internos. Asimismo, Anggoro et al. (2026) sostienen que esta dinámica operativa incrementa la opacidad en la información y deriva en decisiones de promoción fundamentadas en la intuición en lugar de métricas objetivas. En la práctica cotidiana, el flujo típico es el siguiente. El colaborador escribe por mensajería o por correo al área de Recursos Humanos para preguntar por sus días de vacaciones. El analista abre una o varias hojas de cálculo, verifica manualmente y responde horas o días después. La solicitud formal se envía por correo a un jefe que la aprueba sin registro trazable. El resultado se anota nuevamente a mano en otro archivo. Cada paso de esa cadena ocurre fuera de un sistema y sin dejar evidencia.
* **How much (Cuánto):** El uso de métodos manuales en la gestión de recursos humanos impacta negativamente en la rentabilidad y el tiempo operativo de las empresas. Feriandy (2025) detalla que el procesamiento de asistencia y tareas administrativas requiere entre 3 y 5 días por ciclo bajo un esquema convencional. Bajo estas condiciones, la tasa de errores en el ingreso de datos alcanza niveles del 15% al 20% de las transacciones. Desde la perspectiva del colaborador, el acceso a información personal demanda un promedio de 150 minutos por solicitud. La burocracia en los flujos de aprobación extiende la espera para licencias o vacaciones entre 48 y 72 horas. Anggoro et al. (2026) contrastan estos indicadores con los sistemas digitales, los cuales reducen los errores a menos del 2% y agilizan el acceso a la información a menos de 5 minutos. Sobre la magnitud del canal desatendido, si el 89,0% de los usuarios de Internet en el Perú accede a través del teléfono celular y solo el 60,1% de los hogares cuenta con servicio de Internet fijo (INEI, 2025b), una solución que exija computadora deja sin cobertura efectiva a una porción sustancial del personal operativo de cualquier organización del segmento objetivo.
  A partir del análisis anterior, la solución propuesta debe resolver de forma prioritaria:
1. La fragmentación de la información laboral. Consolidar en un único repositorio la ficha del colaborador, la estructura organizacional, la asistencia, los beneficios, las boletas y las solicitudes, que hoy viven en hojas de cálculo, documentos físicos y sistemas que no se comunican entre sí.
2. La doble digitación. Eliminar el reingreso del mismo dato del colaborador en planillas de asistencia, archivos de beneficios y registros de personal, que es donde se origina la mayoría de los errores de información reportados.
3. La asimetría de información hacia el colaborador. Permitir que cada trabajador consulte por sí mismo su remuneración asignada, sus boletas, sus beneficios y su saldo de vacaciones, sin intermediación del área de Recursos Humanos.
4. La dependencia del computador de escritorio. Llevar esa consulta al dispositivo móvil del colaborador, de modo que el acceso no dependa de contar con una computadora corporativa ni de estar en la sede de la organización, y que siga siendo posible cuando la conectividad es intermitente.
5. La opacidad de los flujos de aprobación. Dar estado visible y trazabilidad a las solicitudes de vacaciones, licencias y permisos, dirigiéndolas al responsable correcto según la jerarquía declarada en el sistema y avisándole en el momento en que ocurren.
6. El descontrol de los saldos de vacaciones. Mantener actualizados los días acumulados y usados por colaborador, que hoy se calculan de forma manual y son la principal fuente de disputa entre el trabajador y el área.
7. La ausencia de información para decidir. Entregar al área de Recursos Humanos indicadores operativos agregados que hoy no existen porque los datos están dispersos.
8. La protección de la información remunerativa en un dispositivo personal. Garantizar que la remuneración, las boletas y los beneficios que el colaborador consulta desde su teléfono queden protegidos frente a un acceso no autorizado al dispositivo, en cumplimiento del control de acceso por rol que exige la normativa de protección de datos personales.

**Objetivos del proyecto**

**Objetivo general**

Desarrollar, desplegar y validar Flowboard, una solución de software con aplicaciones móviles nativa y cross-platform diseñada bajo Domain-Driven Design, que consolide en una fuente única de verdad la información del vínculo laboral en organizaciones en crecimiento, y que reduzca de forma medible el tiempo de acceso a esa información y el tiempo de resolución de las solicitudes del personal.

**Objetivos específicos**

1. Implementar una aplicación móvil nativa para Android desarrollada en Kotlin, con dos experiencias diferenciadas por rol: administración para Recursos Humanos y autogestión para el colaborador.
2. Implementar una aplicación móvil cross-platform en Flutter con Dart que ofrezca una experiencia consistente con la versión nativa, evidenciando la capacidad del equipo para construir bajo ambos enfoques de desarrollo móvil. La elección de Flutter sobre las demás alternativas cross-platform habilitadas por el curso se sustenta en el estudio comparativo de Jošt y Taneski (2025), que reporta para este framework la mayor satisfacción declarada por los desarrolladores frente a React Native, con diferencia estadísticamente significativa, y lo ubica dentro del grupo de soluciones que compilan a código nativo en lugar de apoyarse en un componente web embebido.
3. Implementar un RESTful API de elaboración interna sobre Spring Boot, documentado bajo OpenAPI Specification vía Swagger, organizado en los siete bounded contexts identificados en el dominio: identidad y acceso, colaborador y estructura organizacional, asistencia, solicitudes, beneficios, pagos y bienestar.
4. Incorporar almacenamiento local en el dispositivo mediante una base de datos embebida, de modo que el colaborador pueda consultar su ficha, su saldo de vacaciones, sus últimas boletas y el estado de sus solicitudes aún sin conectividad, con sincronización al restablecerse la conexión.
5. Integrar el acceso a recursos internos del dispositivo, específicamente el sensor biométrico y el sistema de notificaciones del sistema operativo, como parte de los flujos de autenticación y de aviso de solicitudes.
6. Integrar al menos un servicio externo de terceros para la entrega de notificaciones push a solicitantes y aprobadores mediante Firebase Cloud Messaging. Como integración adicional se evalúa una API pública de feriados nacionales para el cómputo de días hábiles en las solicitudes de vacaciones, verificando previamente que el proveedor cubra Perú.
7. Investigar, evaluar e integrar, como feature de aprendizaje autónomo, un mecanismo de autenticación biométrica local basado en la API AndroidX Biometric para la versión nativa y en el paquete local_auth para la versión cross-platform, tecnologías no abordadas en las sesiones del curso, documentando el proceso de aprendizaje, la justificación de la elección y la evidencia de aplicación.
8. Implementar un Landing Page estático, responsive y accesible, con call to action diferenciados por segmento objetivo que dirijan a la descarga e instalación de la aplicación móvil.
9. Habilitar internacionalización bajo i18n para English (en_US) y Latin American Spanish (es_419) en Landing Page, aplicaciones móviles y servicios web, y accesibilidad bajo a11y en el Landing Page y las aplicaciones móviles.
10. Validar las hipótesis del proceso Lean UX mediante entrevistas de investigación y de validación con representantes reales de ambos segmentos objetivo, y distribuir la aplicación para pruebas mediante Firebase App Distribution.

**Restricciones y delimitación del alcance**

**Restricciones de tiempo y equipo**

El ciclo de vida completo se ejecuta en 16 semanas académicas, organizadas en sprints, con un equipo de 5 estudiantes de dedicación parcial. Las entregas parciales (AV1, TB1, AV2 y TB2) fijan hitos que condicionan el orden de construcción de los productos.

**Restricciones tecnológicas**

El stack lo fija el curso: Kotlin sobre Android para la aplicación móvil nativa; Flutter con Dart para la aplicación móvil cross-platform; HTML5, CSS3 y JavaScript para el Landing Page; Java con Spring Boot y Spring Data JPA para los servicios, expuestos bajo RESTful API architectural style y documentados con OpenAPI Specification vía Swagger; y GitHub con GitFlow, Conventional Commits y Semantic Versioning para el control de versiones. El lenguaje de diseño de las aplicaciones móviles y del Landing Page está basado en Material Design. El approach de diseño para todos los productos de la solución es Domain-Driven Design. El lenguaje por defecto de la interfaz y de la documentación de todos los productos es inglés.

**Restricciones de plataforma**

La aplicación nativa se construye y despliega únicamente para Android. La versión para iOS queda fuera del alcance del ciclo por la ausencia de hardware y de licencia de distribución en el equipo. La aplicación cross-platform en Flutter se construye de modo que su compilación a iOS sea posible en una etapa posterior, pero solo se prueba y se demuestra sobre Android. La demostración del trabajo final se realiza sobre un dispositivo físico con la aplicación previamente instalada y funcionando correctamente.

**Restricciones de alcance funcional**

El módulo de Pagos es de consulta, no de cálculo. Flowboard publica las boletas cargadas por el área de Recursos Humanos y muestra la remuneración asignada a cada colaborador y el sueldo mínimo referencial por puesto. No calcula remuneraciones, no aplica descuentos ni aportes, no emite archivos para entidades recaudadoras, y no reemplaza al sistema contable o de planilla que la organización ya utiliza.

El módulo de Asistencia es de registro y consulta. Se registran faltas, puntualidad y horas trabajadas, y se derivan las horas efectivas y el sobretiempo respecto de la jornada esperada del puesto. La plataforma no deriva de forma automática descuentos, bonificaciones ni pagos a partir de esos registros.

El módulo de Bienestar registra y clasifica lecturas ambientales de los espacios de trabajo. Flowboard no provee ni comercializa sensores: consume las lecturas que se registren en la plataforma y las traduce en indicadores según umbrales configurables por la organización. En esta versión las lecturas se generan como datos de prueba.

No se implementa migración ni importación masiva de datos históricos desde Excel o CSV. La carga inicial de información se realiza de forma manual desde la propia plataforma. La migración asistida se considera parte del roadmap posterior al presente ciclo y se documenta como tal en la sección de Conclusiones y recomendaciones. La migración no forma parte de la ventaja competitiva declarada del producto.

El almacenamiento local en el dispositivo cumple una función de caché de consulta y de soporte para la operación sin conectividad. No sustituye al RESTful API como fuente única, y no se almacenan en el dispositivo credenciales en texto plano ni información remunerativa fuera del almacenamiento cifrado que provee la plataforma.

Quedan también fuera del alcance la integración con hardware de marcación biométrica o relojes de asistencia físicos, ya que el registro es digital desde la aplicación; la firma electrónica legalmente vinculante de documentos; los módulos de reclutamiento y selección, evaluación de desempeño por competencias y encuestas de clima organizacional; y las integraciones con ERP contables de terceros. Esta exclusión del hardware biométrico no debe confundirse con la verificación biométrica local del contexto IAM, que utiliza el sensor del propio teléfono del colaborador para autenticarlo y no para marcar su jornada.

**Restricciones legales y éticas**

El tratamiento de datos personales de los colaboradores se sujeta a la Ley N.° 29733, Ley de Protección de Datos Personales, y su reglamento. Dado que la plataforma expone información remunerativa desde un dispositivo personal, el acceso debe restringirse estrictamente según el rol: el colaborador visualiza únicamente su propia información. Esta restricción es la que justifica que IAM sea un bounded context propio y no una funcionalidad transversal sin modelo.

Los términos y condiciones de servicio se exponen mediante enlace en el footer del Landing Page y dentro de la aplicación móvil al momento en que el usuario registra su cuenta, redactados conforme a los principios del código de ética de ACM/IEEE y del Colegio de Ingenieros del Perú.

### 1.2.2. Lean UX Process

Esta sección presenta el resultado de la ejecución del proceso Lean UX sobre el dominio del problema. Se elabora un único Problem Statement para todo el proyecto, bajo la plantilla de *brand new initiative*, seguido de los assumptions organizados en sus cinco tipos, un hypothesis statement por cada feature assumption y, para cerrar, el Lean UX Canvas.

#### 1.2.2.1. Lean UX Problem Statements

**Domain (Dominio):**

El dominio de este proyecto se sitúa en la Gestión del Capital Humano (HCM) y la transformación digital de los sistemas de información de Recursos Humanos (HRIS) para organizaciones en crecimiento. El enfoque principal aborda la transición de métodos manuales hacia sistemas de informa	ción integrados y accesibles desde dispositivos móviles, que aseguren la eficiencia operativa y el cumplimiento de las normativas laborales vigentes.

**Customer Segments (Segmentos de Clientes):**

En primer lugar, los analistas de recursos humanos enfrentan una sobrecarga administrativa crítica al gestionar procesos ineficientes que consumen tiempo valioso, lo que los obliga a operar basándose en la experiencia personal ante la ausencia de planificación estratégica. Su principal dificultad radica en la verificación manual y el reingreso constante de datos en archivos aislados, lo que incrementa la incidencia de errores en la información del personal y dificulta la transparencia en la entrega de beneficios o bonificaciones pactadas. Esta problemática se intensifica debido a la carencia de un sistema centralizado, lo que fragmenta la información laboral en herramientas obsoletas y métodos convencionales que vulneran la integridad de los datos.

En segundo lugar, los empleados generales experimentan desconfianza y frustración al no contar con acceso directo a su propia información laboral, como saldos de vacaciones, boletas o el estado de sus solicitudes. Esta asimetría informativa los obliga a depender de consultas repetitivas hacia el área de RR.HH., generando una espera de entre 48 y 72 horas para aprobaciones básicas, lo que deteriora su experiencia y compromiso con la empresa. A ello se suma que gran parte de este segmento no dispone de una computadora corporativa durante su jornada, por lo que el único canal digital efectivamente disponible es el teléfono celular.

**Pain Points (Puntos de Dolor):**

La problemática actual genera costos específicos y estrés organizacional debido a una carga administrativa excesiva. Feriandy (2025) detalla que el procesamiento manual de asistencia y tareas operativas consume entre 3 y 5 días por ciclo. Esta ineficiencia se traduce en una tasa de errores en el ingreso de datos de entre el 15% y el 20%, que impacta incluso en el 10% al 15% de los cálculos salariales. Asimismo, la burocracia obliga al trabajador a invertir un promedio de 150 minutos solo para acceder a su información personal y a esperar entre 48 y 72 horas para la aprobación de una licencia. A estos dolores se añade la imposibilidad práctica de consultar o resolver cualquiera de estos trámites fuera del horario y del lugar de trabajo, dado que los sistemas existentes están concebidos para el escritorio.

**Gap (La Brecha):**

Existe una brecha tecnológica crítica entre la necesidad de agilidad de las empresas modernas y la persistencia de herramientas obsoletas como el papel o archivos de Excel aislados. Anggoro et al. (2026) explican que esta fragmentación de la información impide que las organizaciones optimicen sus funciones de recursos humanos mediante el uso efectivo de tecnología integrada. Mientras la adopción global de sistemas HRIS alcanza el 73%, en mercados regionales esta cifra desciende al 45%. Feriandy (2025) sostiene que esta disparidad genera una incapacidad estructural para realizar análisis estratégicos o predictivos sobre el capital humano.

La brecha específica que este proyecto identifica es de canal: las plataformas disponibles para el segmento objetivo se ofrecen como aplicaciones web pensadas para el especialista de Recursos Humanos, con aplicaciones móviles ausentes o reducidas a un visor limitado. En un país donde el 89,0% de los usuarios de internet accede a través del teléfono celular (INEI, 2025b), esa decisión de diseño deja al colaborador operativo sin acceso real a su propia información, que es exactamente el dolor que la digitalización decía resolver.

**Vision/Strategy (Visión y Estrategia):**

Para el 2030, ser una startup referente en soluciones móviles para la gestión de colaboradores en el Perú y la región, reconocida por devolverle al trabajador la transparencia sobre su propia información laboral desde el dispositivo que ya tiene consigo, y por contribuir a entornos de trabajo más organizados y confiables.

**Initial Segment (Segmento Inicial):**

El enfoque inicial se dirigirá a organizaciones que enfrentan una crisis de eficiencia caracterizada por una profunda carga burocrática y una dependencia crítica de procesos manuales, y en las que una proporción significativa del personal no cuenta con computadora corporativa. Para ello, evaluaremos indicadores en las organizaciones como la tasa de error en transacciones, el tiempo de procesamiento por ciclo de asistencia y el tiempo de respuesta a solicitudes de información personal. El perfil ideal son entidades donde el crecimiento del personal ha vuelto imposible alcanzar las metas trazadas mediante métodos tradicionales, requiriendo una transformación hacia la toma de decisiones basada en datos. Esto significa que el segmento inicial se concentra en empresas cuyo aumento en la cantidad de colaboradores ha superado la capacidad de sus sistemas de control actuales, como hojas de cálculo o registros físicos.

**Success Criteria (Criterios de éxito):**

* Los colaboradores generales consultan su saldo de vacaciones, sus beneficios, sus boletas y el estado de sus solicitudes directamente en la aplicación móvil, en lugar de escribir o llamar al área de Recursos Humanos: al menos el 70% de las consultas de información laboral se resuelven en autoservicio al tercer mes de uso.
* Al menos el 60% de los colaboradores dados de alta instala la aplicación y la abre por lo menos una vez durante el primer mes.
* Los analistas de Recursos Humanos dejan de mantener hojas de cálculo paralelas como respaldo de la información que ya vive en la plataforma.
* Los jefes de área resuelven las solicitudes que reciben en menos de 24 horas desde la notificación push.
* El 100% de las solicitudes de vacaciones, licencias y permisos queda registrado con su estado y su responsable identificables, sin que ninguna circule por canales informales.
* El analista de Recursos Humanos responde las cinco preguntas operativas del protocolo de medición de HS-07 en menos de 2 minutos en total y sin abrir ningún archivo fuera de la plataforma.

**Problem Statement:**

El estado actual de la gestión del capital humano en organizaciones en crecimiento se ha centrado principalmente en analistas de recursos humanos y colaboradores generales, que enfrentan sobrecarga administrativa, información dispersa en archivos aislados y ausencia de acceso autónomo a la información laboral, operando mediante flujos de registro de personal, control de asistencia y aprobación de solicitudes que se ejecutan de forma manual y se verifican uno por uno.

Lo que los productos y servicios existentes no logran resolver es la falta de una fuente única de verdad sobre el vínculo laboral que sea accesible para ambas partes, y el canal por el que esa información se entrega. Las plataformas del mercado se construyeron alrededor del motor de remuneraciones y de las necesidades del área administrativa, se diseñaron para el escritorio del especialista, y dejan al colaborador como receptor pasivo de información que no puede consultar por sí mismo desde el dispositivo que sí tiene a la mano.

Nuestro producto abordará esta brecha mediante aplicaciones móviles nativa y cross-platform, sostenidas sobre un RESTful API de elaboración interna diseñado bajo Domain-Driven Design, que consolidan en un solo registro la ficha del colaborador, la estructura organizacional, la asistencia, los beneficios, las boletas de pago y las solicitudes, y que exponen esa información directamente al trabajador en su propio teléfono, protegida por la verificación biométrica del dispositivo y con aviso push en cada cambio de estado.

Nuestro foco inicial será organizaciones de 50 a 500 colaboradores en Lima Metropolitana y Callao cuyo crecimiento ha superado la capacidad de sus sistemas de control actuales, y que aún gestionan recursos humanos con hojas de cálculo y registros físicos.

Sabremos que hemos tenido éxito cuando observemos que los colaboradores consultan su saldo de vacaciones, su remuneración, sus boletas y sus beneficios directamente en la aplicación en lugar de escribir al área de Recursos Humanos; que los analistas dejan de mantener hojas de cálculo paralelas como respaldo; que los jefes de área resuelven las solicitudes desde la notificación recibida en menos de 24 horas; y que ninguna solicitud circula por canales informales sin dejar registro de su estado y su responsable.

#### 1.2.2.2. Lean UX Assumptions

A partir de la sesión de trabajo del equipo sobre el dominio del problema, se enumeran a continuación las creencias que sostenemos y que aún no han sido validadas. Estas creencias constituyen la base de los Hypothesis Statements de la sección siguiente.

**Business Assumptions**

* Creemos que existe un mercado suficientemente amplio de organizaciones de entre 50 y 500 colaboradores que gestionan recursos humanos con hojas de cálculo y documentos físicos, y que ese mercado está dispuesto a pagar por resolverlo.
* Creemos que ese segmento está desatendido, porque las plataformas consolidadas se orientan a corporaciones con presencia multinacional o a empresas ya digitalizadas.
* Creemos que nuestra ventaja competitiva sostenible será la transparencia hacia el colaborador y la disponibilidad de su información laboral en el dispositivo móvil, y no la amplitud del catálogo de módulos ni la potencia del motor de remuneraciones, donde no podemos competir contra actores consolidados.
* Creemos que ofrecer la experiencia principal como aplicación móvil, y no como aplicación web de escritorio, es un factor de decisión de compra para las organizaciones cuyo personal opera fuera de una oficina.
* Creemos que un modelo de suscripción mensual por colaborador activo, con planes escalables según funcionalidades, es viable y aceptado por este segmento.
* Creemos que una plataforma que muestra la remuneración y los beneficios sin calcularlos genera valor suficiente para este segmento, porque el dolor declarado es la falta de acceso y la dispersión de la información, no la exactitud del cálculo tributario.
* Creemos que Flowboard puede coexistir con el sistema contable o de planilla que la organización ya utiliza, y que esa coexistencia no será un obstáculo para la adopción.
* Creemos que el equipo cuenta con las capacidades técnicas y el tiempo para investigar, construir y desplegar la solución completa (aplicación nativa en Kotlin, aplicación cross-platform en Flutter, RESTful API y Landing Page) dentro del ciclo académico.
* Creemos que distribuir la aplicación mediante Firebase App Distribution durante la etapa de validación es suficiente para conseguir usuarios de prueba reales, sin necesidad de publicar en una tienda de aplicaciones.
* Creemos que las alianzas con consultoras de transformación digital pueden reducir nuestro costo de adquisición de clientes frente a competidores con mayor presupuesto de marketing.

**Business Outcome Assumptions**

* Creemos que el tiempo que el área de Recursos Humanos dedica a responder consultas repetitivas de información laboral se reducirá en al menos 70%.
* Creemos que la tasa de error por información desactualizada o inconsistente en los registros de personal, asistencia y saldos de vacaciones descenderá del rango de 15% a 20% reportado en la literatura a menos del 2%.
* Creemos que el tiempo promedio de aprobación de una solicitud de vacaciones, licencia o permiso bajará de 48 a 72 horas a menos de 24 horas.
* Creemos que el 100% de las solicitudes tendrá estado y responsable identificables, frente a los flujos informales actuales que no dejan registro.
* Creemos que el tiempo que le toma a un colaborador conocer su saldo de vacaciones o el detalle de sus beneficios bajará de 48 a 72 horas a menos de 5 minutos.
* Creemos que al menos el 70% de las consultas de información laboral que hoy llegan al área de Recursos Humanos se resolverán en autoservicio al tercer mes.
* Creemos que al menos el 60% de los colaboradores dados de alta instalará la aplicación y la abrirá al menos una vez durante el primer mes.
* Creemos que la retención mensual de organizaciones cliente superará el 90% después del primer trimestre de uso.
* Creemos que la puesta en marcha de una organización nueva, incluyendo configuración de áreas, jerarquía y registro inicial de colaboradores, no superará los 5 días hábiles.

**User Assumptions**

* Creemos que nuestro usuario principal es el analista o coordinador de Recursos Humanos: de 25 a 45 años, en una organización de 50 a 500 colaboradores, con alta competencia en hojas de cálculo y baja o nula experiencia previa con software especializado de gestión de personas.
* Creemos que el analista de Recursos Humanos es la puerta de entrada a la organización: es quien siente el dolor con mayor intensidad, quien posee la información necesaria para poner la plataforma en marcha y quien da de alta al resto del personal, por lo que su adopción es condición necesaria para la de los demás.
* Creemos que nuestro segundo usuario es el colaborador general, de entre 20 y 55 años, cuya facilidad para usar la tecnología varía mucho de una persona a otra; no entra al sistema todos los días, pero sí de forma puntual para trámites concretos, y lo hace casi siempre desde su teléfono.
* Creemos que ese colaborador dispone de un teléfono Android con conectividad intermitente y con espacio limitado, y que valorará una aplicación ligera que le muestre información útil incluso sin conexión.
* Creemos que existe un tercer actor con interacción baja pero crítica, el jefe o gerente de área, que actúa como aprobador de solicitudes según la jerarquía declarada en el sistema y cuya adopción depende de que la fricción sea mínima: resolver desde la notificación recibida en el teléfono.
* Creemos que el decisor de compra, la gerencia general o la administración, no es el mismo actor que el usuario principal, y que evalúa la solución por costo y por riesgo antes que por funcionalidades.
* Creemos que la principal barrera de adopción no es técnica sino cultural: la resistencia a abandonar el archivo de Excel que el analista domina y controla.
* Creemos que exponer la remuneración dentro de una aplicación instalada en el teléfono personal del trabajador generará una preocupación legítima de privacidad, tanto en la organización cliente como en el propio colaborador, y que esa preocupación se atenúa si el acceso a esa sección exige una verificación biométrica del dispositivo.
* Creemos que la centralización de las boletas de pago eliminará las solicitudes de reenvío de boletas al área, que hoy se atienden una por una.

**User Outcome and Benefit Assumptions**

* Creemos que el analista de Recursos Humanos quiere dejar de reingresar los mismos datos del colaborador en distintos archivos, y que al lograrlo recuperará horas que puede destinar a tareas de análisis y retención de talento.
* Creemos que el analista quiere dejar de responder consultas repetitivas, y que al lograrlo reducirá la carga mental y las interrupciones de su jornada.
* Creemos que el analista quiere confiar en un único dato al momento de reportar el estado del personal, y que una fuente única de verdad le dará seguridad para sustentar sus cifras ante la gerencia.
* Creemos que el colaborador general quiere saber, en cualquier momento, en cualquier lugar y sin pedírselo a nadie, cuántos días de vacaciones le quedan, qué beneficios le corresponden y en qué estado se encuentra su solicitud.
* Creemos que al obtener esa autonomía el colaborador percibirá mayor transparencia y trato justo de parte de la organización, lo que fortalecerá su confianza y su compromiso.
* Creemos que el colaborador quiere consultar su información aun cuando su conexión sea débil o inexistente, y que un acceso que falla en esas condiciones lo devolverá a preguntar por WhatsApp.
* Creemos que el colaborador quiere que la información de su remuneración no quede expuesta si otra persona toma su teléfono.
* Creemos que el jefe de área quiere resolver una aprobación en menos de un minuto, sin abandonar el contexto en el que se encuentra.
* Creemos que tanto el colaborador como el analista quieren evitar la disputa por los días de vacaciones, y que un saldo visible y compartido por ambas partes elimina esa fricción antes de que ocurra.

**Feature Assumptions**

* F1, ficha única del colaborador y estructura organizacional. Creemos que un registro único con datos personales, puesto, área, fecha de ingreso, tipo de contrato y estado (activo, cesado, suspendido), junto con la jerarquía entre jefe y colaborador, eliminará la necesidad de mantener archivos paralelos y permitirá dirigir correctamente las aprobaciones.
* F2, módulo de autogestión móvil con consulta sin conexión. Creemos que una aplicación donde el colaborador consulte desde su teléfono sus datos personales, su remuneración asignada, sus beneficios y su saldo de vacaciones, con los últimos datos sincronizados disponibles incluso sin conexión gracias a una base de datos embebida en el dispositivo, eliminará la necesidad de consultar al área de Recursos Humanos.
* F3, registro digital de asistencia. Creemos que un registro digital de faltas, puntualidad y horas trabajadas, visible tanto para el área como para el propio colaborador desde su dispositivo, reemplazará las planillas de asistencia en papel y en hojas de cálculo, y eliminará las discrepancias sobre lo que quedó efectivamente registrado.
* F4, gestión de beneficios y control de saldo de vacaciones. Creemos que registrar gratificaciones, canastas, vales de consumo y licencias de descanso, junto con el control automático de días acumulados y usados, evitará las omisiones de entrega y las disputas sobre los días que corresponden.
* F5, workflow de solicitudes con estados y notificaciones push. Creemos que un flujo con estados visibles (Pendiente, Aprobado, Rechazado), dirigido al jefe correspondiente según la jerarquía y notificado mediante push al dispositivo del aprobador y del solicitante, reducirá el tiempo de resolución de las solicitudes y dará trazabilidad completa.
* F6, repositorio de boletas y estado de pago. Creemos que centralizar las boletas que hoy se envían por correo o se entregan en papel, y registrar el estado del depósito de cada período, eliminará las solicitudes de reenvío y permitirá al área identificar los pagos pendientes sin revisar el sistema contable.
* F7, dashboard de indicadores operativos en tiempo real. Creemos que un panel con indicadores agregados de personal, asistencia, solicitudes y beneficios permitirá al área de Recursos Humanos sustentar decisiones con datos en lugar de con la experiencia personal.
* F8, acceso protegido con autenticación biométrica del dispositivo. Creemos que exigir una verificación biométrica local, mediante huella dactilar o reconocimiento facial del propio dispositivo, para abrir la aplicación y para acceder a la sección de remuneración y boletas, eliminará la resistencia a consultar información salarial desde un teléfono personal y hará innecesario reingresar la contraseña en cada apertura. Este feature constituye el componente de aprendizaje autónomo del proyecto, al requerir la investigación e integración de la API AndroidX Biometric y del paquete local_auth, tecnologías no abordadas en las sesiones del curso.

#### 1.2.2.3. Lean UX Hypothesis Statements

Se elabora un hypothesis statement por cada feature assumption de la sección anterior.

**HS-01.** Creemos que lograremos reducir a menos del 2% la tasa de error por información desactualizada o inconsistente en los registros de personal. Si los analistas de Recursos Humanos que hoy mantienen la información del colaborador repartida en varias hojas de cálculo y expedientes físicos alcanzan un registro único por colaborador que no requiere reingresar el mismo dato en distintos archivos. Con una ficha única que consolide datos personales, puesto, área, fecha de ingreso, tipo de contrato y estado, junto con la estructura organizacional y la relación entre jefe y colaborador.

**HS-02.** Creemos que lograremos que al menos el 70% de las consultas de información laboral se resuelvan en autoservicio al tercer mes, descargando al área de Recursos Humanos, y que al menos el 60% de los colaboradores dados de alta abra la aplicación durante el primer mes. Si los colaboradores generales que hoy dependen de consultas manuales a sus supervisores o a Recursos Humanos, y que no cuentan con una computadora corporativa, alcanzan autonomía y transparencia sobre su propia información laboral desde su teléfono, con respuesta inmediata, sin intermediarios y aun con conectividad intermitente. Con un módulo de autogestión en la aplicación móvil donde consulten sus datos personales, su remuneración asignada, sus beneficios vigentes y su saldo de vacaciones, respaldado por almacenamiento local en el dispositivo que conserva los últimos datos sincronizados.

**HS-03.** Creemos que lograremos eliminar las discrepancias entre lo que registra el área y lo que percibe el colaborador sobre faltas, tardanzas y horas trabajadas. Si los analistas de Recursos Humanos y los colaboradores generales que hoy dependen de planillas de asistencia en papel u hojas de cálculo no compartidas alcanzan una única versión de la asistencia, visible y verificable por ambas partes en el momento en que ocurre. Con un registro digital de faltas, puntualidad y horas de trabajo consultable desde el módulo de autogestión en el teléfono y desde el panel del área.

**HS-04.** Creemos que lograremos reducir a cero las omisiones en la entrega de beneficios y las disputas por días de vacaciones, y bajar el tiempo que toma conocer el saldo disponible de 48 a 72 horas hasta menos de 5 minutos. Si los colaboradores generales y los analistas de Recursos Humanos que hoy calculan y verifican los días a mano alcanzan un saldo de vacaciones y un registro de beneficios actualizados y compartidos por ambas partes. Con un módulo que registre gratificaciones, canastas, vales de consumo y licencias, y que lleve el control automático de días acumulados y días usados por colaborador.

**HS-05.** Creemos que lograremos reducir el tiempo de aprobación de solicitudes de vacaciones, licencias y permisos de 48 a 72 horas hasta menos de 24 horas, con el 100% de las solicitudes trazables. Si los colaboradores generales y los jefes de área que hoy dependen de correos, mensajes y trámites presenciales que no dejan registro alcanzan visibilidad sobre el estado real de cada solicitud y la posibilidad de resolverla en el momento y el lugar en que reciben el aviso. Con un workflow de solicitudes con estados definidos (Pendiente, Aprobado, Rechazado), ruteado al aprobador que corresponde según la jerarquía organizacional y notificado mediante push al dispositivo de ambas partes.

**HS-06.** Creemos que lograremos eliminar las solicitudes de reenvío de boletas que hoy atiende el área una por una, y que el analista identifique los depósitos pendientes de un período sin consultar el sistema contable. Si los colaboradores generales que hoy reciben su boleta por correo o en papel, y los analistas que responden esos pedidos de reenvío, alcanzan un repositorio consultable por período, donde cada colaborador accede a sus propias boletas desde su teléfono y el área ve el estado del depósito de cada una. Con un módulo de pagos que almacene las boletas cargadas desde el sistema de planilla de la organización y registre su estado como pendiente, pagado u observado.

**HS-07.** Creemos que lograremos que el analista de Recursos Humanos responda las cinco preguntas operativas del protocolo de medición en menos de 2 minutos en total, y que las cinco se respondan sin abrir ningún archivo fuera de la plataforma. Si los analistas y las jefaturas de Recursos Humanos, que hoy tienen que cruzar varias hojas de cálculo y expedientes para responder una sola pregunta de la gerencia, alcanzan una lectura consolidada y actualizada del estado del personal, la asistencia, las solicitudes pendientes y los beneficios entregados. Con un dashboard de indicadores operativos actualizado en tiempo real, disponible en la propia aplicación móvil.

**HS-08.** Creemos que lograremos que ninguna organización cliente ni ningún colaborador rechace la consulta de información remunerativa desde el teléfono por motivos de privacidad, y que el tiempo entre abrir la aplicación y ver el saldo de vacaciones se mantenga por debajo de 10 segundos. Si los colaboradores generales, que hoy temen que su remuneración o sus boletas queden expuestas si otra persona toma su dispositivo, alcanzan la certeza de que solo ellos pueden abrir esa sección, sin tener que reingresar una contraseña en cada uso. Con una verificación biométrica local, basada en la API AndroidX Biometric en la aplicación nativa y en el paquete local_auth en la aplicación cross-platform, exigida al abrir la aplicación y al ingresar a la sección de remuneración y boletas.

#### 1.2.2.4. Lean UX Canvas

|  |  |  |
| :---- | :---- | :---- |
| **1. Business Problem**<br>Las organizaciones formales en crecimiento atraviesan una crisis de eficiencia en la gestión del talento humano por una profunda carga burocrática y procesos manuales. Esto genera errores administrativos, los colaboradores perciben escasa transparencia sobre su información y el área de Recursos Humanos queda impedida de actuar de forma estratégica. La dependencia de archivos aislados y métodos empíricos bloquea el cumplimiento de metas organizacionales y deteriora el clima laboral. A ello se suma que las soluciones existentes se diseñan para el escritorio del especialista, dejando sin acceso real al personal que solo dispone de un teléfono celular. | **5. Solutions**<br>Aplicación móvil nativa en Kotlin para Android: experiencia completa de gestión del vínculo laboral, con vistas diferenciadas de administración y autogestión.<br>Aplicación móvil cross-platform en Flutter: la misma experiencia sobre una base de código compartida.<br>RESTful API interno bajo Domain-Driven Design: fuente única de verdad para todos los productos, documentado con OpenAPI.<br>Módulo de Autogestión con almacenamiento local: el colaborador visualiza sus vacaciones, boletas y beneficios de forma directa, incluso sin conexión.<br>Control de Asistencia Digital: registro de faltas, puntualidad y horas trabajadas, consultable por el colaborador y por RR.HH.<br>Workflow de Solicitudes: sistema de estados (Pendiente, Aprobado, Rechazado) para vacaciones y permisos, con notificaciones push.<br>Repositorio de Boletas: boletas por período y estado del depósito.<br>Dashboard: panel con indicadores operativos en tiempo real sobre personal activo por área, solicitudes pendientes, asistencia del período y beneficios entregados.<br>Ficha Única del Colaborador y Estructura Organizacional: datos personales, puesto, área, tipo de contrato, estado y jerarquía jefe y colaborador.<br>Acceso biométrico local: verificación por huella o rostro del propio dispositivo, feature de aprendizaje autónomo.<br>Landing Page estático con call to action de descarga por segmento. | **2. Business Outcomes**<br>Reducción del 70% del tiempo que RR.HH. dedica a responder consultas de información laboral.<br>Disminución de la tasa de error por información desactualizada o inconsistente en registros de personal, asistencia y saldos de vacaciones, de 15–20% a menos del 2%.<br>Reducción del tiempo de aprobación de solicitudes de 72 horas a menos de 24 horas.<br>Trazabilidad del 100% de las solicitudes, con estado y responsable identificables.<br>Al menos el 60% de los colaboradores dados de alta instala y abre la aplicación durante el primer mes.<br>Puesta en marcha de una organización nueva en no más de 5 días hábiles. |
| **3. Users**<br>**Analistas de Recursos Humanos:** profesionales que gestionan la operatividad, el control de personal y los beneficios en empresas en crecimiento. Trabajan desde una computadora corporativa y necesitan además consultar y resolver desde el móvil.<br>**Colaboradores generales:** personal operativo, administrativo, comercial y técnico que necesita gestionar su propia información, beneficios y solicitudes de forma autónoma, casi siempre desde su teléfono personal.<br>**Jefes de área (actor aprobador):** usuarios de baja frecuencia y alta criticidad, que resuelven solicitudes desde la notificación recibida. |  | **4. User Benefits**<br>**Para RR.HH.:** eliminación de tareas mecánicas, reducción de la carga mental y evolución hacia un rol estratégico de retención de talento.<br>**Para colaboradores:** autonomía y acceso inmediato desde su propio dispositivo, incluso sin conexión; reducción de la frustración por la espera; certeza de que su información salarial está protegida por la biometría del teléfono; mayor confianza en la empresa.<br>**Para jefes de área:** resolver una aprobación en menos de un minuto sin abandonar el contexto en el que se encuentran. |
| **6. Hypotheses**<br>**HS-01.** Creemos que lograremos reducir a menos del 2% la tasa de error por información desactualizada o inconsistente en los registros de personal. Si los analistas de Recursos Humanos que hoy mantienen la información del colaborador repartida en varias hojas de cálculo y expedientes físicos alcanzan un registro único por colaborador que no requiere reingresar el mismo dato en distintos archivos. Con una ficha única que consolide datos personales, puesto, área, fecha de ingreso, tipo de contrato y estado, junto con la estructura organizacional y la relación entre jefe y colaborador.<br><br>**HS-02.** Creemos que lograremos que al menos el 70% de las consultas de información laboral se resuelvan en autoservicio al tercer mes, descargando al área de Recursos Humanos, y que al menos el 60% de los colaboradores dados de alta abra la aplicación durante el primer mes. Si los colaboradores generales que hoy dependen de consultas manuales a sus supervisores o a Recursos Humanos, y que no cuentan con una computadora corporativa, alcanzan autonomía y transparencia sobre su propia información laboral desde su teléfono, con respuesta inmediata, sin intermediarios y aun con conectividad intermitente. Con un módulo de autogestión en la aplicación móvil donde consulten sus datos personales, su remuneración asignada, sus beneficios vigentes y su saldo de vacaciones, respaldado por almacenamiento local en el dispositivo que conserva los últimos datos sincronizados.<br><br>**HS-03.** Creemos que lograremos eliminar las discrepancias entre lo que registra el área y lo que percibe el colaborador sobre faltas, tardanzas y horas trabajadas. Si los analistas de Recursos Humanos y los colaboradores generales que hoy dependen de planillas de asistencia en papel u hojas de cálculo no compartidas alcanzan una única versión de la asistencia, visible y verificable por ambas partes en el momento en que ocurre. Con un registro digital de faltas, puntualidad y horas de trabajo consultable desde el módulo de autogestión en el teléfono y desde el panel del área.<br><br>**HS-04.** Creemos que lograremos reducir a cero las omisiones en la entrega de beneficios y las disputas por días de vacaciones, y bajar el tiempo que toma conocer el saldo disponible de 48 a 72 horas hasta menos de 5 minutos. Si los colaboradores generales y los analistas de Recursos Humanos que hoy calculan y verifican los días a mano alcanzan un saldo de vacaciones y un registro de beneficios actualizados y compartidos por ambas partes. Con un módulo que registre gratificaciones, canastas, vales de consumo y licencias, y que lleve el control automático de días acumulados y días usados por colaborador.<br><br>**HS-05.** Creemos que lograremos reducir el tiempo de aprobación de solicitudes de vacaciones, licencias y permisos de 48 a 72 horas hasta menos de 24 horas, con el 100% de las solicitudes trazables. Si los colaboradores generales y los jefes de área que hoy dependen de correos, mensajes y trámites presenciales que no dejan registro alcanzan visibilidad sobre el estado real de cada solicitud y la posibilidad de resolverla en el momento y el lugar en que reciben el aviso. Con un workflow de solicitudes con estados definidos (Pendiente, Aprobado, Rechazado), ruteado al aprobador que corresponde según la jerarquía organizacional y notificado mediante push al dispositivo de ambas partes.<br><br>**HS-06.** Creemos que lograremos eliminar las solicitudes de reenvío de boletas que hoy atiende el área una por una, y que el analista identifique los depósitos pendientes de un período sin consultar el sistema contable. Si los colaboradores generales que hoy reciben su boleta por correo o en papel, y los analistas que responden esos pedidos de reenvío, alcanzan un repositorio consultable por período, donde cada colaborador accede a sus propias boletas desde su teléfono y el área ve el estado del depósito de cada una. Con un módulo de pagos que almacene las boletas cargadas desde el sistema de planilla de la organización y registre su estado como pendiente, pagado u observado.<br><br>**HS-07.** Creemos que lograremos que el analista de Recursos Humanos responda las cinco preguntas operativas del protocolo de medición en menos de 2 minutos en total, y que las cinco se respondan sin abrir ningún archivo fuera de la plataforma. Si los analistas y las jefaturas de Recursos Humanos, que hoy tienen que cruzar varias hojas de cálculo y expedientes para responder una sola pregunta de la gerencia, alcanzan una lectura consolidada y actualizada del estado del personal, la asistencia, las solicitudes pendientes y los beneficios entregados. Con un dashboard de indicadores operativos actualizado en tiempo real, disponible en la propia aplicación móvil.<br><br>**HS-08.** Creemos que lograremos que ninguna organización cliente ni ningún colaborador rechace la consulta de información remunerativa desde el teléfono por motivos de privacidad, y que el tiempo entre abrir la aplicación y ver el saldo de vacaciones se mantenga por debajo de 10 segundos. Si los colaboradores generales, que hoy temen que su remuneración o sus boletas queden expuestas si otra persona toma su dispositivo, alcanzan la certeza de que solo ellos pueden abrir esa sección, sin tener que reingresar una contraseña en cada uso. Con una verificación biométrica local, basada en la API AndroidX Biometric en la aplicación nativa y en el paquete local_auth en la aplicación cross-platform, exigida al abrir la aplicación y al ingresar a la sección de remuneración y boletas. | **7. What's the most important thing we need to learn first?**<br>¿Están los analistas de RR.HH. dispuestos a abandonar sus hojas de Excel actuales por un sistema digital?<br>¿El colaborador general instalará una aplicación de su empleador en su teléfono personal, y valora la autogestión lo suficiente como para usarla de forma recurrente?<br>¿La protección biométrica basta para que el colaborador y la organización acepten que la remuneración se consulte desde un dispositivo personal?<br>¿Qué tan dispuesto está el jefe de área a convertirse en aprobador dentro de la aplicación, siendo un usuario de baja frecuencia? | **8. What's the least amount of work we need to do to learn the next most important thing?**<br>Elaborar un prototipo de alta fidelidad en Figma de los flujos del colaborador y del analista, y someterlo a pruebas de usabilidad con representantes reales de ambos segmentos.<br>Construir un spike del componente biométrico sobre un dispositivo físico y mostrarlo a los entrevistados para medir su reacción antes de comprometer el desarrollo del módulo de remuneración.<br>Distribuir una versión reducida mediante Firebase App Distribution a un área piloto de una organización del segmento inicial, configurando únicamente vacaciones y solicitudes, y medir el tiempo de aprobación antes y después.<br>Aplicar encuestas de entrada y salida para medir el nivel de confianza y de transparencia percibido antes y después de usar la aplicación. |

## 1.3. Segmentos objetivo

Se identificaron dos segmentos que conviven dentro de la misma organización cliente, con necesidades complementarias pero perfiles claramente diferenciados. El jefe de área se considera un actor aprobador dentro del segmento de colaboradores, y no un segmento independiente, porque comparte con este sus características demográficas y su patrón de uso móvil, y se diferencia únicamente por el permiso de aprobación que le otorga la jerarquía declarada en el sistema.

**Contexto del mercado objetivo**

Flowboard se dirige a organizaciones formales de entre 50 y 500 colaboradores ubicadas en Lima Metropolitana y Callao, pertenecientes sobre todo a los sectores de servicios profesionales, otros servicios y comercio, que no cuentan con un sistema de información de recursos humanos integrado.

**Tamaño del mercado**

Al 31 de diciembre de 2024, el Directorio Central de Empresas y Establecimientos registró 3 302 973 empresas en el Perú. De ese total, 21 468 unidades, el 0,6%, corresponden al segmento de mediana y gran empresa, definido por ventas anuales superiores a 1700 UIT, y 99 231, el 3,0%, al de pequeña empresa, con ventas de entre 150 y 1700 UIT (INEI, 2025). El mercado inmediato de Flowboard es el primero de esos dos grupos, donde el volumen de personal ya excede lo que una hoja de cálculo puede sostener, mientras que el segmento de pequeña empresa constituye el mercado de expansión.

Lima Metropolitana y Callao concentran 1 536 199 empresas, el 46,5% del total nacional, lo que sustenta el foco geográfico inicial. Dentro de esa concentración, las actividades con mayor presencia son el comercio, con 43,1%, otros servicios con 18,9%, los servicios profesionales con 10,5% y la manufactura con 8,7% (INEI, 2025).

**Nivel de digitalización de las organizaciones peruanas**

El estudio *Nuevos horizontes de la madurez digital en el Perú 2024*, quinta edición de la medición que EY realiza en el país, ubica solo al 9% de las organizaciones peruanas en un estado avanzado de madurez digital. El 73% se encuentra en estado encaminado y el 17% en estado incipiente, con un índice nacional de 61,46 puntos sobre 100 (EY Perú, 2024). Dicho de otro modo, más de nueve de cada diez organizaciones todavía tienen procesos pendientes de digitalizar, y el área de Recursos Humanos suele estar entre las últimas de la fila. El propio estudio reporta que el 62% de las empresas peruanas considera no contar con las competencias digitales necesarias, y que las dos barreras que más declaran para su transformación digital son la resistencia al cambio, con 48%, y la carencia de personal capacitado, con 45% (EY Perú, 2024).

**Penetración del canal móvil**

La elección del dispositivo móvil como canal principal de la solución se sustenta en la penetración efectiva de este canal en la población económicamente activa del país. En el segundo trimestre de 2025, el 90,9% de la población de 6 y más años de edad utilizó un teléfono celular, y el 89,0% de la población usuaria de internet accedió al servicio a través de ese dispositivo. En contraste, solo el 60,1% de los hogares contaba con servicio de internet (INEI, 2025). La brecha entre ambas cifras muestra que el teléfono celular, y no la computadora conectada a una red fija, es el punto de contacto digital con mayor cobertura real dentro de la fuerza laboral peruana, lo que hace del canal móvil la vía más directa para eliminar la asimetría de información hacia el colaborador.

**Segmento 1: Personal de Recursos Humanos**

| Atributo | Descripción |
| :---- | :---- |
| Rango de edad | 25 a 55 años |
| Nivel educativo | Educación superior universitaria o técnica en Administración, Psicología Organizacional, Relaciones Industriales o afines |
| Cargo | Analista, coordinador, asistente o jefe de Recursos Humanos |
| Tamaño de la organización | 50 a 500 colaboradores |
| Alfabetización digital | Media-alta en herramientas ofimáticas, con dominio avanzado de hojas de cálculo; baja en software especializado de gestión de personas |
| Dispositivos de uso | Computadora de escritorio o laptop corporativa durante la jornada, y teléfono inteligente Android como dispositivo permanente dentro y fuera de la oficina |
| Sistema operativo móvil | Android en la mayoría de los casos, con versiones de gama media |
| Canales digitales | Correo corporativo, mensajería instantánea, hojas de cálculo compartidas |
| Frecuencia de uso esperada | Diaria, con sesiones de administración desde el escritorio y consultas puntuales desde el móvil |

Este segmento agrupa a los profesionales responsables de la gestión operativa del talento humano: el registro y la actualización de la información del personal, el control de asistencia, la administración de beneficios y la gestión de solicitudes. Su problema central es la alta carga administrativa que proviene del uso de herramientas fragmentadas, que aumenta el riesgo de error y consume el tiempo que podrían destinar a tareas estratégicas.

El contexto de este segmento se caracteriza por una brecha de competencias reconocida por las propias organizaciones. El 62% de las empresas peruanas considera no contar con las competencias digitales necesarias, y las dos barreras principales que declaran para su transformación digital son la resistencia al cambio, con 48%, y la escasez de personal capacitado, con 45% (EY Perú, 2024). Ambas cifras explican por qué una herramienta dirigida a este segmento tiene que priorizar una curva de aprendizaje corta por encima de la amplitud funcional, y por qué la aplicación móvil debe apoyarse en patrones de interacción reconocibles del sistema operativo antes que en interfaces propias.

Como referencia del costo del problema, Feriandy (2025) reporta que el procesamiento manual de asistencia y tareas administrativas demanda entre 3 y 5 días por ciclo, con una tasa de error en el ingreso de datos de entre 15% y 20%.

**Segmento 2: Colaboradores generales**

| Atributo | Descripción |
| :---- | :---- |
| Rango de edad | 25 a 55 años |
| Nivel educativo | Heterogéneo: desde educación secundaria completa hasta educación superior |
| Cargo | Personal operativo, administrativo, comercial y técnico sin funciones de gestión de personal; incluye a los jefes de área en su rol de aprobadores |
| Régimen laboral | Trabajadores en planilla de organizaciones formales |
| Alfabetización digital | Heterogénea, de básica a media |
| Dispositivos de uso | Teléfono inteligente personal como dispositivo principal; computadora solo si el puesto la requiere |
| Sistema operativo móvil | Predominantemente Android, en equipos de gama media y de entrada, con almacenamiento limitado |
| Conectividad | Datos móviles con cobertura variable según el lugar de trabajo; conexión intermitente en almacenes, obras, rutas y locales comerciales |
| Canales digitales | WhatsApp, correo, intranet |
| Frecuencia de uso esperada | Puntual: consultas de saldo de vacaciones, beneficios y estado de solicitudes, concentradas en fechas de trámite |

Este segmento agrupa a los trabajadores que necesitan acceder a su información laboral, datos personales, remuneración, beneficios, estado de solicitudes y registros de asistencia y que hoy no tienen acceso directo, por lo que dependen de trámites burocráticos y consultas manuales a sus supervisores o al área de Recursos Humanos. Esto genera tiempos de espera prolongados, erosiona la confianza hacia la organización y empuja a los colaboradores a recurrir a canales informales para obtener información sobre vacaciones, licencias o pagos.

La característica que define a este segmento para efectos del diseño de la solución es que su relación con la tecnología ocurre casi por completo a través del teléfono celular. Esto condiciona tres decisiones de producto: la aplicación debe funcionar con conectividad intermitente, apoyándose en almacenamiento local; debe ser liviana, porque compite por espacio en equipos de gama de entrada; y debe proteger la información de remuneración con la biometría del propio dispositivo, dado que se instala en un teléfono personal que puede quedar al alcance de terceros. Esta última consideración se apoya en la revisión de Hasan et al. (2025), quienes señalan que los mecanismos biométricos en dispositivos móviles ofrecen una relación favorable entre seguridad y usabilidad frente a los esquemas basados únicamente en contraseña, siempre que se combinen con un factor de respaldo.

Ortiz et al. (2024) advierten que cuando la alineación entre las metas estratégicas de la organización y las capacidades de los trabajadores es débil, la percepción del personal sobre los procesos de gestión se deteriora y su productividad general se reduce.

**Subperfil: colaborador con personal a cargo**

Dentro de este segmento se distingue un subperfil que no constituye un segmento aparte, porque comparte el mismo rol en la plataforma y la misma vista de autogestión, pero que sí tiene una necesidad adicional. Se trata del jefe o gerente de área, un colaborador que además aprueba las solicitudes de quienes le reportan según la jerarquía declarada en la estructura organizacional.

Su interacción es de baja frecuencia y alta criticidad: entra pocas veces, pero de él depende que el flujo de solicitudes avance. Su condición de aprobador no se configura ni se otorga como permiso: se deriva automáticamente de tener subordinados asignados. Por eso el diseño prioriza que la aprobación se resuelva en el menor número de pasos posible desde la notificación push recibida en su dispositivo, sin necesidad de navegar por la aplicación hasta encontrar la solicitud.

**Relación entre segmentos**

Los dos segmentos conviven en la misma organización y sus problemas se retroalimentan. La necesidad de acceso autónomo del colaborador se convierte en carga de consultas repetitivas para el área de Recursos Humanos, y la sobrecarga del área alarga los tiempos de respuesta que frustran al colaborador. Por eso la solución tiene que atender a ambos al mismo tiempo: resolver solo un lado no rompe el ciclo.

Esta división en dos segmentos se corresponde con la arquitectura de la solución. El bounded context de IAM define dos roles, personal de Recursos Humanos y colaborador, y las aplicaciones móviles exponen dos experiencias diferenciadas: administración y autogestión. En consecuencia, el Landing Page presenta dos call to action, uno por segmento, que dirigen a la descarga de la aplicación y a la sección de ayuda correspondiente.

<div style="page-break-after: always;"></div>

# Capítulo II: Requirements Development and Software Solution Design

## 2.1. Competidores

### 2.1.1. Análisis competitivo

La identidad visual de Flowboard y las referencias visuales de los competidores se presentan dentro de la matriz de análisis competitivo. Las imágenes, sus rótulos y sus notas se mantienen en la fila de nombres de los competidores para facilitar la comparación directa.

| Competitive Analysis Landscape |  |  |  |  |  |
| :---- | :---- | ----- | ----- | ----- | ----- |
| ¿Por qué llevar a cabo este análisis? | El presente Competitive Analysis Landscape tiene como finalidad conocer las principales soluciones móviles que compiten en el mercado de gestión de recursos humanos. El análisis permite comparar sus propuestas de valor, funcionalidades, segmentos, modelos comerciales y canales de distribución para identificar oportunidades de diferenciación para Flowboard. |  |  |  |  |
| Nombres de los competidores |  | **Figura 8:** *Identidad visual de Flowboard*<br><br>![Identidad visual de Flowboard](assets/Chapter-2/logo-flowboard.png)<br><br>*Nota.* Referencia visual de la propuesta de Flowboard utilizada en el análisis competitivo. Elaboración propia. | **Figura 9:** *Identidad visual de Buk*<br><br>![Identidad visual de Buk](assets/Chapter-2/logo-buk.png)<br><br>*Nota.* Referencia visual de la plataforma Buk utilizada para la comparación competitiva. Fuente: Buk. | **Figura 10:** *Identidad visual de Factorial*<br><br>![Identidad visual de Factorial](assets/Chapter-2/logo-factorial.png)<br><br>*Nota.* Referencia visual de la plataforma Factorial utilizada para la comparación competitiva. Fuente: Factorial. | **Figura 11:** *Identidad visual de Sesame HR*<br><br>![Identidad visual de Sesame HR](assets/Chapter-2/logo-sesamehr.png)<br><br>*Nota.* Referencia visual de la plataforma Sesame HR utilizada para la comparación competitiva. Fuente: Sesame HR. |
| Perfil | Overview | Solución móvil para gestionar el vínculo laboral en organizaciones en crecimiento. Centraliza la información del colaborador, asistencia, beneficios, remuneración referencial y solicitudes. Está compuesta por una aplicación Android nativa, una aplicación cross-platform y un RESTful API. | Plataforma integral de gestión de personas disponible mediante web y aplicación móvil. Centraliza planillas, asistencia, documentos, beneficios, vacaciones, selección y desarrollo organizacional. | Plataforma de recursos humanos y gestión empresarial disponible mediante web y aplicación móvil. Integra información del personal, control horario, ausencias, documentos, turnos, gastos y procesos de talento. | Plataforma multidispositivo de recursos humanos orientada a la gestión del tiempo y la experiencia del empleado. Permite gestionar asistencia, vacaciones, turnos, documentos y comunicación interna. |
|  | Ventaja competitiva ¿Qué valor ofrece a los clientes? | Prioriza la experiencia móvil de colaboradores que no disponen de una computadora corporativa. Permite consultar información laboral y seguir solicitudes desde Android, contempla conectividad intermitente y protege información sensible mediante autenticación biométrica. | Ofrece una solución integral adaptada a la legislación peruana. Incluye planillas, asistencia y desarrollo organizacional dentro de un ecosistema consolidado, con soporte e implementación local. | Reúne procesos de recursos humanos, tiempo, talento y gastos en una plataforma modular. Su aplicación móvil incluye control horario, turnos, notificaciones y autenticación biométrica. | Destaca por una experiencia móvil intuitiva y por sus diferentes métodos de registro de asistencia. Facilita el autoservicio, la comunicación y la aprobación rápida de vacaciones y ausencias. |
| Perfil de Marketing | Mercado objetivo | Organizaciones formales de Lima Metropolitana y Callao con entre 50 y 500 colaboradores, especialmente aquellas con personal operativo o sin acceso permanente a una computadora corporativa. | Empresas peruanas y latinoamericanas de diferentes tamaños que buscan centralizar y automatizar integralmente sus procesos de recursos humanos y planillas. | Pequeñas y medianas empresas que requieren digitalizar y ampliar progresivamente la gestión de recursos humanos, tiempo, talento y gastos. | Pequeñas, medianas y grandes empresas con equipos presenciales, híbridos o móviles que necesitan administrar horarios, asistencia y comunicación desde diferentes dispositivos. |
|  | Estrategias de marketing | Landing page, demostraciones de la aplicación, contenido educativo sobre digitalización de recursos humanos, difusión en redes profesionales y contacto directo con organizaciones del segmento objetivo. | Posicionamiento digital, contenidos especializados, estudios sobre recursos humanos, eventos, demostraciones comerciales y venta consultiva mediante especialistas locales. | Marketing de contenidos, demostraciones gratuitas, posicionamiento en buscadores, presencia en redes profesionales y campañas dirigidas a responsables de recursos humanos y pequeñas empresas. | Prueba gratuita, demostraciones, contenido educativo, posicionamiento digital y campañas enfocadas en control horario, productividad y experiencia del empleado. |
| Perfil de producto | Productos & Servicios | Perfil laboral, estructura organizacional, asistencia, consulta de remuneración y beneficios, saldo de vacaciones, solicitudes, aprobaciones, notificaciones e indicadores para Recursos Humanos. No calcula planillas ni emite boletas de pago. | Portal del colaborador, planillas, asistencia, documentos, firma electrónica, beneficios, onboarding, desempeño, selección, capacitación, encuestas y reportería. | Directorio de empleados, documentos, firma electrónica, ausencias, control horario, turnos, onboarding, reclutamiento, desempeño, gastos y reportes. | Control horario, vacaciones, ausencias, turnos, documentos, comunicación interna, onboarding, evaluaciones, encuestas e informes de recursos humanos. |
|  | Precios & Costos | Modelo preliminar de suscripción mensual por colaborador activo, con planes escalables según las funcionalidades habilitadas. El precio deberá validarse durante las entrevistas y pruebas del modelo de negocio. | Suscripción mensual calculada según el número de perfiles activos y los módulos seleccionados. El precio se configura mediante una cotización adaptada a cada organización. | Suscripción por usuario y módulos contratados. El precio publicado parte de una tarifa referencial por usuario, pero la propuesta final se adapta a las necesidades de la empresa. | Suscripción modular según el tamaño de la empresa y las funcionalidades contratadas. Ofrece demostración y periodo de prueba antes de la contratación. |
|  | Canales de distribución (Web y/o Móvil) | Landing page, distribución de versiones de prueba mediante Firebase App Distribution y aplicación móvil para Android. Una publicación posterior podría realizarse mediante Google Play. | Sitio web, equipo comercial, demostraciones, soporte local y aplicación móvil distribuida mediante Google Play y App Store. | Sitio web, equipo comercial, demostraciones y aplicación disponible mediante Google Play y App Store. | Sitio web, demostraciones, prueba gratuita y aplicación móvil disponible mediante Google Play y App Store. |
| Análisis SWOT | Fortalezas | Enfoque mobile-first; funcionamiento previsto con conectividad intermitente; seguridad biométrica; alcance claro; interfaz centrada en el colaborador; coexistencia con sistemas contables o de planillas. | Adaptación a la normativa peruana; soporte local; amplio catálogo de módulos; planillas integradas; experiencia consolidada en Latinoamérica. | Plataforma modular; aplicación móvil madura; variedad de funcionalidades; autenticación biométrica; posibilidad de registrar asistencia sin conexión. | Interfaz móvil intuitiva; diversos métodos de registro de asistencia; solicitudes y aprobaciones móviles; comunicación interna; disponibilidad en Android e iOS. |
|  | Debilidades | Producto académico todavía en desarrollo; sin una base consolidada de clientes; solo será validado en Android durante el ciclo; no calcula planillas; no realiza importación masiva de datos históricos. | Su amplitud funcional puede incrementar el costo y la complejidad de implementación para organizaciones que solo necesitan funciones básicas de autoservicio móvil. | Algunas funciones administrativas, reportes y configuraciones continúan disponibles únicamente en la versión web. Su amplitud puede generar una curva de aprendizaje mayor. | Su adaptación principal responde al mercado español, por lo que determinadas funciones legales o laborales pueden requerir adecuación para el contexto peruano. |
|  | Oportunidades | Crecimiento del acceso móvil en el Perú; organizaciones que todavía trabajan con hojas de cálculo; necesidad de autoservicio para personal operativo; demanda de trazabilidad y transparencia laboral. | Expansión de la digitalización empresarial y demanda de plataformas integrales adaptadas a la legislación de cada país latinoamericano. | Mayor adopción de soluciones SaaS modulares y demanda de automatización entre pequeñas y medianas empresas. | Crecimiento del trabajo móvil e híbrido y mayor necesidad de administrar horarios, ausencias y comunicación mediante teléfonos celulares. |
|  | Amenazas | Competidores con mayor capital, reconocimiento y número de funcionalidades; resistencia organizacional al cambio; preocupación por la privacidad; cambios normativos y dependencia de plataformas móviles. | Entrada de soluciones internacionales con precios más bajos y aparición de productos especializados con experiencias móviles más simples. | Competidores regionales con mayor adaptación a las normas laborales y tributarias peruanas. | Competidores locales con planillas y cumplimiento laboral peruano integrado, además de plataformas internacionales con mayores recursos comerciales. |

### 2.1.2. Estrategias y tácticas frente a competidores

En esta sección se proponen las estrategias y tácticas preliminares de Flowboard para aprovechar sus fortalezas, corregir sus debilidades y responder a las oportunidades y amenazas identificadas en el análisis competitivo. Cada estrategia se vincula con acciones concretas e indicadores de validación.

**Fortalezas y Oportunidades**

**Estrategia:** diferenciación mediante una experiencia mobile-first. Posicionar a Flowboard como una solución móvil especializada en la autogestión de información laboral para organizaciones en crecimiento cuyos colaboradores no disponen permanentemente de una computadora corporativa.

**Sustento:** el 95,4 % de los hogares peruanos cuenta con telefonía móvil, mientras que solo el 37,8 % dispone de al menos una computadora. En Lima Metropolitana, área geográfica inicial del proyecto, el 80,5 % de los hogares tiene acceso a internet (INEI, 2025b).

**Tácticas:**

1. Grabar demostraciones desde un dispositivo físico mostrando la consulta del saldo de vacaciones, las boletas y el estado de una solicitud.
2. Publicar el Landing Page con call to action de descarga diferenciados por segmento.
3. Ejecutar un piloto en un área de una organización del segmento inicial, midiendo el tiempo de acceso a la información antes y después.

**Indicadores de validación:** al menos 60 % de los colaboradores invitados instala la aplicación durante el primer mes; 70 % de las consultas frecuentes se resuelve en autoservicio; la consulta de información laboral se completa en menos de 5 minutos.

**Debilidades y Oportunidades**

**Estrategia:** generación de confianza mediante una implementación sencilla. Reducir el impacto de la falta de trayectoria comercial de Flowboard mediante demostraciones funcionales, acompañamiento inicial y una comunicación clara de las funcionalidades incluidas en el producto.

**Sustento:** la oportunidad está en las organizaciones que todavía administran información mediante hojas de cálculo, documentos físicos y canales informales. El INEI registró en 2024 un total de 99 231 pequeñas empresas y 21 468 medianas y grandes, un universo de referencia de 120 699 organizaciones (INEI, 2025a). El mercado efectivo deberá delimitarse según ubicación, cantidad de colaboradores y nivel de digitalización.

**Tácticas:**

1. Ofrecer una demostración funcional del producto a cada organización interesada.
2. Entregar una guía de uso breve dirigida al analista de Recursos Humanos.
3. Dictar una sesión de capacitación de no más de 45 minutos.
4. Habilitar un canal de soporte directo durante el periodo de piloto.

**Indicadores de validación:** configuración inicial de una organización en un máximo de 30 minutos; respuesta a consultas del piloto en menos de 24 horas; valoración mínima de 4 sobre 5 en facilidad de uso.

**Fortalezas y Amenazas**

**Estrategia:** diferenciación basada en accesibilidad y seguridad móvil. Aprovechar el enfoque mobile-first, el funcionamiento con conectividad intermitente y la autenticación biométrica para diferenciar a Flowboard de competidores consolidados como Buk, Factorial y Rex+.

**Sustento:** la estrategia sigue los controles del OWASP Mobile Application Security Verification Standard, que exigen cifrar los datos sensibles almacenados localmente (MASVS-STORAGE-1 y MASVS-STORAGE-2) y requerir autenticación antes de exponer información altamente sensible (MASVS-AUTH-1 a MASVS-AUTH-3).

**Tácticas:**

1. Cifrar el almacenamiento local de la información sincronizada en el dispositivo.
2. Exigir verificación biométrica antes de mostrar remuneraciones, boletas y beneficios.
3. Guardar el token de sesión en almacenamiento seguro, sin conservar credenciales en texto plano.
4. Usar HTTPS en toda comunicación con el RESTful API.
5. Demostrar el modo sin conexión en la sustentación, desactivando la red durante la exposición.

**Indicadores de validación:** 100 % de los accesos a remuneraciones y beneficios protegidos por autenticación biométrica o un mecanismo alternativo seguro; 100 % de las comunicaciones con el API sobre HTTPS; al menos 95 % de la información previamente sincronizada consultable durante una interrupción temporal de internet.

**Debilidades y Amenazas**

**Estrategia:** especialización y control del alcance funcional. Evitar la competencia directa con plataformas que poseen más recursos, reconocimiento y módulos, concentrando el desarrollo en las necesidades principales de los segmentos seleccionados.

**Sustento:** Flowboard no calcula remuneraciones ni genera boletas de pago, y no realiza administración contable. Publica las boletas que carga el área de Recursos Humanos y muestra la remuneración asignada. Se presenta como una solución complementaria al sistema de planillas que la organización ya utiliza, especializada en centralizar la información laboral y facilitar el acceso móvil de los colaboradores.

**Tácticas:**

1. Destinar al menos el 80 % del esfuerzo de cada sprint a las funcionalidades del alcance aprobado.
2. Exigir criterios de aceptación y pruebas para el 100 % de las historias prioritarias.
3. Revisar y cerrar los defectos críticos antes de liberar cada versión piloto.

**Indicadores de validación:** cero defectos críticos abiertos al liberar la versión piloto; solicitudes aprobadas en menos de 24 horas; 100 % de solicitudes con estado y responsable registrados; retención superior al 90 % de las organizaciones del piloto después del primer periodo de evaluación.

## 2.2. Entrevistas

### 2.2.1. Diseño de entrevistas

En esta sección se presenta el diseño de las entrevistas dirigidas a los dos segmentos objetivo: personal de Recursos Humanos y colaboradores generales. Las preguntas se organizan para recoger características demográficas, contexto laboral, tecnología utilizada, canales de interacción, objetivos, frustraciones y expectativas, información que posteriormente sustenta los User Persona y los demás artefactos de Needfinding.

**Datos Demográficos Básicos**

- ¿Cuál es tu nombre completo, edad y distrito de residencia?
- ¿Cuál es tu estado civil y cómo está compuesta tu carga familiar (con quiénes vives, personas a cargo)?
- ¿Cuál es tu nivel de estudios alcanzado y en qué especialidad o área te formaste?

**Ocupación y Contexto Laboral**

- ¿En qué empresa trabajas actualmente, a qué rubro se dedica y aproximadamente cuántas personas laboran en ella?
- ¿Cuál es tu puesto de trabajo y cuánto tiempo llevas desempeñándolo?
- ¿Cómo describirías la relación general entre los colaboradores y el área de Recursos Humanos?

**Personalidad y Estilo de Trabajo**

- ¿Qué parte de tu rutina diaria disfrutas más en tu trabajo y cuál evitarías o delegarías si pudieras?
- Cuando surge un problema o imprevisto técnico/administrativo en tu día a día, ¿cómo sueles abordarlo?
- En general, ¿prefieres resolver las tareas de forma autónoma o consultando y coordinando constantemente con otros?

**Preguntas Principales**

**Segmento 1: Personal de Recursos Humanos**

- ¿Cómo está organizada la empresa a nivel de áreas? ¿El organigrama está documentado y actualizado en alguna plataforma?
- ¿Con qué herramientas gestionan actualmente los legajos e información de los empleados (Excel, carpetas físicas, software especializado)? Si usan un sistema, ¿cuál es su nombre?
- Cuando un colaborador solicita vacaciones o un permiso, ¿cuál es el flujo paso a paso para aprobarlo? ¿Cómo validan quién es el jefe directo autorizador?
- ¿Cómo llevan el control de los días de vacaciones acumulados, gozados y pendientes de cada trabajador?
- ¿Con qué frecuencia ocurren discrepancias con los empleados sobre sus días de vacaciones y cómo las resuelven?
- ¿Cómo registran y validan diariamente la asistencia, tardanzas o sobretiempos?
- ¿Cómo es el proceso actual para calcular la planilla y qué sistema utilizan para ello?
- ¿Cómo registran y controlan la entrega de beneficios (canastas, vales, bonos, gratificaciones)? ¿Han ocurrido omisiones?
- ¿Qué tipo de información suele pedirte el personal con más frecuencia de forma presencial o por mensajería?
- ¿Qué tareas de tu rutina sientes que te generan mayor sobrecarga o son excesivamente repetitivas?

**Segmento 2: Colaboradores Generales**

- ¿Sabes exactamente cuántos días de vacaciones tienes disponibles en este momento? ¿Cómo lo averiguaste la última vez?
- ¿Sabes qué beneficios te corresponden además de tu sueldo base?
- ¿Qué información de tu remuneración o boleta de pago puedes revisar por ti mismo y cuál debes solicitar obligatoriamente a RRHH?
- Si necesitaras solicitar vacaciones o un permiso médico ahora mismo, ¿cómo lo harías paso a paso?
- ¿Alguna vez has enviado una solicitud y no supiste en qué estado quedó? ¿Qué hiciste al respecto?
- ¿Tienes forma de revisar el historial de tus faltas, tardanzas o permisos registrados? ¿Has tenido alguna discrepancia con lo que RRHH tiene registrado?
- ¿Alguna vez has tenido algún inconveniente o retraso con el área de Recursos Humanos respecto a tus pagos, vacaciones o documentos?
- ¿Qué es lo que más te resulta molesto o lento del procedimiento actual para pedir cualquier trámite laboral?

**Preguntas complementarias**

- ¿Desde qué dispositivo trabajas la mayor parte del día (laptop, computadora de escritorio o celular)?
- ¿Qué tareas del trabajo prefieres o necesitas hacer desde una computadora y cuáles te gustaría resolver directamente desde tu teléfono móvil?
- ¿Con qué frecuencia necesitas realizar consultas laborales o marcar asistencia estando fuera de tu escritorio o en ruta?
- ¿Qué sistema operativo utilizas en tu smartphone (Android / iOS) y qué navegador web usas en la computadora?
- En una escala del 1 al 5, ¿qué tan cómodo te sientes aprendiendo a usar aplicaciones digitales nuevas? ¿Por qué esa nota?
- ¿Qué programas o aplicaciones usas a diario para trabajar (Excel, WhatsApp, Slack, correo, etc.)?
- ¿Por qué canal (correo electrónico, mensaje de WhatsApp, notificación push de app móvil) prefieres enterarte si te aprueban una solicitud o si se emite una boleta de pago?
- Si pudieras marcar tu asistencia o pedir un permiso desde una app en tu celular, ¿en qué momentos o circunstancias te sería más útil?
- ¿Qué aplicación o software (de uso personal o laboral) consideras un modelo de sencillez y facilidad de uso? ¿Por qué te gusta?
- ¿Conoces o has usado alguna otra plataforma de gestión de RRHH? ¿Qué te pareció esa experiencia?
- ¿Te sentirías cómodo consultando tus boletas de pago y datos personales desde una web o una app móvil de la empresa? ¿Existe algo que te genere dudas o desconfianza?
- Describe cómo sería tu flujo ideal de trabajo si no tuvieras ninguna de las limitaciones administrativas actuales.
- Si tuvieras que definir en una sola frase lo que más urge cambiar en la forma en que se gestiona la información laboral en tu empresa, ¿cuál sería?
- ¿Hay algún punto relevante sobre tu experiencia en el trabajo que no hayamos tocado y te gustaría agregar?

### 2.2.2. Registro de entrevistas

**Segmento 1:** **Personal de Recursos Humanos**

Las capturas de las seis entrevistas realizadas a ambos segmentos se presentan en las Figuras 12 a 17, cada una acompañada de su identificación y nota correspondiente.

**Entrevista 1:**

Nombre: Carmen Julia Elena Kichi Zavala 

Edad:  22 años

Distrito: Surco 

Link de la entrevista: https://upcedupe-my.sharepoint.com/:v:/g/personal/u202412270_upc_edu_pe/IQC6m7a-5-5dTYIIH2s8zv9xAad-6xZB91odTukuntZFmeI?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=6USPJ4

Timing donde inicia la entrevista: 00:00

Duración completa de la entrevista: 4 minutos 54 segundos 

**Figura 12:** *Captura de la entrevista del segmento de Recursos Humanos, entrevista 1*

![Entrevista de Recursos Humanos, entrevista 1](assets/Chapter-2/entrevista-1.PNG)

*Nota.* Captura del video de la entrevista de validación. Elaboración propia.

**Resumen de la entrevista:**

Carmen Julia Elena Kichi Zavala tiene 22 años, reside en el distrito de Surco, es soltera y vive con sus padres y su abuela. Es licenciada en Psicología Organizacional por la Universidad Norbert Wiener y se desempeña desde hace ocho meses como asistente de Reclutamiento y Selección en el área comercial de Grupo Carza (parte de Grupo Coril e Integra Retail), una empresa de retail de productos electrónicos, línea blanca, línea marrón y motos con cerca de 2,000 colaboradores a nivel nacional. Describe la relación con el personal como fluctuante y llena de imprevistos debido al volumen masivo de altas y bajas del sector comercial, lo que le exige operar con urgencia y generar cierta sobrecarga al coordinar entre 30 y 40 ingresos diarios. En su rutina disfruta gestionar la entrega de accesos y códigos de venta para nuevos colaboradores, pero le abruma la gestión de ceses por bajo rendimiento y el seguimiento manual e individualizado para la legalización notarial del formato Vida Ley.
En el aspecto tecnológico y operativo, Carmen utiliza mayoritariamente una laptop para el trabajo pesado y un celular corporativo para la comunicación fluida vía WhatsApp; navegadores como Microsoft Edge (aprovechando convenios con Copilot) y Chrome, e intercala herramientas como Excel, correo institucional y plataformas como Ecotech y Buk para la carga de legajos y datos de uniformes o tallas. Respecto a los procesos internos, la empresa cuenta con un organigrama documentado en el directorio de RR. HH. que no está a la vista directa del personal, mientras que las vacaciones se controlan de forma centralizada en Excel mediante fórmulas y se amortiguan con una cuponera de días libres administrada por Clima y Cultura. La asistencia se marca mediante huella digital en secretaría -aunque su contrato es no fiscalizable- y las notificaciones de convenios o beneficios se difunden por correo y grupos de WhatsApp.


**Entrevista 2:**

Nombre: José Vladimir Muñoz Toledo 

Edad: 25 años

Distrito: Pueblo Libre

Link de la entrevista: https://upcedupe-my.sharepoint.com/:v:/g/personal/u202412270_upc_edu_pe/IQC6m7a-5-5dTYIIH2s8zv9xAad-6xZB91odTukuntZFmeI?e=LU4tZ1&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifSwicGxheWJhY2tPcHRpb25zIjp7InN0YXJ0VGltZUluU2Vjb25kcyI6Mjk0LjY4fX0%3D

Timing donde inicia la entrevista: 04:54

Duración completa de la entrevista: 4 minutos 49 segundos

**Figura 13:** *Captura de la entrevista del segmento de Recursos Humanos, entrevista 2*

![Entrevista de Recursos Humanos, entrevista 2](assets/Chapter-2/entrevista-2.PNG)

*Nota.* Captura del video de la entrevista de validación. Elaboración propia.

**Resumen de la entrevista:**

José Vladimir Muñoz Toledo tiene 25 años, reside en el distrito de Pueblo Libre y es soltero. Vive con su hermano, depende aún de sus padres y no tiene personas a su cargo. Se encuentra cursando estudios universitarios en la carrera de Arquitectura y Urbanismo, y de forma paralela labora en una pequeña empresa familiar dedicada a la venta y distribución de productos para negocios, la cual cuenta con aproximadamente 25 colaboradores distribuidos en las áreas de administración, ventas, almacén y reparto. Describe una cultura de trabajo altamente familiar e informal, en la que las responsabilidades se asumen de manera dinámica y la jerarquía es vertical pero accesible, pues todos se conocen directamente. La relación de trabajo es cercana y no requiere de protocolos estructurados de comunicación corporativa, aunque carecen de un organigrama formal o actualizado en plataformas digitales.
En el plano operativo y tecnológico, la empresa no emplea softwares especializados de Gestión Humana ni sistemas automatizados para la validación de flujos. La administración de legajos e información de personal la realiza José junto a sus primos mediante hojas de cálculo en Excel, carpetas digitales compartidas y expedientes en físico archivados en fólderes manila por la gerencia. Las solicitudes de vacaciones o permisos no cuentan con una plataforma de autogestión: el colaborador lo conversa directamente con el jefe de área, quien coordina con la administración para verificar la disponibilidad de reemplazos antes de autorizarlo. El control de los días acumulados, gozados y pendientes se actualiza manualmente en fórmulas de Excel o anotaciones en papel, revisándose dicho archivo de forma previa a cualquier aprobación.


**Entrevista 3:**

Nombre: Jimena Vasquez 

Edad: 22 años

Distrito: Chorrillos

Link de la entrevista: https://upcedupe-my.sharepoint.com/:v:/g/personal/u202412270_upc_edu_pe/IQC6m7a-5-5dTYIIH2s8zv9xAad-6xZB91odTukuntZFmeI?e=Zg0vWd&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifSwicGxheWJhY2tPcHRpb25zIjp7InN0YXJ0VGltZUluU2Vjb25kcyI6NTgzLjgxfX0%3D

Timing donde inicia la entrevista: 09:43

Duración completa de la entrevista: 4 minutos 41 segundos

**Figura 14:** *Captura de la entrevista del segmento de Recursos Humanos, entrevista 3*

![Entrevista de Recursos Humanos, entrevista 3](assets/Chapter-2/entrevista-3.PNG)

*Nota.* Captura del video de la entrevista de validación. Elaboración propia.

**Resumen de la entrevista:**

Jimena Vasquez tiene 22 años, vive en el distrito de Chorrillos, es soltera, habita con su familia y no posee personas a su cargo. Es bachiller en Psicología con especialización en el área organizacional y de recursos humanos, y labora desde hace cuatro meses como asistente de RR. HH. en Manpower, una multinacional de gestión del talento y tercerización de servicios (RPO) con una amplia nómina de colaboradores distribuidos en sectores como retail y alimentos. Describe la relación con el personal como cercana y orientada al bienestar y la salud mental a través del área de People. En su rutina disfruta el contacto directo con postulantes durante las entrevistas y la exposición de ofertas de empleo, pero desearía automatizar el registro manual y repetitivo de información y la mensajería masiva por correo y WhatsApp. Ante imprevistos opera de forma autónoma buscando soluciones antes de escalar con su equipo o coordinadora, gestionando sus procesos con dinamismo bajo una estructura organizada en equipos como "multicuentas".
En el ámbito tecnológico e infraestructura, Ximena trabaja exclusivamente desde una laptop corporativa con restricciones de seguridad que le impiden acceder a bases de datos desde su celular (Android), aunque desearía contar con mayor movilidad para consultas urgentes. Su entorno digital diario incluye Google Chrome, Microsoft Teams para reuniones internas, Google Meet para entrevistas, Pandap, Google Forms, correo institucional y WhatsApp, además de un intranet corporativo estructurado donde consulta asignaciones, capacitaciones y el organigrama. La gestión de legajos se apoya en bases de datos e intensivos archivos de Excel; las vacaciones se coordinan formalmente por correo, se agendan en el calendario y se notifican vía intranet; y el marcaje de asistencia se efectúa mediante huella digital o photocheck en accesos automatizados. El cálculo de planillas y la entrega de beneficios son derivados a áreas específicas mediante sistemas internos integrados.

**Segmento 2: Colaboradores generales**

**Entrevista 1:**

Nombre: María Carmen Espichón Gaitán 

Edad: 25 años

Distrito: Lima

Link de la entrevista: https://upcedupe-my.sharepoint.com/:v:/g/personal/u202412270_upc_edu_pe/IQC6m7a-5-5dTYIIH2s8zv9xAad-6xZB91odTukuntZFmeI?e=2gzoo5&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifSwicGxheWJhY2tPcHRpb25zIjp7InN0YXJ0VGltZUluU2Vjb25kcyI6ODY0LjM5fX0%3D

Timing donde inicia la entrevista: 14:24

Duración completa de la entrevista: 5 minutos 43 segundos

**Figura 15:** *Captura de la entrevista del segmento de colaboradores, entrevista 1*

![Entrevista de colaboradores, entrevista 1](assets/Chapter-2/entrevista-4.PNG)

*Nota.* Captura del video de la entrevista de validación. Elaboración propia.

**Resumen de la entrevista:**

María Carmen Espichón Gaitán tiene 25 años, reside en Lima y es bachiller en Derecho especializada en las áreas corporativa y laboral. Labora en Ranza Comercial, una empresa de logística integral, almacenamiento y transporte, desempeñándose en el área administrativa como personal de horario no fiscalizable. Define la relación con Recursos Humanos (Gestión de Personas) como distante e insuficiente hacia el personal operativo de campo debido al alto volumen de procesos y la constante rotación, percibiendo que el área no logra captar las necesidades reales de los trabajadores. En su día a día coordina con gestoras asignadas y se apoya en Teams y herramientas colaborativas; sin embargo, lamenta que para el personal operativo la atención continúe siendo mayoritariamente presencial y física, lo cual exige largos desplazamientos dentro de los predios logísticos. Su mayor molestia administrativa radica en el retraso de las aprobaciones, la falta de notificaciones integradas y la aplicación de descuentos o penalidades injustificadas en boleta sin previo aviso ni explicación del desglose.
En el aspecto tecnológico, María Carmen trabaja principalmente desde una laptop y utiliza diariamente Hotmail, Microsoft Teams, SharePoint y OneDrive, manifestando un nivel de comodidad de 4/5 para aprender nuevas aplicaciones, siempre que se eviten inducciones burocráticas y se opte por interfaces intuitivas. Respecto a las herramientas de Gestión Humana, señala que la empresa emplea la plataforma web Tu Recibo para consultar boletas y tramitar vacaciones o permisos; no obstante, critica su falta de integración con el correo institucional y los canales de comunicación diaria. Esta desconexión provoca que los trámites se traspapelen a menos que se notifique verbalmente al jefe directo. Para solucionar esto, sugiere implementar una aplicación móvil centralizada e intuitiva que simplifique las consultas de saldos, mejore la automatización de asistencias —actualmente fragmentada entre marcación manual y lectores de huella— y reduzca significativamente los tiempos de respuesta.


**Entrevista 2:**

Nombre: Carolina Paz Reyes 

Edad: 25 años 

Distrito: Barranco 

Link de la entrevista: https://upcedupe-my.sharepoint.com/:v:/g/personal/u202412270_upc_edu_pe/IQC6m7a-5-5dTYIIH2s8zv9xAad-6xZB91odTukuntZFmeI?e=25BIVE&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifSwicGxheWJhY2tPcHRpb25zIjp7InN0YXJ0VGltZUluU2Vjb25kcyI6MTIwNy43NX19

Timing donde inicia la entrevista: 20:07

Duración completa de la entrevista: 3 minutos 29 segundos

**Figura 16:** *Captura de la entrevista del segmento de colaboradores, entrevista 2*

![Entrevista de colaboradores, entrevista 2](assets/Chapter-2/entrevista-5.PNG)

*Nota.* Captura del video de la entrevista de validación. Elaboración propia.

**Resumen de la entrevista:**

Carolina Paz Reyes tiene 25 años, reside en el distrito de Barranco, es soltera y vive con sus padres y su hermano mayor. Actualmente cursa el séptimo ciclo de la carrera de Química en la universidad y se desempeña desde hace cinco meses como cajera en Metro (cadena de supermercados e hipermercados del rubro de retail y comercio masivo). Describe la relación con el personal de Recursos Humanos como positiva y atenta a resolver dudas; sin embargo, en su trabajo operativo se limita a la atención en caja. Prefiere la autonomía en tareas sencillas para no saturar a los gerentes en horas de alta concurrencia. Ante la necesidad de consultar detalles específicos o entender desgloses de su boleta de pago, debe acudir presencialmente a RR. HH., ya que la plataforma solo le permite visualizar el documento final emitido.
En el plano digital y operativo, Carolina utiliza el sistema informático de la tienda para cobrar e interactúa desde su celular (Android) con aplicaciones de uso cotidiano como WhatsApp. Para revisar sus boletas de pago accede a la aplicación web Tu Recibo, pero critica la falta de autonomía y la dependencia de intermediarios o acercamientos presenciales para hacer seguimiento a sus trámites laborales. En caso de requerir vacaciones o permisos médicos, debe coordinar de forma manual con su jefe directo y presentar comprobantes físicos. Carolina evalúa su adaptabilidad digital en un 4/5 y sugiere que la prioridad urgente de la empresa sea implementar una sola aplicación móvil centralizada y accesible, que envíe notificaciones push al celular y permita solicitar permisos, marcar asistencia fuera de tienda y consultar saldos e información laboral sin burocracia.


**Entrevista 3:**

Nombre: Jean Paul Vila Barja

Edad: 19 años

Distrito: Cercado de Lima 

Link de la entrevista: https://upcedupe-my.sharepoint.com/:v:/g/personal/u202412270_upc_edu_pe/IQC6m7a-5-5dTYIIH2s8zv9xAad-6xZB91odTukuntZFmeI?e=s6pG18&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifSwicGxheWJhY2tPcHRpb25zIjp7InN0YXJ0VGltZUluU2Vjb25kcyI6MTM1Ni4wMX19

Timing donde inicia la entrevista: 22:36

Duración completa de la entrevista: 4 minutos 44 segundos

**Figura 17:** *Captura de la entrevista del segmento de colaboradores, entrevista 3*

![Entrevista de colaboradores, entrevista 3](assets/Chapter-2/entrevista-6.PNG)

*Nota.* Captura del video de la entrevista de validación. Elaboración propia.

**Resumen de la entrevista:**

Jean Paul Vila Barja tiene 19 años, vive en el Cercado de Lima y es soltero. Habita junto a sus padres, su hermana, una tía y sus abuelos maternos. Se encuentra cursando estudios universitarios de pregrado en la carrera de Ingeniería Mecatrónica y realiza en paralelo una especialización con la empresa Fintech. Al recordar su experiencia laboral como colaborador general en su anterior empresa, describe que la relación con el área de Administración y Recursos Humanos se manejaba de forma indirecta y dependiente de sus superiores; solía consultarles de manera presencial o vía correo electrónico para enterarse sobre los beneficios de ley o aclarar conceptos específicos en sus boletas de pago de los cuales solo podía verificar el monto final depositado y la adición de bonos.
En el aspecto operativo y de trámites internos, Jean Paul señala que el control de sus días de vacaciones disponibles no era transparente ni autogestionable, sino que dependía de los recordatorios verbales de su propio jefe inmediato según las horas trabajadas. Para solicitar vacaciones o permisos médicos debía seguir un flujo manual de varias etapas: primero avisar a su jefe, acudir a administración a generar la solicitud con justificación formal y adjuntar certificados médicos en caso de salud. Asimismo, experimentó la falta de seguimiento en las plataformas de la empresa al enviar una solicitud que no recibió respuesta oportuna de Recursos Humanos, viéndose obligado a recurrir directamente a su jefe directo para que intercediera ante el área administrativa y procediera con el trámite.

### 2.2.3. Análisis de entrevistas

En esta sección se analizan las entrevistas por segmento mediante características objetivas y subjetivas sustentadas en frecuencias y porcentajes. Los hallazgos permiten reconocer los patrones comunes de los entrevistados y sirven como evidencia para la construcción de los User Persona y la definición de las necesidades de la solución.

**Segmento 1:** **Personal de Recursos Humanos**

* **Características objetivas**
  * El 100% corresponde a adultos jóvenes de entre 22 y 25 años, un promedio exacto de 23 años. Todos son de estado civil soltero, conviven con algún familiar directo y el 100% carece de hijos o dependientes a su cargo.
  * El 66.7% cuenta con grado universitario completo en Psicología , habiéndose especializado en el área Organizacional y de Recursos Humanos. El 33.3% restante se encuentra en etapa de formación universitaria de pregrado en Arquitectura y Urbanismo mientras ejerce labores administrativas de Gestión Humana.
  * El 66.7% se desempeña en medianas a grandes corporaciones multinacionales (retail, masivo y servicios de RPO) gestionando nóminas de cientos a miles de trabajadores. El 33.3% restante labora en una PYME del sector comercio y distribución de productos comercializados por una estructura familiar de 25 colaboradores.
  * El 100% utiliza la laptop como su herramienta principal de trabajo diario. Adicionalmente, el 66.7% complementa sus funciones operativas con smartphones corporativos o personales con sistema operativo Android para la gestión inmediata de mensajes.
  * El 100% depende de manera crítica y continua de hojas de cálculo en Excel para llevar el control de legajos, datos de tallas, contrataciones y saldos vacacionales. Mientras el 66.7% cuenta con software o plataformas complementarias (Buk, Ecotech, intranets, Teams), el 33.3% opera sin software especializado, usando únicamente carpetas compartidas y archivos físicos en fólderes manila.
  * El 100% gestiona y valida las vacaciones de los empleados de forma manual mediante fórmulas de Excel, correos o coordinaciones directas con los jefes de área. Por su parte, el 66.7% registra la asistencia en sedes usando biometría (huella digital) o marcación por photocheck, aunque esta información permanece centralizada sin acceso directo para el trabajador.
  * El 100% emplea WhatsApp y el correo electrónico corporativo como los canales indispensables para la interacción diaria, el envío de documentación de ingreso y la difusión de novedades o beneficios.


* **Características subjetivas**
  * El 66.7% percibe la relación con el personal como altamente fluctuante, dinámica e impregnada de urgencias debido a la masividad en la rotación del sector comercial. El 33.3% restante la define como una relación cercana, informal e impregnada por la confianza de un entorno familiar.
  * El 100% expresa insatisfacción y cansancio por la ejecución de tareas mecánicas y repetitivas, destacando la carga manual de bases de datos en Excel, el envío uno a uno de mensajes por WhatsApp para solicitar documentos de ingreso y la persecución individualizada para la firma de formatos notariales como Vida Ley.
  * El 100% evidencia un estilo de trabajo proactivo y autónomo, abordando y resolviendo de manera independiente los imprevistos técnicos o administrativos del día a día antes de solicitar apoyo o escalar el inconveniente con los responsables de área.
  * El 100% posee una actitud positiva frente al aprendizaje de herramientas digitales, evaluándose con calificaciones de 4 y 5 sobre 5, manifestando un deseo explícito por automatizar los flujos repetitivos para optimizar el tiempo de respuesta y erradicar los registros manuales.


**Segmento 2: Colaboradores generales**

* **Características objetivas**
  * El 100% corresponde a jóvenes adultos de entre 19 y 25 años, un promedio exacto de 23 años. Todos son de estado civil soltero, conviven con algún familiar directo o de forma independiente y el 100% carece de hijos o dependientes a su cargo.
  * El 66.7% cuenta con grado profesional superior universitario en Derecho y Comunicación Social, habiéndose especializado en sus respectivas áreas. El 33.3% restante se encuentra en etapa de formación universitaria de pregrado en Ingeniería Mecatrónica mientras realiza capacitaciones técnicas complementarias.
  * El 100% labora o se ha desempeñado en empresas medianas y grandes de sectores diversos como logística integral y almacenamiento (Ranza Comercial), servicios financieros e industrias de consumo/servicios generales con nóminas que van desde los 100 hasta miles de colaboradores.
  * El 100% utiliza la laptop o computadora de escritorio como su dispositivo de trabajo principal. Adicionalmente, el 100% utiliza smartphones con sistema operativo Android y navegadores web como Google Chrome para complementar consultas cotidianas.
  * El 66.7% utiliza plataformas de gestión laboral de forma regular (Buk o Tu Recibo) para revisar boletas de pago o generar solicitudes, mientras que el 33.3% carece de herramientas de autogestión y depende del correo electrónico, hojas en Excel y archivos físicos administrados por jefaturas.
  * El 66.7% realiza la solicitud de vacaciones o permisos mediante flujos que requieren aprobación manual previa o validación verbal de sus jefes inmediatos, requiriendo en algunos casos la entrega física de justificantes. En contraste, el 33.3% realiza todo el proceso de autogestión de permisos y marcas desde una sola plataforma digital (Buk).
  * El 100% emplea el correo electrónico (Outlook/Hotmail) y WhatsApp como canales indispensables para coordinaciones diarias, seguimiento de solicitudes y consultas sobre pagos o beneficios con el área de Gestión Humana.

* **Características subjetivas**
  * El 66.7% percibe la relación con Recursos Humanos como distante, poco accesible o dependiente de la intermediación de sus jefes directos debido a la burocracia de los trámites. El 33.3% la define como una relación cercana, positiva y orientada a la integración y el bienestar del trabajador.
  * El 66.7% manifiesta insatisfacción por la falta de transparencia en los saldos de vacaciones, la demora en las aprobaciones y la falta de explicaciones claras sobre los conceptos o descuentos aplicados en la boleta de pago. El 33.3% no reporta molestias gracias a la centralización de datos en una plataforma fluida.
  * El 100% evidencia un estilo de trabajo autónomo, prefiriendo revisar y gestionar su propia información laboral por cuenta propia antes de requerir atención presencial o solicitar apoyo directo del personal administrativo.
  * El 100% posee una actitud sumamente positiva frente al aprendizaje de herramientas digitales, evaluándose con calificaciones de 4 y 5 sobre 5, manifestando preferencia por aplicaciones móviles intuitivas que centralizan su información y evitan desplazamientos físicos innecesarios.

## 2.3. Needfinding

### 2.3.1. User Personas

A partir del análisis de las entrevistas realizadas a los segmentos objetivo y de las características identificadas en el análisis de la competencia, se elaboraron los User Persona que representan a los principales perfiles de usuarios de la solución propuesta. Estos arquetipos permiten sintetizar las características objetivas y subjetivas más representativas de cada segmento. Los resultados se muestran en las Figuras 18 y 19.

Para la construcción de los perfiles se priorizaron los hallazgos con mayor recurrencia en las entrevistas. En el caso del personal de Recursos Humanos, se consideraron la responsabilidad sobre múltiples procesos de gestión, el uso diverso de herramientas digitales sin solución integrada, la carga asociada a procesos manuales, necesidad de contar con información actualizada y el interés por automatizar actividades repetitivas. Asimismo, se tomaron en cuenta los aspectos identificados en el análisis de la competencia para orientar las necesidades y expectativas que los usuarios podrían tener frente a una plataforma de gestión de recursos humanos.

**Segmento 1: Personal de Recursos Humanos:**

[https://drive.google.com/file/d/1AZk-z3Rep5obGpThNj6-C-Yr0lF1zQRa/view?usp=sharing](https://drive.google.com/file/d/1AZk-z3Rep5obGpThNj6-C-Yr0lF1zQRa/view?usp=sharing)

**Figura 18:** *User Persona del personal de Recursos Humanos*

![User Persona del personal de Recursos Humanos](assets/Chapter-2/userpersona-rrhh.png)

*Nota.* Arquetipo construido a partir de los hallazgos del segmento de Recursos Humanos. Elaboración propia.

**Segmento 2: Colaboradores generales:**

[https://drive.google.com/file/d/1H24zhUS9lUOTpHQOfmZr5WsJ-GQakHfv/view?usp=sharing](https://drive.google.com/file/d/1H24zhUS9lUOTpHQOfmZr5WsJ-GQakHfv/view?usp=sharing)

**Figura 19:** *User Persona de los colaboradores generales*

![User Persona de los colaboradores generales](assets/Chapter-2/userpersona-colaborador.png)

*Nota.* Arquetipo construido a partir de los hallazgos del segmento de colaboradores generales. Elaboración propia.

### 2.3.2. User Task Matrix

El User Task Matrix permite identificar y comparar las principales tareas que realizan los User Persona de los dos segmentos objetivo: Personal de Recursos Humanos y Colaboradores generales. Estas tareas son a partir de las entrevistas y del análisis de las necesidades y dificultades de ambos segmentos. Para cada tarea se establece su frecuencia e importancia, lo que se considera la recurrencia con la que forma parte de las actividades habituales del usuario y el impacto que tiene en el cumplimiento de sus objetivos.

Las tareas que se consideran corresponden a actividades que los usuarios realizan independientemente de la existencia de Flowboard. De esta forma, esta matriz permite reconocer aquellas actividades que requieren mayor atención durante el diseño de la solución, como aquellas que combinan una alta frecuencia con una alta importancia.

|  | Carlos (Personal de Recursos Humanos) |  | Maria  (Colaboradores generales) |  |
| :---- | ----- | :---: | ----- | :---: |
| Descripción | Importancia | Frecuencia | Importancia | Frecuencia |
| Gestionar información de los colaboradores | Alta | Alta | Baja | Media |
| Gestionar solicitudes de vacaciones y permisos | Alta | Alta | Media | Alta |
| Verificar saldos de vacaciones | Alta | Alta | Media | Alta |
| Revisar registros de asistencia, faltas y tardanzas | Alta | Alta | Media | Alta |
| Gestionar información de remuneraciones y pagos | Alta | Alta | Media | Alta |
| Gestionar y verificar beneficios laborales | Media | Alta | Media | Alta |
| Atender consultas sobre información laboral | Alta | Alta | Alta | Alta |
| Realizar seguimiento de solicitudes laborales | Alta | Alta | Media | Alta |

La matriz muestra que las tareas de mayor frecuencia e importancia para el personal de Recursos Humanos están relacionadas con la gestión de información de los colaboradores, vacaciones y permisos, asistencia, remuneraciones, beneficios y atención de consultas. Esto coincide con las entrevistas, donde los procesos manuales y la atención constante de requerimientos representan una carga administrativa importante.

Para los colaboradores generales, las tareas más importantes se concentran en consultar información laboral propia, solicitar vacaciones y permisos, revisar remuneraciones y beneficios, así como el seguimiento de solicitudes. Ambos segmentos coinciden en la necesidad de acceder a información laboral actualizada, aunque RR. HH. la gestiona y válida para múltiples trabajadores, mientras que el colaborador principalmente la consulta y realiza solicitudes sobre su propia información.

### 2.3.3. User Journey Mapping

En esta sección se presentan los User Journey Maps correspondientes a los segmentos objetivo de Personal de Recursos Humanos y Colaboradores generales. Los mapas representan el recorrido end-to-end que realizan los usuarios para gestionar y consultar información relacionada con su experiencia laboral, considerando sus objetivos, procesos actuales, problemas y oportunidades de mejora. Para este análisis se elaboran las versiones As-Is, por lo que se describe la situación actual de los usuarios sin considerar la existencia de Flowboard como solución. Cada User Journey Map se encuentra vinculado con el User Persona correspondiente, permitiendo representar de manera contextualizada las actividades y dificultades que caracterizan a cada segmento. Las Figuras 20 y 21 presentan los recorridos de ambos segmentos.

User Person: Carlos (Personal de Recursos Humanos)

[https://drive.google.com/file/d/1JgFk_QPVh6p1qQPIUVuZJsgqWHTbM8a3/view?usp=drive_link](https://drive.google.com/file/d/1JgFk_QPVh6p1qQPIUVuZJsgqWHTbM8a3/view?usp=drive_link)

**Figura 20:** *User Journey Map de Carlos, personal de Recursos Humanos*

![User Journey Map de Carlos](assets/Chapter-2/journeymap-rrhh.png)

*Nota.* Recorrido actual del personal de Recursos Humanos para gestionar información laboral. Elaboración propia.

User Person: Maria (Colaboradores generales)

[https://drive.google.com/file/d/1VpsNEBJ86U4SX1-fq1JKZ4VM0u86ITS1/view?usp=sharing](https://drive.google.com/file/d/1VpsNEBJ86U4SX1-fq1JKZ4VM0u86ITS1/view?usp=sharing)

**Figura 21:** *User Journey Map de María, colaboradora general*

![User Journey Map de María](assets/Chapter-2/journeymap-colaborador.png)

*Nota.* Recorrido actual de una colaboradora general para consultar y gestionar su información laboral. Elaboración propia.

### 2.3.4. Empathy Mapping

En esta sección se sintetizan las percepciones, necesidades, comportamientos, frustraciones y expectativas de cada User Persona mediante dos Empathy Maps. Las Figuras 22 y 23 presentan los resultados correspondientes al personal de Recursos Humanos y a los colaboradores generales, respectivamente.

Empathy Mapping: Carlos (Personal de Recursos Humanos)

[https://drive.google.com/file/d/1OZfx7c3dSI2i6q8S7OBEE9TNnxt2ZZy1/view?usp=sharing](https://drive.google.com/file/d/1OZfx7c3dSI2i6q8S7OBEE9TNnxt2ZZy1/view?usp=sharing)

**Figura 22:** *Empathy Map de Carlos, personal de Recursos Humanos*

![Empathy Map de Carlos](assets/Chapter-2/empathymap-rrhh.png)

*Nota.* Pensamientos, necesidades y comportamientos identificados para el segmento de Recursos Humanos. Elaboración propia.

Empathy Mapping: Maria (Colaboradores generales)

[https://drive.google.com/file/d/1skXF0GSe6V8XzgoDBz6cGJOsX_2forBP/view?usp=sharing](https://drive.google.com/file/d/1skXF0GSe6V8XzgoDBz6cGJOsX_2forBP/view?usp=sharing)

**Figura 23:** *Empathy Map de María, colaboradora general*

![Empathy Map de María](assets/Chapter-2/empathymap-colaborador.png)

*Nota.* Pensamientos, necesidades y comportamientos identificados para el segmento de colaboradores generales. Elaboración propia.

### 2.3.5. Big Picture Event Storming

En esta sección se presenta el proceso de Big Picture Event Storming realizado por el equipo para explorar el dominio de la gestión de personas y clima laboral. La actividad permitió identificar eventos relevantes, actores, comandos, políticas y relaciones entre los principales procesos del negocio. Las Figuras 24 a 28 muestran las capturas progresivas de la sesión colaborativa y sirven como evidencia de la evolución del modelado.

**Figura 24:** *Big Picture Event Storming, identificación inicial de eventos*

![Big Picture Event Storming, identificación inicial de eventos](assets/Chapter-2/bigpicture-1.png)

*Nota.* Primera captura de la sesión de identificación de eventos significativos del dominio. Elaboración propia.

**Figura 25:** *Big Picture Event Storming, organización de eventos*

![Big Picture Event Storming, organización de eventos](assets/Chapter-2/bigpicture-2.png)

*Nota.* Organización temporal de los eventos y procesos principales del negocio. Elaboración propia.

**Figura 26:** *Big Picture Event Storming, incorporación de actores y comandos*

![Big Picture Event Storming, incorporación de actores y comandos](assets/Chapter-2/bigpicture-3.png)

*Nota.* Incorporación de actores, comandos y elementos que participan en cada flujo. Elaboración propia.

**Figura 27:** *Big Picture Event Storming, identificación de reglas y problemas*

![Big Picture Event Storming, identificación de reglas y problemas](assets/Chapter-2/bigpicture-4.png)

*Nota.* Identificación de políticas, reglas de negocio y puntos de atención del dominio. Elaboración propia.

**Figura 28:** *Big Picture Event Storming, modelo consolidado*

![Big Picture Event Storming, modelo consolidado](assets/Chapter-2/bigpicture-5.png)

*Nota.* Versión consolidada del Big Picture Event Storming elaborado por el equipo. Elaboración propia.

Enlace de la figura: https://miro.com/app/board/uXjVHpKyn4g=/?share_link_id=676576188275

### 2.3.6. Ubiquitous Language

El Ubiquitous Language, o lenguaje ubicuo, tiene como objetivo establecer un vocabulario común, claro y consistente entre todas las personas involucradas en el proyecto, como los usuarios, responsables de recursos humanos, desarrolladores y contribuidores.

Este lenguaje permite que los conceptos relacionados con la gestión de recursos humanos y el funcionamiento de la aplicación tengan el mismo significado para todos los contribuidores. De esta manera, se evitan ambigüedades y se facilita la comunicación durante el análisis, desarrollo, documentación y mantenimiento del sistema.

| Término | Definición |
| ----- | ----- |
| Organization (Organización) | Empresa o institución que utiliza la plataforma para gestionar a sus colaboradores. |
| Employee (Colaborador) | Persona que forma parte de la organización y cuya información laboral es gestionada en la plataforma. |
| Employee Profile (Perfil del colaborador) | Conjunto de datos personales, laborales y organizacionales asociados a un colaborador. |
| Position (Puesto) | Cargo que ocupa un colaborador dentro de la organización, con funciones y condiciones definidas. |
| Area (Área) | Unidad organizativa que agrupa a un conjunto de colaboradores bajo una misma función o departamento. |
| Organizational Hierarchy (Jerarquía organizacional) | Empresa o institución que utiliza la aplicación para gestionar a sus colaboradores. |
| Position (Puesto) | Cargo que ocupa un colaborador dentro de la organización, con funciones y condiciones definidas. |
| Area (Área) | Unidad organizativa que agrupa a un conjunto de colaboradores bajo una misma función o departamento. |
| Organizational Hierarchy (Jerarquía organizacional) | Relación de dependencia entre áreas y entre colaboradores, que determina quién supervisa a quién y quién autoriza sus solicitudes. |
| Manager (Jefe directo) | Colaborador responsable de supervisar a uno o más colaboradores y de aprobar o rechazar sus solicitudes. |
| HR Officer (Responsable de Recursos Humanos) | Persona encargada de administrar la información laboral y los procesos relacionados con los colaboradores de la organización. |
| Employment Contract (Contrato laboral) | Registro que establece las condiciones y la duración de la relación laboral entre el colaborador y la organización. |
| Contract Type (Tipo de contrato) | Modalidad bajo la cual se establece la relación laboral, por ejemplo plazo indeterminado, plazo fijo o locación de servicios. |
| Hire Date (Fecha de ingreso) | Fecha en que inicia formalmente la relación laboral y a partir de la cual se computan la antigüedad y los derechos del colaborador. |
| Employment Status (Estado del colaborador) | Situación vigente del vínculo laboral: activo, cesado o suspendido. |
| Attendance (Asistencia) | Registro de la presencia del colaborador durante las jornadas laborales programadas. |
| Work Schedule (Jornada laboral) | Tiempo establecido durante el cual el colaborador debe realizar sus actividades. |
| Worked Hours (Horas de trabajo) | Cantidad de horas efectivamente registradas para un colaborador en un período determinado. |
| Late Arrival (Tardanza) | Ingreso del colaborador después del horario establecido por la organización. |
| Absence (Falta) | Inasistencia del colaborador durante una jornada laboral programada. |
| Attendance Record (Registro de asistencia) | Anotación individual de asistencia, tardanza o falta correspondiente a una fecha específica. |
| Assigned Salary (Sueldo asignado) | Remuneración establecida para un colaborador según su puesto y su contrato, que la plataforma registra y muestra sin calcularla. |
| Position Minimum Wage (Sueldo mínimo por puesto) | Remuneración mínima de referencia definida por la organización para un puesto determinado. |
| Benefit (Beneficio) | Compensación adicional a la remuneración que la organización otorga al colaborador. |
| Statutory Bonus (Gratificación) | Beneficio de periodicidad establecida que la organización entrega al colaborador. |
| Food Basket (Canasta) | Beneficio en especie que la organización entrega al colaborador en fechas determinadas. |
| Vacation (Vacaciones) | Período de descanso remunerado al que tiene derecho un colaborador. |
| Vacation Balance (Saldo de vacaciones) | Días de vacaciones disponibles para un colaborador en un momento dado, resultado de los días acumulados menos los días usados. |
| Accrued Days (Días acumulados) | Días de vacaciones generados por el colaborador según su antigüedad y su régimen laboral. |
| Used Days (Días usados) | Días de vacaciones que el colaborador ya ha gozado. |
| Request (Solicitud) | Petición formal que un colaborador dirige a la organización para obtener una autorización relacionada con su vínculo laboral. |
| Vacation Request (Solicitud de vacaciones) | Petición del colaborador para gozar una cantidad determinada de días de su saldo de vacaciones. |
| Leave Request (Solicitud de licencia) | Petición del colaborador para ausentarse durante un período por una causa contemplada por la organización. |
| Time-Off Request (Solicitud de permiso) | Petición del colaborador para ausentarse durante una fracción de la jornada o por un período breve. |
| Request Status (Estado de la solicitud) | Situación en la que se encuentra una solicitud dentro de su flujo: pendiente, aprobada o rechazada. |
| Approver (Aprobador) | Colaborador que, según la jerarquía organizacional, tiene la facultad de aprobar o rechazar una solicitud determinada. |
| Approval Workflow (Flujo de aprobación) | Secuencia mediante la cual una solicitud es dirigida a su aprobador, revisada y resuelta, dejando registro de quién la resolvió y cuándo. |
| Notification (Notificación) | Aviso que la organización dirige al colaborador o al aprobador para informar sobre el estado de una solicitud.

## 2.4. Requirements specification

### 2.4.1. User Stories

En esta sección se presentan las user stories que definen lo que Flowboard debe permitir hacer a cada tipo de usuario. Están agrupadas en épicas según los procesos que identificamos en las entrevistas y en el Event Storming, incluyen la gestión de colaboradores, la asistencia, las solicitudes, los beneficios, las boletas y el bienestar. Cada user story sigue la estructura "Como, quiero, para" y tiene sus criterios de aceptación en formato Gherkin usando Given, When, Then, lo que permite saber de forma clara cuándo una funcionalidad está terminada. También se incluyen user stories con rol Developer para el RESTful API, que no tiene interacción directa con el usuario final, y technical stories para aspectos como el despliegue y la seguridad.

| Epic ID | EP01 |
| :---- | :---- |
| **Title** | Identidad y control de acceso |
| **User** | Organización |
| **Priority** | Low |
| **User Stories** | US01 – US07 |
| **Description** | **Como** organización que expone información laboral sensible, **queremos** un mecanismo de identidad y control de acceso por rol, **para** garantizar que cada persona vea únicamente la información que le corresponde. |

| Epic ID | EP02 |
| :---- | :---- |
| **Title** | Gestión del colaborador y estructura organizacional |
| **User** | Área de Recursos Humanos |
| **Priority** | High |
| **User Stories** | US08 – US20 |
| **Description** | **Como** área de Recursos Humanos, **queremos** administrar el ciclo de vida del colaborador y la estructura de la organización en un único registro, **para** eliminar los archivos paralelos y disponer de una fuente única de verdad. |

| Epic ID | EP03 |
| :---- | :---- |
| **Title** | Control de asistencia |
| **User** | Área de Recursos Humanos |
| **Priority** | High |
| **User Stories** | US21 – US25 |
| **Description** | **Como** área de Recursos Humanos, **queremos** convertir las marcaciones en registros de asistencia interpretados, **para** disponer de información confiable sobre puntualidad, horas trabajadas y sobretiempo. |

| Epic ID | EP04 |
| :---- | :---- |
| **Title** | Gestión de solicitudes |
| **User** | Organización |
| **Priority** | High |
| **User Stories** | US26 – US36 |
| **Description** | **Como** organización, **queremos** un flujo de solicitudes con estados visibles y ruteo automático al aprobador, **para** reducir el tiempo de resolución y dar trazabilidad completa a cada trámite. |

| Epic ID | EP05 |
| :---- | :---- |
| **Title** | Beneficios y saldo de vacaciones |
| **User** | Organización |
| **Priority** | Medium |
| **User Stories** | US37 – US42 |
| **Description** | **Como** organización, **queremos** que cada colaborador vea los beneficios que le corresponden y su saldo de vacaciones actualizado, **para** eliminar las omisiones de entrega y las disputas por días. |

| Epic ID | EP06 |
| :---- | :---- |
| **Title** | Boletas de pago y estado de pagos |
| **User** | Organización |
| **Priority** | Medium |
| **User Stories** | US43 – US46 |
| **Description** | **Como** organización, **queremos** centralizar las boletas de pago y el estado de los depósitos, **para** que el colaborador acceda a sus comprobantes y Recursos Humanos controle qué pagos siguen pendientes. |

| Epic ID | EP07 |
| :---- | :---- |
| **Title** | Bienestar laboral |
| **User** | Organización |
| **Priority** | Low |
| **User Stories** | US47 – US51 |
| **Description** | **Como** organización, **queremos** interpretar las condiciones ambientales de nuestros espacios de trabajo, **para** identificar y corregir situaciones que afecten la salud ocupacional. |

| Epic ID | EP08 |
| :---- | :---- |
| **Title** | Landing Page |
| **User** | Startup |
| **Priority** | Low |
| **User Stories** | US52 – US57 |
| **Description** | **Como** startup, **queremos** un sitio público que comunique la propuesta de valor por segmento, **para** convertir visitantes en usuarios de la plataforma. |

| Epic ID | EP09 |
| :---- | :---- |
| **Title** | Servicios y despliegue |
| **User** | Equipo de desarrollo |
| **Priority** | Medium |
| **User Stories** | TS01 – TS06 |
| **Description** | **Como** equipo de desarrollo, **queremos** un RESTful API documentado, seguro y desplegado, **para** sostener la experiencia web sobre una arquitectura orientada a servicios. |

| Story ID | US01 |
| :---- | :---- |
| **Title** | Generación automática de credenciales |
| **User** | Personal de RRHH |
| **Priority** | Low |
| **Epic** | EP01 |
| **Description** | **Como** personal de RRHH, **quiero** que el sistema genere las credenciales de acceso al registrar un colaborador, **para** que pueda ingresar sin un trámite adicional. |
| **Acceptance Criteria** | **Escenario 1:** Generación exitosa<br>**Given** se registra con éxito a un colaborador con correo válido y sin cuenta asociada<br>**When** el sistema procesa la creación de la cuenta<br>**Then** se genera un nombre de usuario único<br>**And** se genera una contraseña temporal almacenada como hash<br>**And** la cuenta queda marcada con cambio de contraseña obligatorio.<br><br>**Escenario 2:** Nombre de usuario duplicado<br>**Given** ya existe una cuenta con el mismo nombre de usuario<br>**When** el sistema intenta crear la cuenta<br>**Then** la operación es rechazada<br>**And** se indica que el nombre de usuario ya está en uso.<br><br>**Escenario 3:** Colaborador con cuenta previa<br>**Given** el colaborador ya tiene una cuenta activa<br>**When** el sistema procesa nuevamente la creación<br>**Then** la operación no genera credenciales nuevas<br>**And** las credenciales existentes se conservan. |

| Story ID | US02 |
| :---- | :---- |
| **Title** | Inicio de sesión |
| **User** | Usuario (Personal de RRHH / Colaborador) |
| **Priority** | Low |
| **Epic** | EP01 |
| **Description** | **Como** usuario del sistema, **quiero** autenticarme con mis credenciales, **para** acceder a los módulos que corresponden a mi rol. |
| **Acceptance Criteria** | **Escenario 1:** Autenticación exitosa<br>**Given** existe un usuario con credenciales válidas y cuenta activa<br>**When** envía sus credenciales<br>**Then** el sistema lo autentica<br>**And** retorna un token de acceso con su rol.<br><br>**Escenario 2:** Credenciales inválidas<br>**Given** un usuario envía una contraseña incorrecta<br>**When** el sistema verifica las credenciales<br>**Then** el acceso es denegado<br>**And** el mensaje de error no revela si el error está en el usuario o en la contraseña.<br><br>**Escenario 3:** Cuenta de colaborador cesado<br>**Given** un usuario cuyo colaborador asociado tiene estado cesado<br>**When** envía credenciales correctas<br>**Then** el acceso es denegado<br>**And** se indica que la cuenta se encuentra inhabilitada. |

| Story ID | US03 |
| :---- | :---- |
| **Title** | Cambio obligatorio de contraseña temporal |
| **User** | Usuario (Personal de RRHH / Colaborador) |
| **Priority** | Low |
| **Epic** | EP01 |
| **Description** | **Como** colaborador que ingresa por primera vez, **quiero** definir mi propia contraseña, **para** que nadie más conozca mi clave de acceso. |
| **Acceptance Criteria** | **Escenario 1:** Redirección forzada<br>**Given** existe una cuenta marcada con cambio de contraseña obligatorio<br>**When** el usuario se autentica correctamente<br>**Then** el sistema restringe el acceso a cualquier recurso distinto del cambio de contraseña.<br><br>**Escenario 2:** Cambio exitoso de contraseña<br>**Given** un usuario està en el proceso de cambio obligatorio de contraseña<br>**When** define una contraseña que cumple con los requisitos mìnimos de seguridad<br>**Then** la contraseña se actualiza<br>**And** la marca de cambio obligatorio de contraseña se elimina.<br><br>**Escenario 3:** Contraseña que no cumple los requisitos mínimos de seguridad<br>**Given** un usuario está en el proceso de cambio obligatorio<br>**When** define una contraseña que no cumple la longitud o complejidad mínima<br>**Then** la operación es rechazada<br>**And** se indican los requisitos incumplidos. |

| Story ID | US04 |
| :---- | :---- |
| **Title** | Cierre de sesión |
| **User** | Usuario (Personal de RRHH / Colaborador) |
| **Priority** | Low |
| **Epic** | EP01 |
| **Description** | **Como** usuario del sistema, **quiero** cerrar mi sesión, **para** evitar que otra persona acceda a mi información desde el mismo equipo. |
| **Acceptance Criteria** | **Escenario 1:** Cierre exitoso<br>**Given** hay un usuario con sesión activa<br>**When** solicita cerrar la sesión<br>**Then** el token de acceso queda invalidado.<br><br>**Escenario 2:** Uso de token invalidado<br>**Given** existe un token que ya fue invalidado<br>**When** se utiliza para consultar un recurso protegido<br>**Then** el sistema deniega la petición debido a que el usuario no cuenta con la autorización requerida. |

| Story ID | US05 |
| :---- | :---- |
| **Title** | Asignación y cambio de rol |
| **User** | Personal de RRHH |
| **Priority** | Low |
| **Epic** | EP01 |
| **Description** | **Como** personal de RRHH, **quiero** modificar el rol de una cuenta, **para** otorgar o retirar privilegios administrativos. |
| **Acceptance Criteria** | **Escenario 1:** Cambio exitoso<br>**Given** existe una cuenta y un rol válido<br>**When** se procesa el cambio de rol<br>**Then** los permisos de la cuenta se actualizan.<br><br>**Escenario 2:** Rol inexistente<br>**Given** un rol no definido en el sistema<br>**When** se intenta asignarlo<br>**Then** la operación es rechazada<br>**And** se indica que el rol no es válido.<br><br>**Escenario 3:** Última cuenta administrativa<br>**Given** existe una única cuenta activa con rol de RRHH<br>**When** se intenta cambiar su rol a colaborador<br>**Then** la operación es rechazada<br>**And** se indica que debe existir al menos una cuenta con rol de RRHH. |

| Story ID | US06 |
| :---- | :---- |
| **Title** | Restablecimiento de contraseña |
| **User** | Personal de RRHH |
| **Priority** | Low |
| **Epic** | EP01 |
| **Description** | **Como** personal de RRHH, **quiero** restablecer la contraseña de un colaborador, **para** devolverle el acceso cuando la ha olvidado. |
| **Acceptance Criteria** | **Escenario 1:** Restablecimiento exitoso<br>**Given** existe una cuenta activa<br>**When** se solicita el restablecimiento de contraseña<br>**Then** se genera una contraseña temporal<br>**And** la cuenta queda marcada con cambio de contraseña obligatorio.<br><br>**Escenario 2:** Cuenta inhabilitada<br>**Given** existe una cuenta asociada a un colaborador cesado<br>**When** se solicita el restablecimiento de contraseña<br>**Then** la operación es rechazada.<br>**And** se indica que debe existir al menos una cuenta con rol de RRHH. |

| Story ID | US07 |
| :---- | :---- |
| **Title** | Restricción de acceso por rol |
| **User** | Personal de RRHH |
| **Priority** | Low |
| **Epic** | EP01 |
| **Description** | **Como** organización sujeta a la Ley de Protección de Datos Personales, **queremos** que cada consulta se restrinja según el rol del solicitante, **para** impedir que un colaborador acceda a información de terceros. |
| **Acceptance Criteria** | **Escenario 1:** Acceso a información propia<br>**Given** un colaborador está autenticado<br>**When** consulta su propia información<br>**Then** el sistema retorna los datos solicitados.<br><br>**Escenario 2:** Acceso a información de terceros<br>**Given** un colaborador autenticado con rol estándar está usando la aplicación<br>**When** consulta información asociada a otro colaborador<br>**Then** el sistema deniega la petición debido a que el usuario no cuenta con la autorización requerida.<br><br>**Escenario 3:** Acceso administrativo<br>**Given** un usuario con rol de RRHH está usando la aplicación<br>**When** consulta información de cualquier colaborador<br>**Then** el sistema retorna los datos solicitados. |

| Story ID | US08 |
| :---- | :---- |
| **Title** | Registro de un nuevo colaborador |
| **User** | Personal de RRHH |
| **Priority** | High |
| **Epic** | EP02 |
| **Description** | **Como** personal de RRHH, **quiero** registrar el perfil completo de un colaborador, **para** iniciar su ciclo de vida en la organización. |
| **Acceptance Criteria** | **Escenario 1:** Registro exitoso<br>**Given** se tiene los datos personales válidos con documento de identidad único del colaborador<br>**When** se procesa el registro<br>**Then** el colaborador es creado con estado activo<br>**And** se emite el evento que da origen a sus credenciales de acceso.<br><br>**Escenario 2:** Campos obligatorios incompletos<br>**Given** se tiene un registro con campos obligatorios vacíos<br>**When** el sistema valida la solicitud<br>**Then** la operación es rechazada<br>**And** se detallan los campos faltantes.<br><br>**Escenario 3:** Documento de identidad duplicado<br>**Given** se ingresa al formulario un documento de identidad que ya pertenece a un colaborador activo<br>**When** se intenta registrar el nuevo perfil<br>**Then** la operación es rechazada<br>**And** se indica la duplicidad. |

| Story ID | US09 |
| :---- | :---- |
| **Title** | Gestión del catálogo de áreas |
| **User** | Personal de RRHH |
| **Priority** | High |
| **Epic** | EP02 |
| **Description** | **Como** personal de RRHH, **quiero** crear y actualizar las áreas de la organización, **para** reflejar su estructura sin depender de cambios en el sistema. |
| **Acceptance Criteria** | **Escenario 1:** Creación exitosa<br>**Given** un nombre de área que no existe<br>**When** se registra el área<br>**Then** el área creada queda disponible para asignación del personal.<br><br>**Escenario 2:** Nombre duplicado<br>**Given** se ingresa un nombre de área ya registrado<br>**When** se intenta crear el área<br>**Then** la operación es rechazada.<br><br>**Escenario 3:** Área con colaboradores asignados<br>**Given** existe un área con al menos un colaborador activo<br>**When** se intenta desactivarla<br>**Then** la operación es rechazada<br>**And** se indica que primero deben reasignarse los colaboradores que la integran. |

| Story ID | US10 |
| :---- | :---- |
| **Title** | Asignación de área y posición |
| **User** | Personal de RRHH |
| **Priority** | High |
| **Epic** | EP02 |
| **Description** | **Como** personal de RRHH, **quiero** asignar o actualizar el área y la posición de un colaborador, **para** reflejar sus responsabilidades dentro de la organización. |
| **Acceptance Criteria** | **Escenario 1:** Asignación exitosa<br>**Given** un colaborador existente ya posee una combinación válida de área y posición<br>**When** se ejecuta la nueva asignación<br>**Then** el perfil laboral queda actualizado.<br><br>**Escenario 2:** Área o posición inexistente<br>**Given** se proporciona un identificador de área o posición no registrado<br>**When** se intenta la asignación<br>**Then** la operación es rechazada.<br><br>**Escenario 3:** Trazabilidad del cambio<br>**Given** un colaborador ya tenía una posición asignada<br>**When** se le asigna una nueva<br>**Then** se registra el cambio con su fecha para conservar la trazabilidad. |

| Story ID | US11 |
| :---- | :---- |
| **Title** | Asignación del jefe directo |
| **User** | Personal de RRHH |
| **Priority** | High |
| **Epic** | EP02 |
| **Description** | **Como** personal de RRHH, **quiero** asignar un jefe directo a cada colaborador, **para** definir las líneas de reporte y habilitar el ruteo de aprobaciones. |
| **Acceptance Criteria** | **Escenario 1:** Asignación válida<br>**Given** dos colaboradores están activos en el sistema y son distintos<br>**When** se establece la línea de reporte<br>**Then** el perfil del colaborador queda referenciando a su jefe.<br><br>**Escenario 2:** Autojefatura<br>**Given** existe un colaborador con status activo en el sistema<br>**When** se intenta asignarlo como su propio jefe<br>**Then** la operación es rechazada.<br><br>**Escenario 3:** Ciclo en la jerarquía<br>**Given** un colaborador que ya figura como jefe directo o indirecto del designado<br>**When** se intenta establecer la relación inversa<br>**Then** la operación es rechazada<br>**And** se indica que generaría un ciclo. |

| Story ID | US12 |
| :---- | :---- |
| **Title** | Consulta del organigrama general |
| **User** | Personal de RRHH / Colaborador |
| **Priority** | High |
| **Epic** | EP02 |
| **Description** | **Como** usuario del sistema, **quiero** visualizar el organigrama completo de la organización, **para** entender su estructura jerárquica. |
| **Acceptance Criteria** | **Escenario 1:** Construcción del árbol<br>**Given** existen colaboradores activos con sus líneas de reporte definidas<br>**When** se solicita el organigrama general<br>**Then** se retorna una estructura jerárquica que parte de los colaboradores sin jefe directo.<br><br>**Escenario 2:** Colaborador sin jefe asignado<br>**Given** un colaborador activo cuyo jefe fue cesado<br>**When** se construye el organigrama<br>**Then** el colaborador aparece bajo un nodo de pendiente de reasignación.<br><br>**Escenario 3:** Organización sin jerarquía definida<br>**Given** ningún colaborador tiene jefe directo asignado<br>**When** se solicita el organigrama<br>**Then** se retorna una estructura plana con todos los colaboradores en el primer nivel. |

| Story ID | US13 |
| :---- | :---- |
| **Title** | Consulta del organigrama por área |
| **User** | Personal de RRHH / Colaborador |
| **Priority** | High |
| **Epic** | EP02 |
| **Description** | **Como** usuario del sistema, **quiero** visualizar el organigrama de un área específica, **para** entender cómo se organiza esa unidad. |
| **Acceptance Criteria** | **Escenario 1:** Rama del área<br>**Given** existe un área con colaboradores y jerarquía definida<br>**When** se solicita su organigrama<br>**Then** se retorna únicamente la rama correspondiente a esa área.<br><br>**Escenario 2:** Área sin colaboradores<br>**Given** existe un área sin colaboradores asignados<br>**When** se solicita su organigrama<br>**Then** se retorna una estructura vacía sin generar error. |

| Story ID | US14 |
| :---- | :---- |
| **Title** | Actualización de datos del colaborador |
| **User** | Personal de RRHH |
| **Priority** | High |
| **Epic** | EP02 |
| **Description** | **Como** personal de RRHH, **quiero** actualizar la información personal y de contacto de un colaborador, **para** mantener el registro al día. |
| **Acceptance Criteria** | **Escenario 1:** Actualización exitosa<br>**Given** un colaborador existe y tiene todos sus datos válidos<br>**When** se procesa la actualización con la nueva información<br>**Then** los datos quedan modificados<br>**And** se registra la fecha de la modificación.<br><br>**Escenario 2:** Formato de dato inválido<br>**Given** se ingresa una fecha de nacimiento posterior a la fecha actual o un correo con formato incorrecto<br>**When** se validan los datos<br>**Then** la operación es rechazada<br>**And** se indican los errores de validación.<br><br>**Escenario 3:** Colaborador inexistente<br>**Given** se intenta registrar una actualización de datos con un identificador no registrado<br>**When** se intenta la actualización<br>**Then** la operación es rechazada. |

| Story ID | US15 |
| :---- | :---- |
| **Title** | Cese de un colaborador |
| **User** | Personal de RRHH |
| **Priority** | High |
| **Epic** | EP02 |
| **Description** | **Como** personal de RRHH, **quiero** registrar el cese de un colaborador con su motivo, **para** que su estado refleje su situación real. |
| **Acceptance Criteria** | **Escenario 1:** Cese exitoso<br>**Given** existe un colaborador activo sin subordinados asignados<br>**When** se registra el cese con motivo y fecha<br>**Then** el estado cambia a cesado<br>**And** se emite el evento que inhabilita su cuenta de acceso.<br><br>**Escenario 2:** Jefe con subordinados<br>**Given** un colaborador que figura como jefe directo de otros<br>**When** se intenta registrar su cese<br>**Then** la operación es rechazada<br>**And** se indica que debe reasignarse a sus subordinados.<br><br>**Escenario 3:** Colaborador ya cesado<br>**Given** un colaborador con estado cesado<br>**When** se intenta registrar nuevamente su cese<br>**Then** la operación es rechazada. |

| Story ID | US16 |
| :---- | :---- |
| **Title** | Reincorporación de un colaborador |
| **User** | Personal de RRHH |
| **Priority** | High |
| **Epic** | EP02 |
| **Description** | **Como** personal de RRHH, **quiero** reincorporar a un colaborador cesado, **para** gestionar su retorno a la organización. |
| **Acceptance Criteria** | **Escenario 1:** Reincorporación exitosa<br>**Given** se tiene un colaborador con estado cesado<br>**When** se registra la reincorporación con su nueva asignación de área y posición<br>**Then** el estado cambia a activo<br>**And** se registra la fecha de reingreso.<br><br>**Escenario 2:** Estado no elegible<br>**Given** un colaborador tiene como estado activo o suspendido<br>**When** se intenta la reincorporación<br>**Then** la operación es rechazada. |

| Story ID | US17 |
| :---- | :---- |
| **Title** | Carga de documentos del expediente |
| **User** | Personal de RRHH |
| **Priority** | High |
| **Epic** | EP02 |
| **Description** | **Como** personal de RRHH, **quiero** adjuntar documentos al expediente de un colaborador, **para** mantener su legajo digital completo. |
| **Acceptance Criteria** | **Escenario 1:** Carga exitosa<br>**Given** un archivo válido con un tipo de documento del catálogo permitido<br>**When** se asocia al colaborador<br>**Then** el documento queda registrado y disponible para consulta.<br><br>**Escenario 2:** Tipo de documento no permitido<br>**Given** un tipo de documento fuera del catálogo<br>**When** se intenta la carga<br>**Then** la operación es rechazada.<br><br>**Escenario 3:** Archivo que excede el tamaño permitido<br>**Given** un archivo mayor al límite establecido<br>**When** se intenta la carga<br>**Then** la operación es rechazada<br>**And** se indica el límite vigente. |

| Story ID | US18 |
| :---- | :---- |
| **Title** | Consulta del expediente documental |
| **User** | Colaborador |
| **Priority** | High |
| **Epic** | EP02 |
| **Description** | **Como** colaborador, **quiero** consultar y descargar los documentos de mi expediente, **para** disponer de mis contratos y constancias sin solicitarlos |
| **Acceptance Criteria** | **Escenario 1:** Consulta propia<br>**Given** un colaborador autenticado con documentos registrados<br>**When** consulta su expediente<br>**Then** se retorna la lista de sus documentos con su tipo y fecha de carga.<br><br>**Escenario 2:** Expediente de terceros<br>**Given** un colaborador con rol estándar<br>**When** intenta consultar el expediente de otro colaborador<br>**Then** el sistema deniega la petición debido a que el usuario no cuenta con la autorización requerida. |

| Story ID | US19 |
| :---- | :---- |
| **Title** | Consulta del perfil laboral propio |
| **User** | Colaborador |
| **Priority** | High |
| **Epic** | EP02 |
| **Description** | **Como** colaborador, **quiero** visualizar mi información personal, laboral y de jerarquía, **para** verificar que mis datos estén correctos. |
| **Acceptance Criteria** | **Escenario 1:** Lectura exitosa<br>**Given** un colaborador autenticado<br>**When** solicita su perfil<br>**Then** se retornan sus datos personales, su área, su posición y el nombre de su jefe directo.<br><br>**Escenario 2:** Colaborador sin jefe asignado<br>**Given** un colaborador sin línea de reporte definida<br>**When** solicita su perfil<br>**Then** se retorna el perfil<br>**And** el campo de jefe directo se presenta como no asignado. |

| Story ID | US20 |
| :---- | :---- |
| **Title** | Búsqueda y filtrado de colaboradores |
| **User** | Personal de RRHH |
| **Priority** | High |
| **Epic** | EP02 |
| **Description** | **Como** personal de RRHH, **quiero** buscar colaboradores por distintos criterios, **para** localizar perfiles con rapidez. |
| **Acceptance Criteria** | **Escenario 1:** Búsqueda por texto<br>**Given** un texto de búsqueda<br>**When** se aplica el filtro<br>**Then** se retornan los colaboradores cuyo nombre, apellido o documento coincidan con el filtro aplicado.<br><br>**Escenario 2:** Filtrado combinado<br>**Given** se selecciona un área y un estado laboral<br>**When** se aplica el filtro<br>**Then** se retornan únicamente los colaboradores que cumplen ambos criterios.<br><br>**Escenario 3:** Sin coincidencias<br>**Given** se ingresan criterios que ningún registro cumple<br>**When** se procesa la consulta<br>**Then** se retorna un conjunto vacío sin generar error. |

| Story ID | US21 |
| :---- | :---- |
| **Title** | Procesamiento de marcaciones |
| **User** | Personal de RRHH |
| **Priority** | High |
| **Epic** | EP03 |
| **Description** | **Como** personal de RRHH, **quiero** que el sistema convierta las marcaciones en registros de asistencia, **para** disponer de información interpretada sin cálculo manual. |
| **Acceptance Criteria** | **Escenario 1:** Jornada completa<br>**Given** se registran una marcación de entrada y una de salida para un colaborador en una misma fecha<br>**When** el sistema procesa las marcaciones<br>**Then** se genera un registro con horas efectivas calculadas<br>**And** se clasifica como puntual o tardanza según el horario de la posición.<br><br>**Escenario 2:** Marcación de salida ausente<br>**Given** se registra una marcación de entrada sin su salida correspondiente<br>**When** el sistema procesa la fecha<br>**Then** el registro se clasifica como incompleto<br>**And** las horas efectivas quedan sin calcular.<br><br>**Escenario 3:** Ausencia total<br>**Given** es una fecha laborable sin marcaciones para un colaborador activo<br>**When** el sistema procesa la fecha<br>**Then** se genera un registro clasificado como inasistencia. |

| Story ID | US22 |
| :---- | :---- |
| **Title** | Consulta del historial de asistencia propio |
| **User** | Colaborador |
| **Priority** | High |
| **Epic** | EP03 |
| **Description** | **Como** colaborador, **quiero** revisar mi historial de asistencia, **para** verificar mis marcaciones y detectar discrepancias |
| **Acceptance Criteria** | **Escenario 1:** Consulta con datos<br>**Given** un colaborador autenticado con registros en el período consultado<br>**When** solicita su historial<br>**Then** se retornan sus registros con fecha, hora de entrada, hora de salida y clasificación.<br><br>**Escenario 2:** Período sin registros<br>**Given** un período sin registros para el colaborador<br>**When** solicita su historial<br>**Then** se retorna un conjunto vacío.<br><br>**Escenario 3:** Historial de terceros<br>**Given** un colaborador con rol estándar<br>**When** intenta consultar el historial de otro colaborador<br>**Then** la petición es rechazada. |

| Story ID | US23 |
| :---- | :---- |
| **Title** | Consulta de asistencia por colaborador |
| **User** | Personal de RRHH |
| **Priority** | High |
| **Epic** | EP03 |
| **Description** | **Como** personal de RRHH, **quiero** consultar la asistencia de un colaborador en un rango de fechas, **para** revisar casos específicos. |
| **Acceptance Criteria** | **Escenario 1:** Consulta exitosa<br>**Given** se ingresa al filtro un colaborador y un rango de fechas válido<br>**When** se procesa la consulta<br>**Then** se retornan sus registros del período con su clasificación.<br><br>**Escenario 2:** Rango de fechas inválido<br>**Given** se ingresa una fecha de inicio posterior a la fecha de fin<br>**When** se valida la consulta<br>**Then** la operación es rechazada. |

| Story ID | US24 |
| :---- | :---- |
| **Title** | Reporte de asistencia por área |
| **User** | Personal de RRHH |
| **Priority** | High |
| **Epic** | EP03 |
| **Description** | **Como** personal de RRHH, **quiero** consultar la asistencia agregada por área, **para** identificar dónde se concentran las tardanzas e inasistencias. |
| **Acceptance Criteria** | **Escenario 1:** Reporte con datos<br>**Given** un área y un período con registros<br>**When** se genera el reporte<br>**Then** se retorna el total de puntualidad, tardanzas e inasistencias del área.<br><br>**Escenario 2:** Área sin registros<br>**Given** un área sin colaboradores con registros en el período<br>**When** se genera el reporte<br>**Then** se retornan totales en cero sin generar error. |

| Story ID | US25 |
| :---- | :---- |
| **Title** | Reporte de horas trabajadas y sobretiempo |
| **User** | Personal de RRHH |
| **Priority** | High |
| **Epic** | EP03 |
| **Description** | **Como** personal de RRHH, **quiero** consultar las horas trabajadas y el sobretiempo por colaborador y por área, **para** sustentar decisiones sobre carga de trabajo. |
| **Acceptance Criteria** | **Escenario 1:** Cálculo por colaborador<br>**Given** un colaborador con registros completos en un período<br>**When** se genera el reporte<br>**Then** se retornan sus horas efectivas de trabajo y sus horas de sobretiempo acumuladas.<br><br>**Escenario 2:** Cálculo por área<br>**Given** un área con varios colaboradores<br>**When** se genera el reporte del período<br>**Then** se retorna el total de horas y de sobretiempo del área. |

| Story ID | US26 |
| :---- | :---- |
| **Title** | Catálogo de tipos de solicitud |
| **User** | Personal de RRHH |
| **Priority** | High |
| **Epic** | EP04 |
| **Description** | **Como** personal de RRHH, **quiero** definir los tipos de solicitud y los campos que cada uno exige, **para** adaptar el sistema a los trámites de la organización. |
| **Acceptance Criteria** | **Escenario 1:** Creación exitosa<br>**Given** se tiene un nombre de tipo no registrado<br>**When** se crea el tipo con sus campos requeridos y su indicador de adjunto obligatorio<br>**Then** el tipo queda disponible para su uso.<br><br>**Escenario 2:** Tipo duplicado<br>**Given** un nombre de tipo ya registrado<br>**When** se intenta crearlo<br>**Then** la operación es rechazada.<br><br>**Escenario 3:** Tipo en uso<br>**Given** existe un tipo de solicitud con solicitudes asociadas<br>**When** se intenta eliminar<br>**Then** la operación es rechazada<br>**And** se ofrece desactivarlo en su lugar. |

| Story ID | US27 |
| :---- | :---- |
| **Title** | Creación de una solicitud |
| **User** | Colaborador |
| **Priority** | High |
| **Epic** | EP04 |
| **Description** | **Como** colaborador, **quiero** enviar una solicitud seleccionando su tipo, **para** tramitar vacaciones, licencias o permisos sin recurrir a canales informales. |
| **Acceptance Criteria** | **Escenario 1:** Creación exitosa<br>**Given** un tipo de solicitud es seleccionado y todos sus campos requeridos están completos<br>**When** se envía la solicitud<br>**Then** queda registrada en estado en proceso<br>**And** se asigna al aprobador correspondiente.<br><br>**Escenario 2:** Campos requeridos incompletos<br>**Given** un tipo de solicitud con campos obligatorios tiene algunos campos sin completar<br>**When** se intenta enviar<br>**Then** la operación es rechazada<br>**And** se detallan los campos faltantes.<br><br>**Escenario 3:** Adjunto obligatorio ausente<br>**Given** un tipo de solicitud exige documento de sustento<br>**When** se envía sin archivo adjunto<br>**Then** la operación es rechazada. |

| Story ID | US28 |
| :---- | :---- |
| **Title** | Validación de saldo al solicitar vacaciones |
| **User** | Personal de RRHH |
| **Priority** | High |
| **Epic** | EP04 |
| **Description** | **Como** personal de RRHH, **quiero** que las solicitudes que descuentan un saldo lo validen antes de registrarse, **para** impedir que se aprueben días que el colaborador no tiene. |
| **Acceptance Criteria** | **Escenario 1:** Saldo suficiente<br>**Given** un colaborador tiene saldo de vacaciones disponible mayor o igual a los días solicitados<br>**When** se envía la solicitud<br>**Then** la solicitud queda registrada.<br><br>**Escenario 2:** Saldo insuficiente<br>**Given** un colaborador tiene saldo menor a los días solicitados<br>**When** se intenta enviar la solicitud<br>**Then** la operación es rechazada<br>**And** se informa el saldo disponible. |

| Story ID | US29 |
| :---- | :---- |
| **Title** | Ruteo de la solicitud al aprobador |
| **User** | Personal de RRHH |
| **Priority** | High |
| **Epic** | EP04 |
| **Description** | **Como** personal de RRHH, **quiero** que cada solicitud se dirija automáticamente a quien corresponda, **para** que ninguna quede sin responsable asignado. |
| **Acceptance Criteria** | **Escenario 1:** Ruteo al jefe directo<br>**Given** un colaborador tiene un jefe directo asignado<br>**When** se crea su solicitud<br>**Then** la solicitud queda asignada a ese jefe.<br><br>**Escenario 2:** Colaborador sin jefe asignado<br>**Given** un colaborador no tiene línea de reporte definida<br>**When** se crea su solicitud<br>**Then** la solicitud queda asignada al área de Recursos Humanos. |

| Story ID | US30 |
| :---- | :---- |
| **Title** | Seguimiento de solicitudes propias |
| **User** | Colaborador |
| **Priority** | High |
| **Epic** | EP04 |
| **Description** | **Como** colaborador, **quiero** consultar el estado de mis solicitudes, **para** saber en qué punto se encuentran sin preguntar a nadie. |
| **Acceptance Criteria** | **Escenario 1:** Consulta con resultados<br>**Given** un colaborador tiene solicitudes registradas<br>**When** consulta su listado<br>**Then** se retornan sus solicitudes con tipo, fecha, estado y aprobador asignado.<br><br>**Escenario 2:** Filtrado por estado<br>**Given** se selecciona un estado de el filtro por estado<br>**When** se aplica el filtro<br>**Then** se retornan únicamente las solicitudes en ese estado.<br><br>**Escenario 3:** Sin solicitudes<br>**Given** un colaborador no tiene solicitudes registradas<br>**When** consulta su listado<br>**Then** se retorna un conjunto vacío. |

| Story ID | US31 |
| :---- | :---- |
| **Title** | Cancelación de una solicitud propia |
| **User** | Colaborador |
| **Priority** | High |
| **Epic** | EP04 |
| **Description** | **Como** colaborador, **quiero** cancelar una solicitud que aún no ha sido resuelta, **para** corregir un envío equivocado. |
| **Acceptance Criteria** | **Escenario 1:** Cancelación exitosa<br>**Given** el colaborador tiene una solicitud propia en estado en proceso<br>**When** se solicita su cancelación<br>**Then** la solicitud cambia su estado a cancelada<br>**And** el movimiento queda registrado en su historial.<br><br>**Escenario 2:** Solicitud ya resuelta<br>**Given** una solicitud es aprobada o rechazada<br>**When** se intenta cancelar<br>**Then** la operación es rechazada. |

| Story ID | US32 |
| :---- | :---- |
| **Title** | Bandeja de solicitudes por atender |
| **User** | Aprobador |
| **Priority** | High |
| **Epic** | EP04 |
| **Description** | **Como** encargado de aprobar determinadas solicitudes, **quiero** consultar las solicitudes que me corresponde resolver, **para** priorizar mi atención. |
| **Acceptance Criteria** | **Escenario 1:** Listado con filtros<br>**Given** un aprobador tiene solicitudes asignadas<br>**When** consulta su bandeja filtrando por tipo o por antigüedad<br>**Then** se retornan las solicitudes pendientes que cumplen los criterios.<br><br>**Escenario 2:** Bandeja vacía<br>**Given** un aprobador sin solicitudes pendientes<br>**When** consulta su bandeja<br>**Then** se retorna un conjunto vacío. |

| Story ID | US33 |
| :---- | :---- |
| **Title** | Aprobación de una solicitud |
| **User** | Aprobador |
| **Priority** | High |
| **Epic** | EP04 |
| **Description** | **Como** encargado de aprobar determinadas solicitudes, **quiero** aprobar una solicitud, **para** autorizar el trámite del colaborador. |
| **Acceptance Criteria** | **Escenario 1:** Aprobación exitosa<br>**Given** una solicitud asignada al aprobador en estado en proceso<br>**When** se registra la aprobación<br>**Then** el estado cambia a aprobado<br>**And** el movimiento queda registrado con su autor y su fecha.<br><br>**Escenario 2:** Solicitud ya resuelta<br>**Given** una solicitud ya está en estado aprobado o rechazado<br>**When** se intenta aprobar<br>**Then** la operación es rechazada.<br><br>**Escenario 3:** Aprobador no autorizado<br>**Given** una solicitud es asignada a otro aprobador<br>**When** se intenta resolver<br>**Then** la petición es rechazada por falta de autorización. |

| Story ID | US34 |
| :---- | :---- |
| **Title** | Rechazo con motivo obligatorio |
| **User** | Aprobador |
| **Priority** | High |
| **Epic** | EP04 |
| **Description** | **Como** encargado de aprobar determinadas solicitudes, **quiero** rechazar una solicitud indicando el motivo, **para** que el colaborador entienda la decisión. |
| **Acceptance Criteria** | **Escenario 1:** Rechazo exitoso<br>**Given** una solicitud tiene como estado en proceso y un motivo de rechazo<br>**When** se registra el rechazo<br>**Then** el estado cambia a rechazado<br>**And** el motivo queda almacenado y visible para el solicitante.<br><br>**Escenario 2:** Rechazo sin motivo<br>**Given** una solicitud en estado en proceso<br>**When** se intenta rechazar sin indicar motivo<br>**Then** la operación es rechazada<br>**And** se indica que el motivo es obligatorio. |

| Story ID | US35 |
| :---- | :---- |
| **Title** | Devolución a revisión |
| **User** | Aprobador |
| **Priority** | High |
| **Epic** | EP04 |
| **Description** | **Como** aprobador, **quiero** devolver una solicitud al colaborador pidiéndole información adicional, **para** poder resolverla con sustento suficiente. |
| **Acceptance Criteria** | **Escenario 1:** Devolución exitosa<br>**Given** una solicitud se encuentra en estado en proceso<br>**And** tiene un comentario del aprobador<br>**When** se registra la devolución<br>**Then** el estado cambia a en revisión<br>**And** el comentario queda visible para el solicitante.<br><br>**Escenario 2:** Reenvío por el colaborador<br>**Given** una solicitud tiene el estado en revisión<br>**When** el solicitante adjunta la información pedida y reenvía<br>**Then** el estado vuelve a en proceso<br>**And** la solicitud regresa a la bandeja del aprobador. |

| Story ID | US36 |
| :---- | :---- |
| **Title** | Notificación de cambio de estado |
| **User** | Colaborador |
| **Priority** | High |
| **Epic** | EP04 |
| **Description** | **Como** colaborador, **quiero** recibir un aviso cuando cambia el estado de mi solicitud, **para** enterarme sin tener que revisar la plataforma. |
| **Acceptance Criteria** | **Escenario 1:** Notificación al resolver<br>**Given** una solicitud que cambia su estado a aprobado, rechazado o en revisión<br>**When** se registra el cambio de estado<br>**Then** el sistema emite una notificación dirigida al solicitante con el nuevo estado.<br><br>**Escenario 2:** Notificación al aprobador<br>**Given** una solicitud es enviada por un colaborador<br>**When** se asigna a su aprobador<br>**Then** el sistema emite una notificación dirigida a ese aprobador. |

| Story ID | US37 |
| :---- | :---- |
| **Title** | Catálogo de beneficios |
| **User** | Personal de RRHH |
| **Priority** | Medium |
| **Epic** | EP05 |
| **Description** | **Como** personal de RRHH, **quiero** definir los tipos de beneficio que otorga la organización, **para** administrarlos de forma uniforme. |
| **Acceptance Criteria** | **Escenario 1:** Creación exitosa<br>**Given** un nombre de beneficio no registrado<br>**When** se crea el tipo indicando si maneja saldo y en qué unidad se mide<br>**Then** el tipo queda disponible para asignación.<br><br>**Escenario 2:** Nombre duplicado<br>**Given** un nombre de beneficio ya registrado<br>**When** se intenta crear<br>**Then** la operación es rechazada. |

| Story ID | US38 |
| :---- | :---- |
| **Title** | Asignación de beneficios |
| **User** | Personal de RRHH |
| **Priority** | Medium |
| **Epic** | EP05 |
| **Description** | **Como** personal de RRHH, **quiero** asignar beneficios a un colaborador o a un área completa, **para** registrar a quién le corresponde cada incentivo. |
| **Acceptance Criteria** | **Escenario 1:** Asignación individual<br>**Given** hay un colaborador activo y un tipo de beneficio vigente<br>**When** se registra la asignación con su período<br>**Then** el beneficio queda asociado al colaborador.<br><br>**Escenario 2:** Asignación por área<br>**Given** un área tiene colaboradores activos<br>**When** se registra la asignación del beneficio al área<br>**Then** el beneficio queda asociado a todos sus colaboradores activos.<br><br>**Escenario 3:** Asignación duplicada en el mismo período<br>**Given** un colaborador ya tiene ese beneficio asignado en el período<br>**When** se intenta asignar nuevamente<br>**Then** la operación es rechazada. |

| Story ID | US39 |
| :---- | :---- |
| **Title** | Registro de entrega de beneficio |
| **User** | Personal de RRHH |
| **Priority** | Medium |
| **Epic** | EP05 |
| **Description** | **Como** personal de RRHH, **quiero** registrar la entrega efectiva de un beneficio, **para** llevar control de lo que ya se otorgó. |
| **Acceptance Criteria** | **Escenario 1:** Registro exitoso<br>**Given** hay un beneficio asignado y aún no entregado<br>**When** se registra la entrega con su fecha<br>**Then** el beneficio queda marcado como entregado.<br><br>**Escenario 2:** Beneficio ya entregado<br>**Given** un beneficio con entrega registrada<br>**When** se intenta registrar nuevamente<br>**Then** la operación es rechazada. |

| Story ID | US40 |
| :---- | :---- |
| **Title** | Consulta de beneficios propios |
| **User** | Colaborador |
| **Priority** | Medium |
| **Epic** | EP05 |
| **Description** | **Como** colaborador, **quiero** ver en un solo lugar los beneficios que me corresponden, **para** saber a qué tengo derecho sin preguntar. |
| **Acceptance Criteria** | **Escenario 1:** Consulta con beneficios<br>**Given** un colaborador tiene beneficios asignados<br>**When** consulta su panel<br>**Then** se retornan sus beneficios vigentes y los ya entregados, con su período.<br><br>**Escenario 2:** Sin beneficios asignados<br>**Given** un colaborador aparece sin beneficios registrados<br>**When** consulta su panel<br>**Then** se retorna un conjunto vacío. |

| Story ID | US41 |
| :---- | :---- |
| **Title** | Cálculo del saldo de vacaciones |
| **User** | Personal de RRHH |
| **Priority** | Medium |
| **Epic** | EP05 |
| **Description** | **Como** personal de RRHH, **quiero** mantener actualizado el saldo de vacaciones de cada colaborador, **para** eliminar el cálculo manual y las discrepancias. |
| **Acceptance Criteria** | **Escenario 1:** Consulta del saldo<br>**Given** un colaborador activo tiene antigüedad registrada<br>**When** se consulta su saldo de vacaciones<br>**Then** se retornan sus días acumulados, sus días usados y sus días disponibles.<br><br>**Escenario 2:** Descuento por aprobación<br>**Given** una solicitud de vacaciones cambia a estado aprobado<br>**When** se procesa el cambio<br>**Then** los días de la solicitud se suman a los días usados del colaborador.<br><br>**Escenario 3:** Reversión por cancelación<br>**Given** una solicitud de vacaciones aprobada que posteriormente se anula<br>**When** se procesa la anulación<br>**Then** los días se descuentan de los días usados. |

| Story ID | US42 |
| :---- | :---- |
| **Title** | Ajuste manual del saldo de vacaciones |
| **User** | Personal de RRHH |
| **Priority** | Medium |
| **Epic** | EP05 |
| **Description** | **Como** personal de RRHH, **quiero** ajustar el saldo de vacaciones de un colaborador registrando el motivo, **para** corregir casos que el cálculo automático no contempla |
| **Acceptance Criteria** | **Escenario 1:** Ajuste exitoso<br>**Given** un colaborador con saldo registrado de vacaciones y un motivo de ajuste<br>**When** se registra el ajuste<br>**Then** el saldo se modifica<br>**And** el movimiento queda en el historial con su autor y su motivo de cambio.<br><br>**Escenario 2:** Ajuste sin motivo<br>**Given** un ajuste sin motivo indicado<br>**When** se intenta registrar<br>**Then** la operación es rechazada. |

| Story ID | US43 |
| :---- | :---- |
| **Title** | Carga de boletas de pago |
| **User** | Personal de RRHH |
| **Priority** | Medium |
| **Epic** | EP06 |
| **Description** | **Como** personal de RRHH, **quiero** cargar las boletas de pago de un período, **para** ponerlas a disposición de los colaboradores. |
| **Acceptance Criteria** | **Escenario 1:** Carga y revisión exitosa<br>**Given** el área de planillas ha enviado un archivo válido de boletas para un período<br>**When** el personal de RRHH procesa la carga y validación<br>**Then** las boletas quedan registradas en estado "En revisión" y listas para ser publicadas.<br><br>**Escenario 2:** Publicación de boletas a los colaboradores<br>**Given** un lote de boletas previamente cargadas y en estado "En revisión"<br>**When** el personal de RRHH autoriza la publicación masiva o individual<br>**Then** la vista del sistema se actualiza y las boletas quedan disponibles para que los colaboradores puedan consultarlas y descargarlas.<br><br>**Escenario 3:** Formato de archivo no permitido<br>**Given** un archivo enviado por planillas con un formato distinto al permitido<br>**When** el personal de RRHH intenta procesarlo en el sistema<br>**Then** la operación es rechazada y se muestra un mensaje de error con el formato correcto.<br><br>**Escenario 4:** Boleta duplicada<br>**Given** ya existe una boleta registrada para un colaborador en el mismo período<br>**When** se intenta cargar una nueva versión para el mismo período<br>**Then** la operación advierte la duplicidad, es rechazada temporalmente<br>**And** el sistema ofrece la opción de reemplazar la existente o cancelar la acción. |

| Story ID | US44 |
| :---- | :---- |
| **Title** | Consulta de boletas propias |
| **User** | Colaborador |
| **Priority** | Medium |
| **Epic** | EP06 |
| **Description** | **Como** colaborador, **quiero** consultar y descargar mis boletas de pago filtrando por período, **para** disponer de mis comprobantes cuando los necesito. |
| **Acceptance Criteria** | **Escenario 1:** Consulta con resultados<br>**Given** un colaborador tiene boletas registradas<br>**When** consulta filtrando por período<br>**Then** se retornan sus boletas con su fecha de emisión.<br><br>**Escenario 2:** Descarga de boleta propia<br>**Given** una boleta perteneciente al colaborador autenticado<br>**When** solicita su descarga<br>**Then** el sistema entrega el archivo. |

| Story ID | US45 |
| :---- | :---- |
| **Title** | Control del estado de pago |
| **User** | Personal de RRHH |
| **Priority** | Medium |
| **Epic** | EP06 |
| **Description** | **Como** personal de RRHH, **quiero** registrar y actualizar el estado de pago de cada boleta, **para** saber qué depósitos siguen pendientes. |
| **Acceptance Criteria** | **Escenario 1:** Actualización exitosa<br>**Given** una boleta tiene estado pendiente<br>**When** se registra el pago con su fecha<br>**Then** el estado cambia a pagado.<br><br>**Escenario 2:** Estado observado<br>**Given** una boleta tiene una incidencia en el depósito<br>**When** se registra el estado observado con su motivo<br>**Then** el motivo queda almacenado y visible para Recursos Humanos. |

| Story ID | US46 |
| :---- | :---- |
| **Title** | Reporte de pagos por área y período |
| **User** | Personal de RRHH |
| **Priority** | Medium |
| **Epic** | EP06 |
| **Description** | **Como** personal de RRHH, **quiero** consultar el estado de los pagos filtrando por área y período, **para** identificar rápidamente los depósitos pendientes. |
| **Acceptance Criteria** | **Escenario 1:** Consulta con filtros<br>**Given** un área y un período son seleccionados<br>**When** se genera el reporte<br>**Then** se retornan las boletas del período con su estado de pago.<br><br>**Escenario 2:** Filtrado por estado pendiente<br>**Given** el estado pendiente es seleccionado como filtro<br>**When** se genera el reporte<br>**Then** se retornan únicamente las boletas cuyo depósito no se ha registrado. |

| Story ID | US47 |
| :---- | :---- |
| **Title** | Registro de espacios de trabajo |
| **User** | Personal de RRHH |
| **Priority** | Low |
| **Epic** | EP07 |
| **Description** | **Como** personal de RRHH, **quiero** registrar los espacios y oficinas de la organización, **para** asociar sus mediciones ambientales. |
| **Acceptance Criteria** | **Escenario 1:** Registro exitoso<br>**Given** se ingresa un nombre de espacio no registrado y su ubicación<br>**When** se crea el espacio<br>**Then** queda disponible para registrar dispositivos para la medición de su ambiente.<br><br>**Escenario 2:** Nombre duplicado<br>**Given** un nombre de espacio ya está registrado<br>**When** se intenta crear<br>**Then** la operación es rechazada. |

| Story ID | US48 |
| :---- | :---- |
| **Title** | Registro y asociación de dispositivos ambientales |
| **User** | Personal de RRHH |
| **Priority** | Low |
| **Epic** | EP07 |
| **Description** | **Como** personal de RRHH, **quiero** registrar y asociar dispositivos de medición a un espacio de trabajo, **para** comenzar a capturar los datos ambientales de la oficina. |
| **Acceptance Criteria** | **Escenario 1:** Asociación exitosa de dispositivos<br>**Given** un espacio de trabajo previamente registrado y un dispositivo con código/identificador válido y sin asignar<br>**When** se vinculan ambos en el sistema<br>**Then** el dispositivo queda asociado al espacio y habilitado para enviar lecturas.<br><br>**Escenario 2:** Dispositivo ya registrado o en uso<br>**Given** un dispositivo que ya se encuentra vinculado a otro espacio de la organización<br>**When** se intenta registrar o asignar nuevamente<br>**Then** la operación es rechazada y se muestra un mensaje de advertencia.<br><br>**Escenario 3:** Dispositivo inexistente o inválido<br>**Given** un código de dispositivo que no existe en el inventario del sistema<br>**When** se intenta asociar al espacio<br>**Then** la operación es rechazada. |

| Story ID | US49 |
| :---- | :---- |
| **Title** | Definición de umbrales por métrica |
| **User** | Personal de RRHH |
| **Priority** | Low |
| **Epic** | EP07 |
| **Description** | **Como** personal de RRHH, **quiero** definir los rangos de cada métrica ambiental, **para** que el sistema clasifique las lecturas según criterios propios de la organización. |
| **Acceptance Criteria** | **Escenario 1:** Definición exitosa<br>**Given** que el usuario selecciona una métrica ambiental y define rangos numéricos continuos sin vacíos ni superposiciones para cada nivel de indicador (por ejemplo: óptimo, moderado, crítico)<br>**When** se confirma el registro de los umbrales<br>**Then** el sistema almacena la configuración y quedan vigentes de manera inmediata para clasificar las lecturas entrantes.<br><br>**Escenario 2:** Rangos solapados o superpuestos<br>**Given** que al definir los niveles de una métrica se ingresan valores numéricos que se superponen entre dos categorías (por ejemplo, Nivel A de 0 a 20 y Nivel B de 15 a 30\)<br>**When** el sistema ejecuta la validación de los rangos<br>**Then** la operación es rechazada y se muestra una alerta indicando el conflicto de solapamiento.<br><br>**Escenario 3:** Vacíos o discontinuidad entre rangos<br>**Given** que al establecer los umbrales de una métrica quedan espacios numéricos sin cubrir entre un nivel y otro<br>**When** se intenta guardar la configuración<br>**Then** la operación es rechazada y se solicita completar los intervalos faltantes. |

| Story ID | US50 |
| :---- | :---- |
| **Title** | Consulta de indicadores ambientales |
| **User** | Personal de RRHH |
| **Priority** | Low |
| **Epic** | EP07 |
| **Description** | **Como** personal de RRHH, **quiero** consultar el estado ambiental de un espacio, **para** detectar condiciones que afecten a los colaboradores. |
| **Acceptance Criteria** | **Escenario 1:** Consulta con lecturas vigentes<br>**Given** un espacio con lecturas recientes de temperatura, iluminación y calidad del aire<br>**When** se consulta su estado<br>**Then** se retorna un indicador de salud por cada métrica según los umbrales definidos.<br><br>**Escenario 2:** Espacio sin lecturas recientes<br>**Given** un espacio cuya última lectura excede el período de vigencia<br>**When** se consulta su estado<br>**Then** se informa que la información no está actualizada<br>**And** no se emite un indicador.<br><br>**Escenario 3:** Condición crítica<br>**Given** una lectura que cae en el rango de peligro<br>**When** se consulta el estado del espacio<br>**Then** el indicador correspondiente se retorna en nivel de peligro. |

| Story ID | US51 |
| :---- | :---- |
| **Title** | Histórico y tendencia por métrica |
| **User** | Personal de RRHH |
| **Priority** | Low |
| **Epic** | EP07 |
| **Description** | **Como** personal de RRHH, **quiero** revisar la evolución de una métrica ambiental en el tiempo, **para** distinguir un episodio puntual de un problema persistente. |
| **Acceptance Criteria** | **Escenario 1:** Consulta exitosa de datos históricos<br>**Given** que se selecciona un espacio de trabajo específico, una métrica ambiental y un rango de fechas que contiene registros almacenados<br>**When** el usuario solicita el reporte histórico<br>**Then** el sistema procesa la consulta y retorna la serie cronológica completa de lecturas correspondientes a dicho período.<br><br>**Escenario 2:** Período sin lecturas registradas<br>**Given** un espacio y una métrica donde el rango de fechas consultado no posee datos guardados<br>**When** se solicita la consulta histórica<br>**Then** el sistema retorna una serie vacía acompañada de un aviso indicando la ausencia de registros en el intervalo seleccionado.<br><br>**Escenario 3:** Rango de fechas inválido o futuras<br>**Given** que se ingresa un rango de fechas con una fecha de inicio posterior a la fecha final o que abarca un período futuro<br>**When** se intenta consultar el histórico<br>**Then** la operación es rechazada y se muestra un mensaje de error solicitando corregir los límites del intervalo. |

| Story ID | US52 |
| :---- | :---- |
| **Title** | Sección principal con propuesta de valor |
| **User** | Visitante |
| **Priority** | High |
| **Epic** | EP08 |
| **Description** | **Como** visitante, **quiero** entender en pocos segundos qué resuelve Flowboard, **para** decidir si me interesa seguir leyendo. |
| **Acceptance Criteria** | **Escenario 1:** Carga de la sección principal<br>**Given** un visitante que accede al sitio<br>**When** se carga la página<br>**Then** se presenta el nombre del producto, su propuesta de valor y una acción principal visible sin desplazamiento.<br><br>**Escenario 2:** Visualización en dispositivo móvil<br>**Given** un visitante que accede desde un viewport menor a 600 píxeles<br>**When** se carga la página<br>**Then** el contenido se presenta en una sola columna sin desplazamiento horizontal. |

| Story ID | US53 |
| :---- | :---- |
| **Title** | Llamados a la acción por segmento |
| **User** | Visitante |
| **Priority** | High |
| **Epic** | EP08 |
| **Description** | **Como** visitante, **quiero** acceder directamente a la vista que corresponde a mi perfil, **para** no perder tiempo navegando. |
| **Acceptance Criteria** | **Escenario 1:** Acceso del segmento de Recursos Humanos<br>**Given** un visitante en la sección dirigida a Recursos Humanos<br>**When** activa su llamado a la acción<br>**Then** el sistema lo dirige a la vista de acceso del panel de administración.<br><br>**Escenario 2:** Acceso del segmento de colaboradores<br>**Given** un visitante en la sección dirigida a colaboradores<br>**When** activa su llamado a la acción<br>**Then** el sistema lo dirige a la vista de acceso del portal de autogestión. |

| Story ID | US54 |
| :---- | :---- |
| **Title** | Presentación de funcionalidades |
| **User** | Visitante |
| **Priority** | High |
| **Epic** | EP08 |
| **Description** | **Como** visitante, **quiero** conocer qué hace la plataforma, **para** evaluar si cubre lo que mi organización necesita. |
| **Acceptance Criteria** | **Escenario 1:** Listado de funcionalidades<br>**Given** un visitante que recorre el sitio<br>**When** llega a la sección de funcionalidades<br>**Then** se presentan los módulos de la plataforma con una descripción breve de cada uno.<br><br>**Escenario 2:** Coherencia con el alcance<br>**Given** la sección de funcionalidades<br>**When** se revisa su contenido<br>**Then** ninguna funcionalidad descrita excede el alcance declarado del producto. |

| Story ID | US55 |
| :---- | :---- |
| **Title** | Cambio de idioma del sitio |
| **User** | Visitante |
| **Priority** | High |
| **Epic** | EP08 |
| **Description** | **Como** visitante, **quiero** leer el sitio en mi idioma, **para** comprender la propuesta sin barreras. |
| **Acceptance Criteria** | **Escenario 1:** Cambio a español<br>**Given** el sitio presentado en inglés<br>**When** el visitante selecciona el español latinoamericano<br>**Then** todo el contenido textual se presenta en ese idioma.<br><br>**Escenario 2:** Persistencia de la preferencia<br>**Given** un visitante que seleccionó un idioma<br>**When** navega a otra página del sitio<br>**Then** el idioma seleccionado se conserva |

| Story ID | US56 |
| :---- | :---- |
| **Title** | Acceso a términos y política de privacidad |
| **User** | Visitante |
| **Priority** | High |
| **Epic** | EP08 |
| **Description** | **Como** visitante, **quiero** consultar los términos del servicio y la política de privacidad, **para** conocer cómo se tratarán los datos de mi organización. |
| **Acceptance Criteria** | **Escenario 1:** Acceso desde el pie de página<br>**Given** un visitante en cualquier página del sitio<br>**When** activa el enlace correspondiente en el pie de página<br>**Then** se presenta el documento solicitado.<br><br>**Escenario 2:** Contenido del tratamiento de datos<br>**Given** la política de privacidad<br>**When** se consulta su contenido<br>**Then** incluye la referencia al marco legal de protección de datos personales aplicable. |

| Story ID | US57 |
| :---- | :---- |
| **Title** | Navegación accesible del sitio |
| **User** | Visitante |
| **Priority** | High |
| **Epic** | EP08 |
| **Description** | **Como** visitante que usa lector de pantalla o navega con teclado, **quiero** recorrer el sitio sin obstáculos, **para** acceder a la misma información que el resto. |
| **Acceptance Criteria** | **Escenario 1:** Navegación por teclado<br>**Given** un visitante que navega usando el teclado<br>**When** recorre los elementos interactivos<br>**Then** cada uno recibe un foco visible en un orden lógico.<br><br>**Escenario 2:** Estructura semántica<br>**Given** el sitio cargado<br>**When** se inspecciona su estructura<br>**Then** las regiones principales están identificadas con atributos ARIA<br>**And** las imágenes informativas cuentan con texto alternativo. |

| Story ID | TS01 |
| :---- | :---- |
| **Title** | Documentación del API con OpenAPI |
| **User** | Developer |
| **Priority** | Medium |
| **Epic** | EP09 |
| **Description** | **Como** Developer, **quiero** que el API exponga su documentación bajo OpenAPI, **para** que el equipo de frontend conozca los contratos sin consultar el código. |
| **Acceptance Criteria** | **Escenario 1:** Documentación disponible<br>**Given** el API está en ejecución<br>**When** se solicita el recurso de documentación<br>**Then** la respuesta retorna la especificación OpenAPI con todos los endpoints publicados.<br><br>**Escenario 2:** Contrato de un endpoint<br>**Given** la especificación publicada<br>**When** se consulta un endpoint específico<br>**Then** se describen sus parámetros, su cuerpo de petición, sus códigos de respuesta y sus esquemas. |

| Story ID | TS02 |
| :---- | :---- |
| **Title** | Autenticación y autorización del API |
| **User** | Developer |
| **Priority** | Medium |
| **Epic** | EP09 |
| **Description** | **Como** Developer, **quiero** proteger los endpoints mediante token, **para** impedir el acceso no autorizado a los recursos. |
| **Acceptance Criteria** | **Escenario 1:** Petición autenticada<br>**Given** una petición con un token válido en la cabecera de autorización<br>**When** se invoca un endpoint protegido<br>**Then** la respuesta retorna el código 200 con el recurso solicitado.<br><br>**Escenario 2:** Petición sin token<br>**Given** una petición sin cabecera de autorización<br>**When** se invoca un endpoint protegido<br>**Then** la respuesta retorna el código 401.<br><br>**Escenario 3:** Rol sin privilegios<br>**Given** una petición con token de rol colaborador<br>**When** se invoca un endpoint restringido a Recursos Humanos<br>**Then** la respuesta retorna el código 403. |

| Story ID | TS03 |
| :---- | :---- |
| **Title** | Respuesta de error estandarizada |
| **User** | Developer |
| **Priority** | Medium |
| **Epic** | EP09 |
| **Description** | **Como** Developer, **quiero** que todos los errores del API tengan la misma estructura, **para** manejarlos de forma uniforme desde el frontend. |
| **Acceptance Criteria** | **Escenario 1:** Error de validación<br>**Given** una petición con datos que no cumplen las reglas de validación<br>**When** el API la procesa<br>**Then** la respuesta retorna el código 400 con un cuerpo que incluye marca de tiempo, código, mensaje y la lista de campos con error.<br><br>**Escenario 2:** Recurso inexistente<br>**Given** una petición sobre un identificador no registrado<br>**When** el API la procesa<br>**Then** la respuesta retorna el código 404 con la misma estructura de error. |

| Story ID | TS04 |
| :---- | :---- |
| **Title** | Paginación, filtrado y ordenamiento |
| **User** | Developer |
| **Priority** | Medium |
| **Epic** | EP09 |
| **Description** | **Como** Developer, **quiero** que los endpoints de listado admitan paginación, filtros y ordenamiento, **para** evitar respuestas de gran volumen y sostener el rendimiento. |
| **Acceptance Criteria** | **Escenario 1:** Paginación<br>**Given** una petición de listado con parámetros de página y tamaño<br>**When** el API la procesa<br>**Then** la respuesta retorna el subconjunto solicitado junto con el total de elementos y de páginas.<br><br>**Escenario 2:** Parámetro inválido<br>**Given** una petición con un tamaño de página negativo<br>**When** el API la valida<br>**Then** la respuesta retorna el código 400.<br><br>**Escenario 3:** Ordenamiento<br>**Given** una petición que indica un campo de ordenamiento y su dirección<br>**When** el API la procesa<br>**Then** los elementos se retornan en el orden solicitado. |

| Story ID | TS05 |
| :---- | :---- |
| **Title** | Internacionalización de los mensajes del API |
| **User** | Developer |
| **Priority** | Medium |
| **Epic** | EP09 |
| **Description** | **Como** Developer, **quiero** que los mensajes del API respeten el idioma solicitado, **para** que la interfaz los presente en el idioma del usuario. |
| **Acceptance Criteria** | **Escenario 1:** Idioma inglés<br>**Given** una petición con la cabecera de idioma en en_US<br>**When** el API retorna un mensaje de error<br>**Then** el mensaje se entrega en inglés.<br><br>**Escenario 2:** Idioma español<br>**Given** una petición con la cabecera de idioma en es_419<br>**When** el API retorna un mensaje de error<br>**Then** el mensaje se entrega en español.<br><br>**Escenario 3:** Idioma no soportado<br>**Given** una petición con un idioma no contemplado<br>**When** el API retorna un mensaje<br>**Then** se entrega en el idioma por defecto del sistema. |

| Story ID | TS06 |
| :---- | :---- |
| **Title** | Despliegue de los productos digitales |
| **User** | Developer |
| **Priority** | Medium |
| **Epic** | EP09 |
| **Description** | **Como** Developer, **quiero** desplegar el Landing Page, la Web Application y el API en un entorno accesible, **para** que la solución pueda evaluarse en operación. |
| **Acceptance Criteria** | **Escenario 1:** Landing Page accesible<br>**Given** el despliegue completado<br>**When** se accede a la dirección pública del sitio<br>**Then** el Landing Page se presenta correctamente.<br><br>**Escenario 2:** Comunicación entre la aplicación y el API<br>**Given** la Web Application desplegada<br>**When** ejecuta una petición al API<br>**Then** la respuesta se recibe sin errores de origen cruzado.<br><br>**Escenario 3:** Persistencia de datos<br>**Given** el API desplegado<br>**When** se registra información y se consulta posteriormente<br>**Then** los datos persisten entre reinicios del servicio. |

| Story ID | SP01 |
| :---- | :---- |
| **Title** | Investigar el formato de las marcaciones de los relojes de asistencia |
| **User** | Developer |
| **Priority** | High |
| **Epic** | EP03 |
| **Description** | **Como** Developer, **quiero** investigar en qué formato llegan las marcaciones de los relojes de asistencia más usados, **para** definir cómo el sistema las convierte en registros de asistencia. |
| **Acceptance Criteria** | **Escenario 1:** Formatos identificados<br>**Given** el equipo revisa la documentación de al menos dos marcas de relojes de asistencia<br>**When** se termina la investigación<br>**Then** queda documentado el formato de exportación de cada una<br>**And** se indica cuál se va a soportar primero.<br><br>**Escenario 2:** Prueba de lectura<br>**Given** se tiene un archivo de marcaciones de ejemplo<br>**When** se ejecuta un prototipo de lectura<br>**Then** el prototipo obtiene el colaborador, la fecha y la hora de cada marcación<br>**And** los resultados quedan registrados en el repositorio. |

| Story ID | SP02 |
| :---- | :---- |
| **Title** | Investigar el envío de mediciones desde dispositivos ambientales |
| **User** | Developer |
| **Priority** | Low |
| **Epic** | EP07 |
| **Description** | **Como** Developer, **quiero** investigar cómo los dispositivos de medición ambiental envían sus datos al API, **para** elegir la forma de recibirlos antes de implementar los indicadores. |
| **Acceptance Criteria** | **Escenario 1:** Comparación de opciones<br>**Given** el equipo evalua el envío por HTTP y por MQTT<br>**When** se termina la investigación<br>**Then** queda documentada una comparación de ambas opciones<br>**And** se indica cuál se va a usar y por qué.<br><br>**Escenario 2:** Prototipo de recepción<br>**Given** se tiene un dispositivo simulado que genera mediciones<br>**When** envía una medición al endpoint de prueba<br>**Then** el API la recibe y la almacena asociada a un espacio de trabajo. |

| Story ID | SP03 |
| :---- | :---- |
| **Title** | Evaluar el almacenamiento de documentos y boletas de pago |
| **User** | Developer |
| **Priority** | High |
| **Epic** | EP02 |
| **Description** | **Como** Developer, **quiero** evaluar dónde guardar los documentos del expediente y las boletas de pago, **para** asegurar que los archivos se almacenan de forma segura y sin afectar el rendimiento del API. |
| **Acceptance Criteria** | **Escenario 1:** Alternativas evaluadas<br>**Given** el equipo comparó el almacenamiento en base de datos, en el servidor y en un servicio en la nube<br>**When** se termina la investigación<br>**Then** queda documentada la alternativa elegida con sus ventajas y limitaciones.<br><br>**Escenario 2:** Prueba de carga y descarga<br>**Given** se tiene un prototipo con la alternativa elegida<br>**When** se sube y se descarga un archivo PDF<br>**Then** el archivo se recupera sin alteraciones<br>**And** solo un usuario autorizado puede descargarlo. |

| Story ID | SP04 |
| :---- | :---- |
| **Title** | Analizar las reglas de cálculo del saldo de vacaciones |
| **User** | Developer |
| **Priority** | Medium |
| **Epic** | EP05 |
| **Description** | **Como** Developer, **quiero** analizar las reglas legales para calcular las vacaciones en Perú, **para** implementar el cálculo del saldo sin errores. |
| **Acceptance Criteria** | **Escenario 1:** Reglas documentadas<br>**Given** el equipo revisó la normativa laboral peruana sobre vacaciones<br>**When** se termina el análisis<br>**Then** quedan documentadas las reglas de acumulación y descuento de días.<br><br>**Escenario 2:** Casos de prueba definidos<br>**Given** las reglas ya están documentadas<br>**When** se preparan los casos de prueba<br>**Then** existen al menos tres casos con su resultado esperado (ingreso reciente, año completo y vacaciones ya gozadas). |

| Story ID | SP05 |
| :---- | :---- |
| **Title** | Evaluar plataformas para el despliegue de los productos digitales |
| **User** | Developer |
| **Priority** | High |
| **Epic** | EP09 |
| **Description** | **Como** Developer, **quiero** evaluar plataformas gratuitas o de bajo costo para desplegar el Landing Page, la Web Application y el API, **para** elegir la opción que se ajuste al proyecto. |
| **Acceptance Criteria** | **Escenario 1:** Comparación de plataformas<br>**Given** el equipo revisó al menos tres plataformas de despliegue<br>**When** se termina la investigación<br>**Then** queda documentada una comparación de costo, límites y facilidad de uso<br>**And** se indica la plataforma elegida.<br><br>**Escenario 2:** Despliegue de prueba<br>**Given** se tiene una versión mínima del API<br>**When** se despliega en la plataforma elegida<br>**Then** el endpoint de prueba responde desde una URL pública. |

### 2.4.2. Impact Mapping

En esta sección se presenta el Impact Mapping de Flowboard, utilizado para relacionar los objetivos del producto con los actores, los impactos esperados y las funcionalidades o entregables que los hacen posibles. La Figura 29 resume esta trazabilidad.

[https://drive.google.com/file/d/1h08zEKklqnNqMzO0p9CkQ8eHK_XB_sHA/view?usp=sharing](https://drive.google.com/file/d/1h08zEKklqnNqMzO0p9CkQ8eHK_XB_sHA/view?usp=sharing)

**Figura 29:** *Impact Mapping de Flowboard*

![Impact Mapping de Flowboard](assets/Chapter-2/impactmapping.png)

*Nota.* Relación entre objetivos, actores, impactos y entregables del producto. Elaboración propia.

### 2.4.3. Product Backlog

La Figura 30 presenta el Product Backlog de Flowboard, donde se organizan y priorizan las User Stories y Technical Stories que guían el desarrollo de la solución.

En esta sección se presenta la lista priorizada de todo el trabajo necesario para construir la solución. Para ordenar los ítems tomamos en cuenta el valor que aportan al usuario y las dependencias entre ellos. Por ejemplo, primero van las historias relacionadas al registro de colaboradores y el orden de la organización, porque casi todos los demás procesos dependen de ellos, también consideramos a las historias relacionadas al landing page ya que nos permite hacer conocer a nuestro público los beneficios de nuestra solución. A cada user story le asignamos Story Points según la serie de Fibonacci para estimar su complejidad y así poder planificar los sprints. El backlog se gestiona en Trello y se irá actualizando durante el proyecto.

| # Orden | User Story Id | Título | Descripción | Story Points (1 / 2 / 3 / 5 / 8\) | Sprint |
| :---- | :---- | :---- | :---- | :---- | :----: |
| 1 | US52 | Sección principal con propuesta de valor | **Como** visitante, **quiero** entender en pocos segundos qué resuelve Flowboard, **para** decidir si me interesa seguir leyendo. | 2 | Sprint 1 |
| 2 | US54 | Presentación de funcionalidades | **Como** visitante, **quiero** conocer qué hace la plataforma, **para** evaluar si cubre lo que mi organización necesita. | 2 | Sprint 1 |
| 3 | US53 | Llamados a la acción por segmento | **Como** visitante, **quiero** acceder directamente a la vista que corresponde a mi perfil, **para** no perder tiempo navegando. | 3 | Sprint 1 |
| 4 | US57 | Navegación accesible del sitio | **Como** visitante que usa lector de pantalla o navega con teclado, **quiero** recorrer el sitio sin obstáculos, **para** acceder a la misma información que el resto. | 3 | Sprint 1 |
| 5 | US55 | Cambio de idioma del sitio | **Como** visitante, **quiero** leer el sitio en mi idioma, **para** comprender la propuesta sin barreras. | 3 | Sprint 1 |
| 6 | US56 | Acceso a términos y política de privacidad | **Como** visitante, **quiero** consultar los términos del servicio y la política de privacidad, **para** conocer cómo se tratarán los datos de mi organización. | 2 | Sprint 1 |
| 7 | SP05 | Evaluar plataformas para el despliegue de los productos digitales | **Como** Developer, **quiero** evaluar plataformas gratuitas o de bajo costo **para** desplegar el Landing Page, la Web Application y el API, para elegir la opción que se ajuste al proyecto | 1 | Sprint 1 |
| 8 | TS06 | Despliegue de los productos digitales | **Como** Developer, **quiero** desplegar el Landing Page, la Web Application y el API en un entorno accesible, **para** que la solución pueda evaluarse en operación. | 5 | Sprint 1 |
| 9 | SP03 | Evaluar el almacenamiento de documentos y boletas de pago | **Como** Developer, **quiero** evaluar dónde guardar los documentos del expediente y las boletas de pago, **para** asegurar que los archivos se almacenan de forma segura y sin afectar el rendimiento del API | 1 | Sprint 1 |
| 10 | US08 | Registro de un nuevo colaborador | **Como** personal de RRHH, **quiero** registrar el perfil completo de un colaborador, **para** iniciar su ciclo de vida en la organización. | 5 | Sprint 1 |
| 11 | US09 | Gestión del catálogo de áreas | **Como** personal de RRHH, **quiero** crear y actualizar las áreas de la organización, **para** reflejar su estructura sin depender de cambios en el sistema. | 3 | Sprint 1 |
| 12 | US10 | Asignación de área y posición | **Como** personal de RRHH, **quiero** asignar o actualizar el área y la posición de un colaborador, **para** reflejar sus responsabilidades dentro de la organización. | 3 | Sprint 1 |
| 13 | US11 | Asignación del jefe directo | **Como** personal de RRHH, **quiero** asignar un jefe directo a cada colaborador, **para** definir las líneas de reporte y habilitar el ruteo de aprobaciones. | 3 | Sprint 1 |
| 14 | US14 | Actualización de datos del colaborador | **Como** personal de RRHH, **quiero** actualizar la información personal y de contacto de un colaborador, **para** mantener el registro al día. | 3 | Sprint 1 |
| 15 | US20 | Búsqueda y filtrado de colaboradores | **Como** personal de RRHH, **quiero** buscar colaboradores por distintos criterios, **para** localizar perfiles con rapidez. | 3 | Sprint 1 |
| 16 | US12 | Consulta del organigrama general | **Como** usuario del sistema, **quiero** visualizar el organigrama completo de la organización, **para** entender su estructura jerárquica. | 5 | Sprint 1 |
| 17 | US13 | Consulta del organigrama por área | **Como** usuario del sistema, **quiero** visualizar el organigrama de un área específica, **para** entender cómo se organiza esa unidad. | 3 | Sprint 1 |
| 18 | US17 | Carga de documentos del expediente | **Como** personal de RRHH, **quiero** adjuntar documentos al expediente de un colaborador, **para** mantener su legajo digital completo. | 3 | Sprint 1 |
| 19 | US18 | Consulta del expediente documental | **Como** colaborador, **quiero** consultar y descargar los documentos de mi expediente, **para** disponer de mis contratos y constancias sin solicitarlos | 2 | Sprint 1 |
| 20 | US15 | Cese de un colaborador | **Como** personal de RRHH, **quiero** registrar el cese de un colaborador con su motivo, **para** que su estado refleje su situación real. | 3 | Sprint 1 |
| 21 | US16 | Reincorporación de un colaborador | **Como** personal de RRHH, **quiero** reincorporar a un colaborador cesado, **para** gestionar su retorno a la organización. | 2 | Sprint 1 |
| 22 | US19 | Consulta del perfil laboral propio | **Como** colaborador, **quiero** visualizar mi información personal, laboral y de jerarquía, **para** verificar que mis datos estén correctos. | 2 | Sprint 1 |
| 23 | SP01 | Investigar el formato de las marcaciones de los relojes de asistencia | **Como** Developer, **quiero** investigar en qué formato llegan las marcaciones de los relojes de asistencia más usados, **para** definir cómo el sistema las convierte en registros de asistencia | 1 | Sprint 1 |
| 24 | US21 | Procesamiento de marcaciones | **Como** personal de RRHH, **quiero** que el sistema convierta las marcaciones en registros de asistencia, **para** disponer de información interpretada sin cálculo manual. | 5 | Sprint 1 |
| 25 | US23 | Consulta de asistencia por colaborador | **Como** personal de RRHH, **quiero** consultar la asistencia de un colaborador en un rango de fechas, **para** revisar casos específicos. | 3 | Sprint 1 |
| 26 | US22 | Consulta del historial de asistencia propio | **Como** colaborador, **quiero** revisar mi historial de asistencia, **para** verificar mis marcaciones y detectar discrepancias | 2 | Sprint 1 |
| 27 | US24 | Reporte de asistencia por área | **Como** personal de RRHH, **quiero** consultar la asistencia agregada por área, **para** identificar dónde se concentran las tardanzas e inasistencias. | 3 | Sprint 1 |
| 28 | US25 | Reporte de horas trabajadas y sobretiempo | **Como** personal de RRHH, **quiero** consultar las horas trabajadas y el sobretiempo por colaborador y por área, **para** sustentar decisiones sobre carga de trabajo. | 5 | Sprint 1 |
| 29 | US26 | Catálogo de tipos de solicitud | **Como** personal de RRHH, **quiero** definir los tipos de solicitud y los campos que cada uno exige, **para** adaptar el sistema a los trámites de la organización. | 3 | Sprint 1 |
| 30 | US27 | Creación de una solicitud | **Como** colaborador, **quiero** enviar una solicitud seleccionando su tipo, **para** tramitar vacaciones, licencias o permisos sin recurrir a canales informales. | 5 | Sprint 1 |
| 31 | US29 | Ruteo de la solicitud al aprobador | **Como** personal de RRHH, **quiero** que cada solicitud se dirija automáticamente a quien corresponda, **para** que ninguna quede sin responsable asignado. | 3 | Sprint 1 |
| 32 | US32 | Bandeja de solicitudes por atender | **Como** encargado de aprobar determinadas solicitudes, **quiero** consultar las solicitudes que me corresponde resolver, **para** priorizar mi atención. | 3 | Sprint 1 |
| 33 | US33 | Aprobación de una solicitud | **Como** encargado de aprobar determinadas solicitudes, **quiero** aprobar una solicitud, **para** autorizar el trámite del colaborador. | 3 | Sprint 1 |
| 34 | US34 | Rechazo con motivo obligatorio | **Como** encargado de aprobar determinadas solicitudes, **quiero** rechazar una solicitud indicando el motivo, **para** que el colaborador entienda la decisión. | 2 | Sprint 1 |
| 35 | US30 | Seguimiento de solicitudes propias | **Como** colaborador, **quiero** consultar el estado de mis solicitudes, **para** saber en qué punto se encuentran sin preguntar a nadie. | 3 | Sprint 1 |
| 36 | SP04 | Analizar las reglas de cálculo del saldo de vacaciones | **Como** Developer, **quiero** analizar las reglas legales **para** calcular las vacaciones en Perú, para implementar el cálculo del saldo sin errores. | 1 | Sprint 1 |
| 37 | US41 | Cálculo del saldo de vacaciones | **Como** personal de RRHH, **quiero** mantener actualizado el saldo de vacaciones de cada colaborador, **para** eliminar el cálculo manual y las discrepancias. | 5 | Sprint 1 |
| 38 | US28 | Validación de saldo al solicitar vacaciones | **Como** personal de RRHH, **quiero** que las solicitudes que descuentan un saldo lo validen antes de registrarse, **para** impedir que se aprueben días que el colaborador no tiene. | 3 | Sprint 1 |
| 39 | US36 | Notificación de cambio de estado | **Como** colaborador, **quiero** recibir un aviso cuando cambia el estado de mi solicitud, **para** enterarme sin tener que revisar la plataforma. | 3 | Sprint 3 |
| 40 | US35 | Devolución a revisión | **Como** aprobador, **quiero** devolver una solicitud al colaborador pidiéndole información adicional, **para** poder resolverla con sustento suficiente. | 3 | Sprint 1 |
| 41 | US31 | Cancelación de una solicitud propia | **Como** colaborador, **quiero** cancelar una solicitud que aún no ha sido resuelta, **para** corregir un envío equivocado. | 2 | Sprint 1 |
| 42 | TS03 | Respuesta de error estandarizada | **Como** Developer, **quiero** que todos los errores del API tengan la misma estructura, **para** manejarlos de forma uniforme desde el frontend. | 2 | Sprint 1 |
| 43 | TS04 | Paginación, filtrado y ordenamiento | **Como** Developer, **quiero** que los endpoints de listado admitan paginación, filtros y ordenamiento, **para** evitar respuestas de gran volumen y sostener el rendimiento. | 3 | Sprint 2 |
| 44 | TS01 | Documentación del API con OpenAPI | **Como** Developer, **quiero** que el API exponga su documentación bajo OpenAPI, **para** que el equipo de frontend conozca los contratos sin consultar el código. | 3 | Sprint 1 |
| 45 | US01 | Generación automática de credenciales | **Como** personal de RRHH, **quiero** que el sistema genere las credenciales de acceso al registrar un colaborador, **para** que pueda ingresar sin un trámite adicional. | 3 | Sprint 2 |
| 46 | US02 | Inicio de sesión | **Como** usuario del sistema, **quiero** autenticarme con mis credenciales, **para** acceder a los módulos que corresponden a mi rol. | 3 | Sprint 2 |
| 47 | US03 | Cambio obligatorio de contraseña temporal | **Como** colaborador que ingresa por primera vez, **quiero** definir mi propia contraseña, **para** que nadie más conozca mi clave de acceso. | 3 | Sprint 2 |
| 48 | US05 | Asignación y cambio de rol | **Como** personal de RRHH, **quiero** modificar el rol de una cuenta, **para** otorgar o retirar privilegios administrativos. | 3 | Sprint 2 |
| 49 | US07 | Restricción de acceso por rol | **Como** organización sujeta a la Ley de Protección de Datos Personales, **queremos** que cada consulta se restrinja según el rol del solicitante, **para** impedir que un colaborador acceda a información de terceros. | 3 | Sprint 2 |
| 50 | TS02 | Autenticación y autorización del API | **Como** Developer, **quiero** proteger los endpoints mediante token, **para** impedir el acceso no autorizado a los recursos. | 5 | Sprint 2 |
| 51 | US04 | Cierre de sesión | **Como** usuario del sistema, **quiero** cerrar mi sesión, **para** evitar que otra persona acceda a mi información desde el mismo equipo. | 2 | Sprint 2 |
| 52 | US06 | Restablecimiento de contraseña | **Como** personal de RRHH, **quiero** restablecer la contraseña de un colaborador, **para** devolverle el acceso cuando la ha olvidado. | 2 | Sprint 2 |
| 53 | US37 | Catálogo de beneficios | **Como** personal de RRHH, **quiero** definir los tipos de beneficio que otorga la organización, **para** administrarlos de forma uniforme. | 3 | Sprint 1 |
| 54 | US38 | Asignación de beneficios | **Como** personal de RRHH, **quiero** asignar beneficios a un colaborador o a un área completa, **para** registrar a quién le corresponde cada incentivo. | 3 | Sprint 1 |
| 55 | US39 | Registro de entrega de beneficio | **Como** personal de RRHH, **quiero** registrar la entrega efectiva de un beneficio, **para** llevar control de lo que ya se otorgó. | 2 | Sprint 1 |
| 56 | US40 | Consulta de beneficios propios | **Como** colaborador, **quiero** ver en un solo lugar los beneficios que me corresponden, **para** saber a qué tengo derecho sin preguntar. | 3 | Sprint 1 |
| 57 | US42 | Ajuste manual del saldo de vacaciones | **Como** personal de RRHH, **quiero** ajustar el saldo de vacaciones de un colaborador registrando el motivo, **para** corregir casos que el cálculo automático no contempla | 3 | Sprint 1 |
| 58 | US43 | Carga de boletas de pago | **Como** personal de RRHH, **quiero** cargar las boletas de pago de un período, **para** ponerlas a disposición de los colaboradores. | 3 | Sprint 1 |
| 59 | US44 | Consulta de boletas propias | **Como** colaborador, **quiero** consultar y descargar mis boletas de pago filtrando por período, **para** disponer de mis comprobantes cuando los necesito. | 3 | Sprint 1 |
| 60 | US45 | Control del estado de pago | **Como** personal de RRHH, **quiero** registrar y actualizar el estado de pago de cada boleta, **para** saber qué depósitos siguen pendientes. | 3 | Sprint 1 |
| 61 | US46 | Reporte de pagos por área y período | **Como** personal de RRHH, **quiero** consultar el estado de los pagos filtrando por área y período, **para** identificar rápidamente los depósitos pendientes. | 3 | Sprint 1 |
| 62 | SP02 | Investigar el envío de mediciones desde dispositivos ambientales | **Como** Developer, **quiero** investigar cómo los dispositivos de medición ambiental envían sus datos al API, **para** elegir la forma de recibirlos antes de implementar los indicadores | 1 | Sprint 1 |
| 63 | US47 | Registro de espacios de trabajo | **Como** personal de RRHH, **quiero** registrar los espacios y oficinas de la organización, **para** asociar sus mediciones ambientales. | 2 | Sprint 1 |
| 64 | US48 | Registro y asociación de dispositivos ambientales | **Como** personal de RRHH, **quiero** registrar y asociar dispositivos de medición a un espacio de trabajo, **para** comenzar a capturar los datos ambientales de la oficina. | 3 | Sprint 1 |
| 65 | US49 | Definición de umbrales por métrica | **Como** personal de RRHH, **quiero** definir los rangos de cada métrica ambiental, **para** que el sistema clasifique las lecturas según criterios propios de la organización. | 3 | Sprint 1 |
| 66 | US50 | Consulta de indicadores ambientales | **Como** personal de RRHH, **quiero** consultar el estado ambiental de un espacio, **para** detectar condiciones que afecten a los colaboradores. | 5 | Sprint 1 |
| 67 | US51 | Histórico y tendencia por métrica | **Como** personal de RRHH, **quiero** revisar la evolución de una métrica ambiental en el tiempo, **para** distinguir un episodio puntual de un problema persistente. | 3 | Sprint 1 |
| 68 | TS05 | Internacionalización de los mensajes del API | **Como** Developer, **quiero** que los mensajes del API respeten el idioma solicitado, **para** que la interfaz los presente en el idioma del usuario. | 3 | Sprint 1 |

**Figura 30:** *Product Backlog de Flowboard*

![Product Backlog de Flowboard](assets/Chapter-2/trello-productbacklog.png)

*Nota.* User Stories priorizadas para el desarrollo de Flowboard. Elaboración propia.

Enlace: https://trello.com/b/KZiuVfYX/flowboard-product-backlog

## 2.5. Strategic-Level Domain-Driven Design

En esta sección se presenta la perspectiva estratégica del diseño de la solución. A partir del dominio explorado en el Big Picture Event Storming, se identifican los bounded contexts, se describen sus interacciones y se establecen los criterios para delimitar sus responsabilidades. Los resultados se documentan mediante el Candidate Context Discovery, los Domain Message Flows Modeling, los Bounded Context Canvases y el Context Mapping que se muestran en las Figuras 31 a 44.

### 2.5.1. EventStorming

El equipo utilizó EventStorming para explorar los eventos relevantes del dominio y transformarlos progresivamente en límites y relaciones entre contextos. La Figura 28 recoge el modelo general de partida; las Figuras 31 a 36 muestran los flujos de mensajes derivados y las Figuras 37 a 43 presentan los Bounded Context Canvases resultantes.

#### 2.5.1.1. Candidate Context Discovery

Aplicando la técnica de Candidate Context Discovery y analizando los puntos de inflexión y flujos del negocio en la plataforma de gestión de recursos humanos y clima laboral, se identificaron y delimitaron los siguientes siete Bounded Contexts:

| Bounded Context | Descripción | Eventos Clave |
| :---- | :---- | :---- |
| BC1. IAM (Identity and Access Management) | Subdominio genérico encargado de aislar la seguridad, el control de acceso basado en roles (Analista de RRHH y Colaborador) y la autenticación mediante tokens conforme a la normatividad vigente. | Usuario Registrado, Usuario Autenticado, Sesión Cerrada, Token Generado |
| BC2. Workspace | Subdominio principal que centraliza el ciclo de vida completo del colaborador, la estructura organizacional de áreas, posiciones y líneas de reporte jerárquico. | Colaborador Registrado, Posición Creada, Área Creada, Cese de Colaborador Registrado |
| BC3. Attendance | Subdominio de soporte dedicado a transformar las marcaciones crudas de entrada y salida en registros de asistencia interpretados (puntualidad, tardanzas, sobretiempo), sin realizar cálculos de nómina. | Marcación de Entrada Registrada, Marcación de Salida Registrada, Registro Diario de Asistencia Proceso |
| BC4. Request | Subdominio principal que administra el ciclo de vida de los trámites y peticiones parametrizadas (vacaciones, permisos, licencias) y su respectivo workflow de aprobación jerárquica. | Solicitud Creada, Solicitud Ruteada Automáticamente, Solicitud Aprobada, Solicitud Rechazada |
| BC5. Benefits | Subdominio de soporte que administra los incentivos y controla de forma automatizada la acumulación y el saldo de días de descanso vacacional por colaborador. | Tipo de Beneficio Creado, Beneficio Asignado, Saldo de Vacaciones Verificado, Saldo Actualizado |
| BC6. Payroll | Subdominio de soporte que opera como repositorio centralizado para almacenar y consultar las boletas de pago cargadas desde sistemas externos, supervisando el estado de los depósitos. | Boleta de Pago Cargada, Estado de Pago Actualizado, Boleta Descargada |
| BC7. Wellbeing | Subdominio de soporte enfocado en registrar condiciones ambientales físicas de los espacios corporativos (temperatura, iluminación, aire) para traducirlas en indicadores de salud ocupacional. | Espacio Físico Registrado, Lectura Ambiental Capturada, Alerta Ambiental Emitida |

#### 2.5.1.2. Domain Message Flows Modeling

Las Figuras 31 a 36 presentan los Domain Message Flows Modeling de los bounded contexts identificados y muestran la secuencia de mensajes y responsabilidades de sus procesos principales.

El modelado de flujos de mensajes (Domain Message Flow Modeling) describe cómo interactúan los contextos acotados mediante el intercambio síncrono y asíncrono de comandos, consultas y eventos de dominio para mantener la consistencia operativa sin acoplamientos rígidos.

**Escenario 01: Creación de Colaborador y Generación de Credenciales**

Como flujo de incorporación de personal, este escenario gobierna el alta inicial del colaborador dentro del contexto **Workspace**, disparando de forma automatizada las solicitudes de integración hacia el contexto **IAM** para provisionar las credenciales de acceso institucional y asegurar la trazabilidad del alta operativa.

**Figura 31:** *Domain Message Flow Modeling: creación de colaborador y credenciales*

![Domain Message Flow Modeling: creación de colaborador y credenciales](assets/Chapter-2/creacion-generacion-credenciales.png)

*Nota.* Flujo de mensajes entre Workspace e IAM durante el alta de un colaborador. Elaboración propia.

**Escenario 02: Solicitud y Aprobación de Vacaciones**

Como proceso central de gestión de trámites, este escenario rige la creación de peticiones por parte del colaborador, coordinando validaciones síncronas de saldo con el contexto **Benefits** y consultando las líneas de reporte jerárquico en el contexto **Workspace** para asegurar el ruteo de aprobación correcto y el contexto **Request**.

**Figura 32:** *Domain Message Flow Modeling: solicitud y aprobación de vacaciones*

![Domain Message Flow Modeling: solicitud y aprobación de vacaciones](assets/Chapter-2/solicitud-aprobacion-vacaciones.png)

*Nota.* Coordinación entre Request, Benefits y Workspace para resolver una solicitud. Elaboración propia.

**Escenario 03: Registro y Procesamiento de Asistencia**

Como núcleo de soporte operativo de control de tiempo, este escenario gestiona la recepción de marcaciones crudas para transformarlas mediante reglas de negocio del contexto **Attendance** en registros diarios limpios, tardanzas calculadas y sobretiempos validados.

**Figura 33:** *Domain Message Flow Modeling: registro y procesamiento de asistencia*

![Domain Message Flow Modeling: registro y procesamiento de asistencia](assets/Chapter-2/registro-procesamiento-asistencia.png)

*Nota.* Transformación de marcaciones en registros diarios de asistencia. Elaboración propia.

**Escenario 04: Carga y Consulta de Boletas de Pago**

Como mecanismo de repositorio seguro, este escenario coordina la centralización de comprobantes de haberes subidos por el analista dentro del contexto **Payroll**, garantizando que cada colaborador consulte de forma exclusiva y protegida sus propias boletas de pago.

**Figura 34:** *Domain Message Flow Modeling: carga y consulta de boletas*

![Domain Message Flow Modeling: carga y consulta de boletas](assets/Chapter-2/carga-consultas-pago.png)

*Nota.* Flujo de almacenamiento y consulta protegida de boletas de pago. Elaboración propia.

**Escenario 05: Monitoreo de Salud Ocupacional y Ambiental**

Como proceso preventivo de soporte, este escenario abarca la captura continua de variables físicas e higiénicas desde sensores IoT hacia el contexto **Wellbeing**, clasificando los indicadores ambientales y emitiendo alertas automatizadas ante desvíos críticos.

**Figura 35:** *Domain Message Flow Modeling: monitoreo ambiental*

![Domain Message Flow Modeling: monitoreo ambiental](assets/Chapter-2/monitoreo-salud.png)

*Nota.* Captura de variables ambientales y emisión de alertas del contexto Wellbeing. Elaboración propia.

**Escenario 06: Cese de Colaborador e Inhabilitación de Acceso**

Como protocolo de seguridad ante la salida de un empleado, este escenario coordina el registro de la baja laboral en el contexto **Workspace** para emitir un evento de dominio asíncrono que ordena al contexto **IAM** revocar e inhabilitar de manera inmediata los accesos a la plataforma.

**Figura 36:** *Domain Message Flow Modeling: cese e inhabilitación de acceso*

![Domain Message Flow Modeling: cese e inhabilitación de acceso](assets/Chapter-2/cese-colaborador-inhabilitacion.png)

*Nota.* Evento de cese y revocación de acceso entre Workspace e IAM. Elaboración propia.

#### 2.5.1.3. Bounded Context Canvases

Las Figuras 37 a 43 presentan los Bounded Context Canvases, utilizados para resumir el propósito, las responsabilidades, las entradas y las salidas de cada bounded context.

En esta sección, el equipo diseña y refina los candidate bounded contexts identificados previamente, estableciendo de forma rigurosa los criterios de diseño estratégicos y tácticos. Para ello, se seleccionaron los contextos acotados en orden de criticidad e importancia para el negocio de **Flowboard** (IAM, Workspace, Request, Benefits, Attendance, Payroll y Wellbeing), elaborando para cada uno de ellos su respectivo Bounded Context Canvas.

**Bounded Context Canvas: IAM**

Como subdominio de soporte genérico, este contexto administra de manera centralizada la seguridad de la plataforma, el control de acceso basado en roles institucionales (*Analista de RRHH* y *Colaborador*) y la autenticación basada en tokens, asegurando que las operaciones del sistema cumplan con los estándares de privacidad y cifrado.

**Figura 37:** *Bounded Context Canvas: IAM*

![Bounded Context Canvas: IAM](assets/Chapter-2/boundedcontext-iam.png)

*Nota.* Canvas estratégico del bounded context IAM. Elaboración propia.

**Bounded Context Canvas: Workspace**

Como núcleo principal (Core Domain) del ecosistema, este contexto gobierna el ciclo de vida completo del empleado dentro de la organización, administrando la estructura departamental de áreas, posiciones y las líneas de reporte jerárquico necesarias para la operatividad de la empresa.

**Figura 38:** *Bounded Context Canvas: Workspace*

![Bounded Context Canvas: Workspace](assets/Chapter-2/boundedcontext-workspace.png)

*Nota.* Canvas estratégico del bounded context Workspace. Elaboración propia.

**Bounded Context Canvas: Request**

Como núcleo operativo de trámites (*Core Domain*), este contexto administra de punta a punta las peticiones parametrizadas de los colaboradores (como vacaciones, permisos y licencias), automatizando el flujo de aprobación jerárquica y validando de forma coordinada las reglas del negocio.

**Figura 39:** *Bounded Context Canvas: Request*

![Bounded Context Canvas: Request](assets/Chapter-2/boundedcontext-request.png)

*Nota.* Canvas estratégico del bounded context Request. Elaboración propia.

**Bounded Context Canvas: Benefits**

Como subdominio de soporte especializado, este contexto controla de manera automatizada la acumulación, el uso y la actualización en tiempo real de los saldos de días de descanso vacacional e incentivos corporativos asignados a cada colaborador.

**Figura 40:** *Bounded Context Canvas: Benefits*

![Bounded Context Canvas: Benefits](assets/Chapter-2/boundedcontext-benefits.png)

*Nota.* Canvas estratégico del bounded context Benefits. Elaboración propia.

**Bounded Context Canvas: Attendance**

Como subdominio de soporte operativo, este contexto se encarga de recibir las marcaciones de entrada y salida del personal para procesarlas bajo reglas de negocio claras, transformándolas en registros de asistencia limpios, tardanzas identificadas y sobretiempos calculados.

**Figura 41:** *Bounded Context Canvas: Attendance*

![Bounded Context Canvas: Attendance](assets/Chapter-2/boundedcontext-attendance.png)

*Nota.* Canvas estratégico del bounded context Attendance. Elaboración propia.

**Bounded Context Canvas: Payroll**

Como repositorio seguro de soporte, este contexto actúa como un espacio centralizado para almacenar, indexar y consultar las boletas de pago cargadas desde sistemas externos, garantizando la confidencialidad y el acceso exclusivo del colaborador a sus comprobantes.

**Figura 42:** *Bounded Context Canvas: Payroll*

![Bounded Context Canvas: Payroll](assets/Chapter-2/boundedcontext-payroll.png)

*Nota.* Canvas estratégico del bounded context Payroll. Elaboración propia.

**Bounded Context Canvas: Wellbeing**

Como subdominio de soporte enfocado en el clima laboral físico, este contexto recopila métricas ambientales de las instalaciones de trabajo a través de dispositivos o sensores, clasificando los indicadores para emitir alertas tempranas de salud y seguridad ocupacional.

**Figura 43:** *Bounded Context Canvas: Wellbeing*

![Bounded Context Canvas: Wellbeing](assets/Chapter-2/boundedcontext-wellbeing.png)

*Nota.* Canvas estratégico del bounded context Wellbeing. Elaboración propia.

### 2.5.2. Context Mapping

En esta sección se define la relación estructural entre los bounded contexts identificados, considerando sus dependencias, responsabilidades y patrones de integración. La propuesta final se presenta en la Figura 44.

En esta sección se explica cómo definimos las relaciones entre los siete bounded contexts de Flowboard. Partimos de los candidate bounded contexts, los Domain Message Flows y los Bounded Context Canvases, y probamos varias alternativas con las preguntas que propone la técnica antes de quedarnos con el diseño final.

La primera pregunta fue qué pasaría si movemos el saldo de vacaciones de Benefits a Request, ya que casi siempre se consulta al registrar una solicitud. Lo descartamos, porque el saldo también cambia por la acumulación mensual y por los ajustes manuales de RRHH, que no tienen nada que ver con una solicitud. Si lo colocamos en Request, ese contexto terminaba haciendo dos trabajos distintos.

La segunda fue qué pasaría si partimos Workspace en dos contextos, uno para colaboradores y otro para áreas y puestos. También lo descartamos, porque reglas como "el puesto debe pertenecer al área asignada" o "la jerarquía no puede tener ciclos" necesitan las dos partes a la vez. Separarlas nos obligaba a consultar entre contextos en casi todas las operaciones.

La tercera fue qué pasaría si duplicamos datos del colaborador en Request para romper la dependencia con Workspace. La aceptamos en parte. Request consulta a Workspace solo al registrar la solicitud para saber quién es el jefe directo, y luego guarda al aprobador dentro de la propia solicitud (value object Approver). Así, si después cambia la jerarquía, la solicitud sigue asignada a quien correspondía en ese momento.

La cuarta fue qué pasaría si creamos un shared service de notificaciones, ya que IAM, Request y Wellbeing envían avisos. Decidimos no crear un bounded context para eso, porque las notificaciones no tienen reglas de negocio propias. Cada contexto usa un adaptador de infraestructura hacia Brevo o Firebase Cloud Messaging.

Finalmente, nos preguntamos qué pasaría si aislamos las capacidades core y movemos las demás a contextos aparte. Esa es justamente la división final: Workspace y Request quedan como Core Domain, IAM como subdominio genérico, y Attendance, Benefits, Payroll y Wellbeing como subdominios de soporte. También descartamos juntar IAM con Workspace, porque la Ley N.° 29733 obliga a controlar el acceso por rol de forma estricta, y eso justifica que la seguridad tenga su propio modelo.

Con esas decisiones, las relaciones del context map quedan así:

* Workspace → IAM: Workspace publica los eventos EmployeeRegistered, EmployeeTerminated y EmployeeReinstated, e IAM crea, deshabilita o rehabilita la cuenta.
* IAM → demás contexto: IAM expone la validación de tokens a todos por medio de su facade.
* Workspace → Request, Attendance y Benefits: Workspace es upstream porque les da los colaboradores activos, el puesto y el jefe directo. Request y Attendance usan un Anti-corruption Layer para traducir esos datos a su propio modelo.
* Request ↔ Benefits: Request consulta el saldo antes de registrar la solicitud y Benefits descuenta los días cuando la solicitud se aprueba, así que cualquier cambio en ese flujo se tiene que coordinar entre los dos.
* Workspace → Payroll: Payroll solo necesita la identidad del colaborador y la toma tal como la define Workspace.
* Workspace y Wellbeing: Wellbeing trabaja con oficinas y dispositivos, sin referencias a colaboradores.
* Shared Kernel: todos los contextos, menos Wellbeing, comparten los identificadores y value objects básicos.
* Sistemas externos: el sistema biométrico, el sistema de planilla, los sensores y la API de feriados entran con un ACL para que sus formatos no afecten el modelo.
* Brevo y Firebase Cloud Messaging: nos adaptamos a sus APIs tal como vienen. Firebase solo aplica a la solución móvil.

**Figura 44:** *Context Mapping de Flowboard*

![Context Mapping de Flowboard](assets/Chapter-2/contextmapping.png)

*Nota.* Relaciones, integraciones y límites entre los bounded contexts de Flowboard. Elaboración propia.
Enlace de la figura: https://drive.google.com/file/d/1ktD7dv_auK9fwaGuWSyiViH8veNReKWw/view?usp=sharing 

### 2.5.3. Software Architecture

En esta sección se presenta la arquitectura de software de Flowboard mediante el C4 Model. La propuesta incluye el nivel de contexto, el nivel de contenedores y el despliegue de los productos y servicios que conforman la solución. Las Figuras 45 a 47 resumen estas tres vistas arquitectónicas.

#### 2.5.3.1. Software Architecture Context Level Diagrams

El diagrama de contexto muestra a Flowboard como un solo sistema y su relación con los usuarios y los sistemas externos. Los usuarios son el colaborador y el personal de Recursos Humanos. Los sistemas externos son el sistema de asistencia biométrica, el sistema de planilla, los sensores ambientales, el servicio de correo Brevo y la API de feriados Nager.Date. Este nivel permite entender el alcance de la solución sin entrar en detalles técnicos. La relación se representa en la Figura 45.

**Figura 45:** *Diagrama de contexto de Flowboard*

![Diagrama de contexto de Flowboard](assets/Chapter-2/context-diagram.png)

*Nota.* Actores, sistema principal y sistemas externos que interactúan con Flowboard. Elaboración propia.

Enlace de la figura: https://drive.google.com/file/d/1QT5xYU1oC38IbX-a20IhVlGOF0NnrZki/view?usp=sharing

#### 2.5.3.2. Software Architecture Container Level Diagrams

El diagrama de contenedores muestra las partes que conforman Flowboard y las tecnologías con las que se construye cada una. La solución está formada por el Landing Page, la aplicación nativa en Kotlin y la aplicación multiplataforma en Flutter, cada una con su base de datos local, el RESTful API desarrollado en Spring Boot y la base de datos MySQL. En el diagrama también se ve cómo se comunican los contenedores entre sí y con los sistemas externos, como se observa en la Figura 46.

**Figura 46:** *Diagrama de contenedores de Flowboard*

![Diagrama de contenedores de Flowboard](assets/Chapter-2/container-level-diagrams.png)

*Nota.* Contenedores de software, tecnologías utilizadas y relaciones de comunicación de Flowboard. Elaboración propia.

Enlace de la figura: https://drive.google.com/file/d/1pGQclKd26a_jyMMc7pBYe4HJlgBSRqWp/view?usp=sharing

#### 2.5.3.3. Software Architecture Deployment Diagrams

En esta sección se presenta el Deployment Diagram para Flowboard. A diferencia del diagrama de contenedores, que muestra de qué partes está formada la solución, este muestra en qué infraestructura se ejecuta cada una de ellas en el ambiente de producción y por qué protocolo se comunican. El diagrama se elaboró con Structurizr DSL a partir del diagrama de contenedores.
El diagrama tiene cinco nodos. El primero es el dispositivo Android del colaborador o del personal de Recursos Humanos, en cuyo sistema operativo se instalan la aplicación nativa en Kotlin y la aplicación multiplataforma en Flutter, cada una con su base de datos embebida, Room en la nativa y Drift en la de Flutter, que guardan la sesión y los últimos datos sincronizados. El segundo es Firebase App Distribution, desde donde se entregan e instalan los APK de prueba de ambas aplicaciones. El tercero es GitHub Pages, donde se publica el Landing Page que dirige al usuario a la descarga de la aplicación. El cuarto es Render, donde el RESTful API se despliega como Web Service dentro de un contenedor Docker con el jar de Spring Boot. El quinto es Aiven, que aloja la instancia gestionada de MySQL. La infraestructura resultante se muestra en la Figura 47.

**Figura 47:** *Deployment Diagram de Flowboard*

![Deployment Diagram de Flowboard](assets/Chapter-2/deploymentdiagram.png)

*Nota.* Infraestructura de producción, componentes desplegados y protocolos de comunicación de Flowboard. Elaboración propia.

Enlace de la figura: https://drive.google.com/file/d/15bMEiFodiW55TJcYOEIEAN_k1F9tzFDc/view?usp=sharing

## 2.6. Tactical-Level Domain-Driven Design

### 2.6.1. Bounded Context: IAM

Contexto genérico que administra la identidad, las credenciales y el control de acceso por rol. Da soporte a la restricción legal declarada en el Capítulo I, según la cual cada colaborador visualiza únicamente su propia información.

#### 2.6.1.1. Domain Layer

En esta capa se define el núcleo del dominio de autenticación y seguridad, estableciendo las reglas de negocio, agregados, comandos, consultas y contratos de persistencia.

Sub-capa Model \- Aggregates, Entities, Value Objects y Enumerations :

| Tipo | Nombre | Descripción yresponsabilidad | Miembros principales | Relación con otroselementos |
| :---- | :---- | :---- | :---- | :---- |
| AggregateRoot | UserAccount | Cuenta de acceso de una persona a la plataforma.Encapsula las credenciales,el rol y el estado, y custodia las invariantes de seguridad del contexto. | Atributos: id, employeeId, credentials, role, status, mustChangePassword, lastSignInAt. Métodos: changePassword(), resetPassword(), changeRole(), disable(), enable(), registerSignIn(), canSignIn(), isHrStaff(). | Compuesto por Credentials . Referencia Role y AccountStatus .Referencia EmployeeId del Shared Kernel. Publica loseventos del contexto. |
| Entity | Role | Rol institucional asignadoa la cuenta. Se modelacomo entidad porque sepersiste en catálogo ypuede ampliarse sinrecompilar. | Atributos: id, name : RoleType. Métodos: getStringName(), getDefaultRole(). Regla: el aprobador no es un rol, se deriva detener subordinados en Workspace | Referenciado por UserAccount . Tipado por RoleType. |
| Value Object | Credentials | Par de nombre de usuarioy hash de contraseña. Suinmutabilidad obliga areemplazar el objetocompleto en cada cambiode clave. | Atributos: username , passwordHash . Método: withPasswordHash() | Componente de UserAccount |
| Value Object | Username | Nombre de usuario con elque se inicia sesión. | Atributo: value . Invariantes: no vacío, entre 3 y 120 caracteres, enminúsculas, correo corporativo o número de documento cuando nohay correo | Componente de Credentials |
| Value Object | PasswordHash | Hash de la contraseña.Nunca conserva la clave enclaro. | Atributo: value . Invariantes: formato BCrypt de 60 caracteres conprefijo $2a$, $2b$ o $2y$ | Componente de Credentials . Producidopor HashingService |
| Value Object | PlainPassword | Contraseña en claro, devida transitoria y nuncapersistida. Concentra lapolítica de complejidad. | Atributo: value . Método: unmetRequirements() . Invariantes:mínimo 8 caracteres, con mayúscula, minúscula, dígito y símbolo | Transformado en PasswordHash medianteBCrypt |
| Enumeration | RoleType | Perfiles autorizados: HR_STAFF y EMPLOYEE | Valores enumerados | Tipa a Role |
| Enumeration | AccountStatus | Estado de la cuenta: ACTIVE y DISABLED. | Valores enumerados | Propiedad de UserAccount |

Sub-capa Model — Commands, Queries y Events

| Tipo | Nombre | Descripción yresponsabilidad | Miembros principales | Relación con otroselementos |
| :---- | :---- | :---- | :---- | :---- |
| Command | CreateUserAccountCommand | Da de alta una cuenta con contraseña temporal para un colaborador recién registrado. | employeeId, username , roleName | Emitido por EmployeeRegisteredEventHandler |
| Command | SignInCommand | Encapsula las credenciales presentadas para autenticar. | username , password | Procesado por UserAccountCommandServiceImpl |
| Command | SignOutCommand | Cierra la sesión activa y revoca el token vigente. | userAccountId , token | Procesado por UserAccountCommandServiceImpl |
| Command | ChangePasswordCommand | Cambia la contraseña, incluido el cambio obligatorio del primer ingreso. | userAccountId , currentPassword, newPassword | Procesado por UserAccountCommandServiceImpl |
| Command | ResetPasswordCommand | Restablece la contraseña con una nueva clave temporal, a solicitud del rol HR_STAFF. | userAccountId | Rechazado si la cuenta está deshabilitada. |
| Command | ChangeRoleCommand | Cambia el rol de una cuenta. | userAccountId , roleName | Rechazado si deja a la organización cincuentas HR_STAFF activas |
| Command | DisableUserAccountCommand | Deshabilita la cuenta de uncolaborador cesado. | employeeId , reason | Emitido por EmployeeTerminatedEventHandler |
| Query | GetUserAccountByIdQuery | Recupera una cuenta por su identificador. | userAccountId | Procesada por UserAccountQueryServiceImpl |
| Query | GetUserAccountByUsernameQuery | Verifica la existencia de una cuenta con su nombre de usuario. | username | Usada en la autenticación y para impedir duplicados. |
| Query | GetUserAccountByEmployeeIdQuery | Recupera la cuenta asociada a un colaborador. | employeeId | Usada por los event handlers del contexto |
| DomainEvent | UserAccountCreated | Notifica el alta de una cuenta con su contraseña temporal. | userAccountId , employeeId , username , occurredOn | Consumido por el servicio de notificaciones para entregar la credencial inicial. |
| DomainEvent | UserSignedIn | Notifica un inicio de sesión exitoso. | userAccountId , occurredOn | Registro de auditoría de accesos |
| DomainEvent | UserAccountDisabled | Notifica la inhabilitación de una cuenta | userAccountId , reason, occurredOn | Consumido por el registro de auditoría |

Sub-capa Services y Repositories

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| Interface | UserAccountCommandService | Contrato de las operaciones de escritura sobre cuentas. | handle() sobrecargado para los siete comandos del contexto | Implementado en Application. |
| Interface | UserAccountQueryService | Contrato de las operaciones de lectura sobre cuentas. | handle() sobrecargado para las tres queries del contexto | Implementado en Application. |
| Interface | UserAccountRepository | Contrato de persistencia del agregado UserAccount | handle() sobrecargado para las tres queries del contexto | Implementado en Infrastructure |
| Interface | RoleRepository | Contrato de persistencia del catálogo de roles. | handle() sobrecargado para las tres queries del contexto | Implementado en Infrastructure |

#### 2.6.1.2. Interface Layer

Esta capa gestiona la interacción con los clientes externos (frontend o clientes REST), exponiendo recursos HTTP, transformadores de datos y controladores de entrada.

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| Resource | SignInResource, ChangePasswordResource,ResetPasswordResource, ChangeRoleResource | Estructuras de entrada de las peticiones HTTP del contexto. | Campos correspondientes a cada comando | Recibidos por los controladores. |
| Resource | AuthenticatedUserResource | Respuesta de una autenticación exitosa.Expone el token y los datos mínimos del perfil, incluido mustChangePassword para que la aplicación redirige al cambio obligatorio. | id , username , role , mustChangePassword , token | Producido por su assembler |
| Resource | UserAccountResource | Representación de una desacoplada del agregado. Nunca Expone el hash de contraseña. | id , username , role , status , employeeId , lastSignInAt | Producido por su assembler. |
| Assembler | SignInCommandFromResourceAssembler,AuthenticatedUserResourceFromEntityAssembler,UserAccountResourceFromEntityAssembler | Transforman entre recursos REST y objetos de dominio. | toCommandFromResource() , toResourceFromEntity() | Usados por los controladores |
| Controller | AuthenticationController | Endpoints de acceso y seguridad. | POST/api/v1/authentication/sign-in , POST/api/v1/authentication/sign-out , POST/api/v1/authentication/change-password | Invoca UserAccountCommandService |
| Controller | UserAccountsController | Endpoints de administración y consulta de cuentas. | GET /api/v1/user-accounts/{id} , GET/api/v1/user-accounts , POST/api/v1/user-accounts/{id}/reset-password, PATCH /api/v1/user-accounts/{id}/role | Restringido al rol HR STAFF,salvo la consulta de la propia cuenta. |
| Facade | IamContextFacade | Fachada que expone a los demás contextos las capacidades de identidad sin revelar el modelo interno. | createUserAccount(employeeId,username, roleName) : Long , disableUserAccount(employeeId): void , fetchRoleByUserAccountId(id) :String , isTokenValid(token) :boolean | Consumido por Workspace,Request, Payroll y los demás contextos |

#### 2.6.1.3. Application Layer

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| CommandHandler | UserAccountCommandServiceImpl | Implementa el alta, laautenticación, el cierre de sesión, elcambio y el restablecimiento decontraseña, el cambio de rol y lainhabilitación. Genera lacontraseña temporal, verifica lacomplejidad mediante PlainPassword y hace cumplir lainvariante de la última cuentaHR_STAFF activa. | Depende de UserAccountRepository , RoleRepository , HashingService , TokenService | Implementa UserAccountCommandService . |
| QueryHandler | UserAccountQueryServiceImpl | Implementa la recuperación decuentas según los criterios de lasqueries del dominio. | Depende de UserAccountRepository | Implementa UserAccountQueryService . |
| EventHandler | EmployeeRegisteredEventHandler | Reacciona al alta de uncolaborador en Workspacecreando su cuenta con contraseñatemporal. Materializa el Escenario01 del Domain Message Flow. | on(event : EmployeeRegistered): void | Emite CreateUserAccountCommand |
| EventHandler | EmployeeTerminatedEventHandler | Reacciona al cese en Workspacedeshabilitando de inmediato lacuenta. Materializa el Escenario 06y la regla de negocio del canvas. | on(event : EmployeeTerminated): void | Emite DisableUserAccountCommand |
| EventHandler | EmployeeReinstatedEventHandler | Reacciona a la reincorporación deun colaborador rehabilitando sucuenta con una nueva contraseñatemporal. | on(event : EmployeeReinstated): void | Emite ResetPasswordCommand yhabilita la cuenta |
| Interface | HashingService | Contrato para el cifrado y laverificación de contraseñas. | encode(password :PlainPassword) : PasswordHash , matches(raw, hash) : boolean | Implementado en Infrastructure |
| Interface | TokenService | Contrato para la emisión,validación y revocación de tokensde sesión. | generateToken() , getUserAccountIdFromToken() , validateToken() , revokeToken() | Implementado en Infrastructure |

#### 2.6.1.4. Infrastructure Layer

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| RepositoryImpl | JpaUserAccountRepository | Implementación de UserAccountRepository con Spring DataJPA sobre la tabla user_accounts | Extiende JpaRepository<UserAccount,Long> y la interfaz del dominio | Persistencia del agregado |
| RepositoryImpl | JpaRoleRepository, JpaRevokedTokenRepository | Persistencia del catálogo roles y de lalista de revocación revoked_tokens | Métodos derivados de Spring DataJPA | Sostienen el cierre de sesión efectivo. |
| ServiceImpl | BCryptHashingService | Implementación de HashingService sobre BCrypt de Spring Security. Garantizael formato que exige el Value Object PasswordHash | encode() , matches() | Inyectado en el commandservice |
| ServiceImpl | JwtTokenService | Implementación de TokenService sobreJSON Web Tokens, con revocaciónpersistida | generateToken() , validateToken() , revokeToken() | Consulta JpaRevokedTokenRepository |
| Filter | BearerAuthorizationRequestFilter | Intercepta cada petición, extrae el tokendel encabezado Authorization yestablece el contexto de seguridad.Sostiene el control de acceso por rol queexige la Ley N.° 29733 | doFilterInternal() | Usa TokenService |
| Adapter(móvil) | BiometricAuthenticator | Accede al sensor biométrico deldispositivo para verificar la identidad deforma local. Componente de aprendizaje autónomo del proyecto. En Kotlin se implementa sobre androidx.biometric.BiometricPrompt ;en Flutter, sobre el paquete local_auth .La plantilla biométrica nunca sale de hardware seguro del dispositivo ni se transmite al API, por lo que no aparece enel modelo de dominio del servidor | isBiometricAvailable() , authenticate(reason) , authenticateForSensitiveData() | Invocado por UnlockSessionUseCase yantes de mostrar boletas en Payroll |
| Adapter(móvil) | SecureTokenStorage | Resguarda cifrado el token de sesión en eldispositivo. En Kotlin con EncryptedSharedPreferences sobreAndroid Keystore; en Flutter con flutter_secure_storage . Cumple loscontroles MASVS-STORAGE-1 y MASVS-STORAGE-2 de OWASP | saveToken() , readToken() , clearToken() | Desbloqueado por BiometricAuthenticator |
| DataSource(móvil) | AuthRemoteDataSource | Cliente HTTP de los endpoints de autenticación. Retrofit en Kotlin, Dio enFlutter | signIn() , signOut() , changePassword() | Consumido por SignInUseCase |
| DAO(móvil) | SessionDao | Acceso a la tabla local session , que conserva los datos mínimos del perfil para abrir la aplicación sin conectividad. No Almacena el token ni el hash de contraseña. | upsertSession() , getActiveSession() , clearSession() | Room en Kotlin, Drift en Flutter |
| Use Case(móvil) | SignInUseCase,UnlockSessionUseCase | Coordinan el ingreso con credenciales y el desbloqueo biométrico sin reingresar la contraseña | invoke() | Consumidos por LoginViewModel |
| View Model(móvil) | LoginViewModel | Gestiona el estado del acceso y decide entre credenciales y biometría según la disponibilidad del sensor y la existencia de un token resguardado. Redirige al cambio obligatorio cuando mustChangePassword está activo | onSignInClicked() , onBiometricUnlockRequested() | Observado por LoginScreen |

#### 2.6.1.5. Bounded Context Software Architecture Component Level Diagrams

La Figura 48 presenta el Component Diagram del bounded context IAM y muestra la colaboración entre sus componentes principales.

En esta sección se presenta el Component Diagram del bounded context IAM, mostrando cómo sus componentes se distribuyen entre la aplicación móvil y el API Backend de Flowboard.

**Figura 48:** *Component Diagram del bounded context IAM*

![Component Diagram del bounded context IAM](assets/Chapter-2/context-diagram.png)

*Nota.* Componentes de la aplicación y del API que implementan IAM. Elaboración propia.
Enlace de la figura: https://drive.google.com/file/d/1gcdgO-cC5cpBQgW-5ptXY4vbpGzktU2E/view?usp=sharing

En la Mobile App, el flujo de autenticación comienza en **Login UI**, cuya lógica de presentación es gestionada por **LoginViewModel**. Este delega las operaciones de inicio de sesión y desbloqueo en SignInUseCase / UnlockSessionUseCase, que coordina el acceso remoto mediante AuthRemoteDataSource, el almacenamiento seguro del token mediante **SecureTokenStorage** y la autenticación local mediante **BiometricAuthenticator**.

Para soportar el funcionamiento con conectividad limitada, **SessionDao** administra la información local necesaria para recuperar la sesión y acceder a información previamente sincronizada.

En el API Backend, **AuthenticationController** y **UserAccountsController** reciben las solicitudes provenientes de la aplicación y delegan las operaciones correspondientes a **UserAccountCommandServiceImpl** y **UserAccountQueryServiceImpl**. Las operaciones de autenticación utilizan **BCryptHashingService** para verificar credenciales y **JwtTokenService** para generar y validar tokens.

El acceso a la persistencia se realiza mediante los repositorios JPA del contexto IAM, mientras que **BearerAuthorizationRequestFilter** intercepta las solicitudes protegidas para validar el token recibido. Finalmente, **IamContextFacade** funciona como punto de integración controlado para que otros bounded contexts puedan consultar capacidades de identidad sin depender directamente del modelo interno de IAM.

#### 2.6.1.6. Bounded Context Software Architecture Code Level Diagrams

La Figura 49 presenta el Code Diagram del bounded context IAM y detalla sus clases, interfaces y relaciones de implementación.

##### 2.6.1.6.1. Bounded Context Domain Layer Class Diagrams

En esta sección se presenta el diagrama de clases UML correspondiente al Domain Layer de IAM.

**Figura 49:** *Domain Layer Class Diagram del bounded context IAM*

![Domain Layer Class Diagram del bounded context IAM](assets/Chapter-2/domainlayerdiagram-iam.png)

*Nota.* Agregados, entidades y objetos de valor del dominio IAM. Elaboración propia.
Enlace de la figura: https://drive.google.com/file/d/1J62k1rAa5mILgF6E-m6QOc13bLvpoAYJ/view?usp=sharing

**UserAccount** constituye el Aggregate Root del contexto y concentra el estado y comportamiento de una cuenta de acceso. Mantiene la referencia al colaborador mediante **EmployeeId**, sus **Credentials**, el Role, el **AccountStatus** y las propiedades necesarias para controlar el acceso y cambio de contraseña.

Las credenciales se encapsulan mediante el Value Object **Credentials**, compuesto por **Username** y **PasswordHash**. **PlainPassword** representa temporalmente una contraseña antes de ser procesada mediante BCrypt y contiene las reglas de complejidad necesarias para aceptar una contraseña válida.

**Role** representa el rol institucional asociado a una cuenta y se restringe mediante **RoleType** a los valores **HR_STAFF** y **EMPLOYEE**. Por otro lado, **AccountStatus** permite distinguir entre cuentas **ACTIVE** y **DISABLED**.

El agregado también concentra reglas como la existencia de una única cuenta por colaborador, la imposibilidad de autenticación para cuentas deshabilitadas y la obligación de realizar un cambio de contraseña cuando la cuenta ha sido creada con credenciales temporales.

##### 2.6.1.6.2. Bounded Context Database Design Diagram

En esta sección se presenta el diagrama de base de datos para la persistencia correspondiente al bounded context IAM.

**Figura 50:** *Database Design Diagram del bounded context IAM*

![Database Design Diagram del bounded context IAM](assets/Chapter-2/domaindatabase-iam.png)

*Nota.* Tablas y relaciones de persistencia del bounded context IAM. Elaboración propia.
Enlace de la figura: https://drive.google.com/file/d/1Pa3Ak4XGjTBNyrgEEYFkQsJQbhgfV5oD/view?usp=sharing

La tabla principal es **user_accounts**, donde se almacena la información persistente del Aggregate Root **UserAccount**, incluyendo el identificador del colaborador, nombre de usuario, hash de contraseña, rol, estado de la cuenta y datos relacionados con el último acceso.

La tabla **roles** contiene los roles disponibles dentro de IAM y mantiene una relación de uno a muchos con **user_accounts**. La tabla **revoked_tokens**, por su parte, registra los tokens JWT invalidados antes de su expiración, permitiendo que el backend rechace sesiones que hayan sido cerradas o revocadas.

El campo **employee_id** funciona como una **referencia lógica hacia el bounded context Workspace**, en lugar de una clave foránea directa entre las bases de datos de ambos contextos. De esta manera, IAM conserva su independencia y únicamente almacena el identificador necesario para relacionar una cuenta de acceso con su colaborador.

### 2.6.2. Bounded Context: Workspace

Contexto principal y upstream del ecosistema. Gobierna el ciclo de vida del colaborador, la estructura departamental de áreas y puestos, el historial de asignaciones laborales y las líneas de reporte jerárquico. Es el contexto que habilita el ruteo correcto de las aprobaciones, porque es donde se declara quién es el jefe directo de quién, y el que custodia el sueldo de referencia de cada puesto.

#### 2.6.2.1. Domain Layer

Sub-capa Model — Aggregates, Entities, Value Objects y Enumerations

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| AggregateRoot | Employee | Ficha única del colaborador.Consolida su informaciónpersonal, laboral, documental yjerárquica, y custodia lasinvariantes estructurales delcontexto. | Atributos: id, name, identityDocument, birthDate, contactInfo, address, contractType, employmentPeriod, status, termination, area, position, directManagerId, jobAssignmen ts, documents. Métodos: updatePersonalData(), assignJob() , assignDirectManager(), removeDirectManager(), terminate(), reinstate(), suspend(), attachDocument(), isActive(), hasDirectManager(). Invariantes: documento de identidad no repetible entre colaboradores activos, un colaborador no puede ser su propio jefe directo, la jerarquía no admite ciclos, un colaborador con subordinados no puede cesarse hasta reasignarlos, solo los cesados pueden reincorporarse, el puesto debe pertenecer al área asignada, y todo cambio de área o puesto cierra la asignación vigente y abre una nueva | Compuesto por JobAssignment y EmployeeDocument .Referencia Area , Position y EmployeeId del SharedKernel. El organigrama es unaconsulta construida sobre directManagerId , no unaentidad. |
| Entity | Area | Unidad organizativa que agrupacolaboradores bajo una mismafunción. | Atributos: id , name , description , active .Métodos: rename() , activate() , deactivate() . Reglas: nombre único, y un áreacon colaboradores activos no puede desactivarse | Referenciada por Employee , Position y JobAssignment |
| Entity | Position | Cargo que ocupa uncolaborador, con su sueldo dereferencia. | Atributos: id , title , area , referenceSalary :Money , active . Métodos: updateReferenceSalary() , belongsTo() , deactivate() | Referenciada por Employee .El sueldo mínimo por puestovive aquí, no en Payroll |
| Entity | JobAssignment | Registro histórico de cadaasignación de área y puesto deun colaborador, con su motivo ysu vigencia. | Atributos: id , area , position , changeType , startDate , endDate . Métodos: close() , isCurrent() | Entidad interna del agregado Employee . Tipada por AssignmentChangeType |
| Entity | EmployeeDocument | Documento del expediente delcolaborador. | Atributos: id , documentType , file :FileReference , uploadedAt . Reglas: solovalores del catálogo, y formatos PDF, JPG o PNGhasta el tamaño configurado | Entidad interna del agregado Employee |
| Value Objects | PersonName,IdentityDocument,BirthDate, ContactInfo,PhoneNumber, Address,EmploymentPeriod,TerminationDetails | Encapsulan y validan los datospersonales y laborales delcolaborador, evitando laproliferación de atributosprimitivos en el agregado. | Cada uno con su valor y sus reglas de validación. EmploymentPeriod define el inicio y el fin delvínculo; TerminationDetails registra la fecha yel motivo del cese | Componentes inmutables de Employee |
| Enumerations | EmploymentStatus,ContractType,IdentityDocumentType,DocumentType,AssignmentChangeType | Catálogos cerrados delcontexto. EmploymentStatus :ACTIVE, SUSPENDED,TERMINATED. ContractType :INDEFINITE, FIXED_TERM,PART_TIME, INTERNSHIP. AssignmentChangeType : HIRE,REASSIGNMENT,REINSTATEMENT. DocumentType reúne los nuevetipos de documento delexpediente | Valores enumerados | Tipan a los agregados yentidades del contexto |

Sub-capa Model — Commands, Queries y Events

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| Command | RegisterEmployeeCommand | Alta de un colaborador con su primera asignación de área y puesto. | Datos personales, contacto,dirección, tipo de contrato,fecha de ingreso, areaId, positionId | Desencadena EmployeeRegistered |
| Command | UpdateEmployeePersonalDataCommand | Actualiza los datos personales y de contacto. | employeeId y los ValueObjects correspondientes | Procesado por EmployeeCommandServiceImpl |
| Command | AssignJobCommand | Reasigna área y puesto,cerrando la asignación vigente. | employeeId, areaId, positionId, effectiveDate | Valida que el puesto pertenezca al área |
| Command | AssignDirectManagerCommand | Asigna o reasigna el jefe directo. | employeeId , managerId | Valida la autojefatura y la ausencia deciclos. Desencadena DirectManagerAssigned |
| Command | TerminateEmployeeCommand | Registra el cese del colaborador. | employeeId , terminationDate , reason | Rechazado si conserva subordinados sinreasignar. Desencadena EmployeeTerminated |
| Command | ReinstateEmployeeCommand | Reincorpora a un colaborador cesado abriendo un nuevo período de empleo. | employeeId, areaId, positionId, reinstatementDate | Desencadena EmployeeReinstated |
| Command | AttachEmployeeDocumentCommand | Adjunta un documento al expediente. | employeeId , documentType , file | Valida tipo y tamaño de archivo |
| Command | CreateAreaCommand, UpdateAreaCommand,CreatePositionCommand,UpdatePositionSalaryCommand | Administran el catálogo de áreas y puestos. | Campos de cada operación | Procesados por OrganizationCommandServiceImpl |
| Query | GetEmployeeByIdQuery | Recupera la ficha completa de un colaborador | employeeId | Procesada por EmployeeQueryServiceImpl |
| Query | GetAllEmployeesByAreaQuery | Recupera los colaboradores de un área. | areaId, onlyActive | Alimenta el directorio y los indicadores operativos |
| Query | GetDirectManagerByEmployeeIdQuery | Resuelve el jefe directo de un colaborador. | employeeId | Consumida por Request a través de la fachada |
| Query | GetOrganizationChartQuery | Construye el organigrama recorriendo las relaciones directManagerId | rootEmployeeId | Alimenta la vista de organigrama de laaplicación móvil |
| Query | GetJobAssignmentHistoryQuery | Recupera el historial de asignaciones de uncolaborador | employeeId | Alimenta la vista de trayectoria laboral |
| Domain Event | EmployeeRegistered | Notifica el alta de un colaborador.Corresponde al evento Colaborador Registrado Del canvas | employeeId, username, areaId, contractType, hireDate, occurredOn | Consumido por IAM, que crea la cuenta, ypor Benefits, que inicializa el saldo devacaciones |
| Domain Event | DirectManagerAssigned | Notifica un cambio en la línea de reporte | employeeId, managerId, occurredOn | Consumido por Request para actualizar elruteo de aprobaciones |
| Domain Event | EmployeeTerminated | Notifica el cese.Corresponde al evento Cese Registrado | employeeId, terminationDate, occurredOn | Consumido por IAM, Request, Attendancey Benefits. |
| Domain Event | EmployeeReinstated | Notifica la reincorporación de un colaborador cesado | employeeId, reinstatementDate, occurredOn | Consumido por IAM y Benefits |
| Domain Event | AreaCreated | Notifica la creación de un área | areaId, name, occurredOn | Consumido por Wellbeing para asociaroficinas a áreas |

Sub-capa Services y Repositories

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| Interface | EmployeeCommandService,EmployeeQueryService | Contratos de escritura y lectura sobre colaboradores. | handle() sobrecargado por comando y consulta | Implementados enApplication. |
| Interface | OrganizationCommandService,OrganizationQueryService | Contratos sobre el catálogo de áreas y puestos. | handle() sobrecargado | Implementados enApplication. |
| Interface | EmployeeRepository | Persistencia del agregado Employee | findByIdentityDocument(), findAllByAreaId(), findAllByDirectManagerId(), existsActiveByIdentityDocument(), countActiveSubordinates() | Implementado enInfrastructure. |
| Interface | AreaRepository, PositionRepository | Persistencia de las entidades de catálogo | findByName(), existsByName(), findAllByAreaId() | Implementado enInfrastructure. |

#### 2.6.2.2. Interface Layer

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| Resource | RegisterEmployeeResource,UpdateEmployeeResource, AssignJobResource,TerminateEmployeeResource,AttachDocumentResource | Estructuras de entrada de las operaciones sobre colaboradores. | Campos de cada comando | Recibidos por EmployeesController |
| Resource | EmployeeResource, EmployeeSummaryResource | Respuestas con la ficha completa y con la versión reducida para listados. | id, fullName ,identityDocument, position, area, contractType, status, directManagerName, hireDate | Producidos por sus assemblers |
| Resource | AreaResource, PositionResource,JobAssignmentResource, OrganizationChartResource | Respuestas del catálogo organizativo, del historial de asignaciones y del organigrama en árbol. | Campos de cada entidad | Producidos por susassemblers |
| Assembler | EmployeeResourceFromEntityAssembler,RegisterEmployeeCommandFromResourceAssembler,OrganizationChartResourceFromEntityAssembler ysus equivalentes | Transforman Entre recursos REST y objetos de dominio | toResourceFromEntity() , toCommandFromResource() | Usados por loscontroladores |
| Controller | EmployeesController | Endpoints de gestión y consulta de colaboradores | POST /api/v1/employees, GET/api/v1/employees/{id}, GET/api/v1/employees/me, PUT/api/v1/employees/{id}/personal-data, PUT /api/v1/employees/{id}/job, PUT/api/v1/employees/{id}/direct-manager, POST/api/v1/employees/{id}/termination, POST/api/v1/employees/{id}/reinstatement, POST /api/v1/employees/{id}/documents | Restringido al rolHR_STAFF, salvo laconsulta de la propiaficha |
| Controller | AreasController, PositionsController | Endpoints de administración del catálogo organizativo. | POST /api/v1/areas, GET /api/v1/areas, POST /api/v1/positions, PATCH/api/v1/positions/{id}/reference-salary | Restringidos al rolHR_STAFF |
| Controller | OrganizationChartController | Expone el organigrama construido sobre las líneas de reporte | GET /api/v1/organization-chart | Disponible para ambosroles. |
| Facade | WorkspaceContextFacade | Fachada que expone a los demás contextos las capacidades de estructura organizacional. | fetchDirectManagerIdByEmployeeId(), fetchEmployeeFullName(), isEmployeeActive(), fetchContractTypeByEmployeeId(), fetchHireDateByEmployeeId(), fetchPositionReferenceSalary() | Consumida porRequest, Benefits,Attendance y Payroll. |

#### 2.6.2.3. Application Layer

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| CommandHandler | EmployeeCommandServiceImpl | Implementa el alta, la actualización, la reasignación, el cese y la reincorporación. Verifica la unicidad del documento entre activos, impide la auto jefatura, detecta ciclos en la jerarquía, bloquea el cese de jefes y subordinados y cierra la asignación vigente en cada cambio. | Depende de EmployeeRepository , AreaRepository , PositionRepository y elpublicador de eventos | Implementa EmployeeCommandService . Publicalos cinco eventos del contexto |
| CommandHandler | OrganizationCommandServiceImpl | Implementa la administración de áreas y puestos, validando nombres únicos y la desactivación solo de áreas sin colaboradores activos. | Depende de AreaRepository y PositionRepository | Implementa OrganizationCommandService |
| QueryHandler | EmployeeQueryServiceImpl,OrganizationQueryServiceImpl | Implementan las consultas del contexto, incluida la construcción recursiva del organigrama. | Dependen de los repositorios del contexto | Implementan las interfaces del dominio. |

#### 2.6.2.4. Infrastructure Layer

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| RepositoryImpl | JpaEmployeeRepository,JpaAreaRepository,JpaPositionRepository | Implementaciones con Spring Data JPA sobre las tablas employees , areas, positions, job_assignments y employee_documents. | Extienden JpaRepository y la interfazdel dominio | Persistencia del contexto |
| ServiceImpl | ObjectStorageFileService | Almacena los documentos del expediente fuera de la base de datos y resuelve el FileReference del Share Kernel, emitiendo enlaces temporales de descarga. | store() , generateTemporaryDownloadUrl() , delete() | Compartido con Request y Payroll |
| Publisher | SpringDomainEventPublisher | Publica los eventos de dominio mediante el mecanismo de eventos de Spring. | publish(event : DomainEvent) | Compartido por los siete contextos |
| DAO(móvil) | EmployeeDao | Acceso a la copia local de la ficha propia y del directorio del área,para su consulta sin conectividad. | upsertEmployee() , getMyEmployee() , getEmployeesByArea() , clearAll() | Room en Kotlin, Drift enFlutter |
| DataSource(móvil) | EmployeeRemoteDataSource | Cliente HTTP de los endpoints de colaboradores y organigrama. | fetchMyProfile() , fetchEmployeesByArea() , fetchOrganizationChart() | Consumido por EmployeeRepositoryImpl |
| Repository(móvil) | EmployeeRepositoryImpl | Coordina la fuente remota y la copia local, devolviendo los datos almacenados cuando no hay conectividad e informando la fecha de última sincronización. | observeMyProfile() , refresh() , getLastSyncAt() | Consumido por losViewModels |
| ViewModel(móvil) | MyProfileViewModel,EmployeeDirectoryViewModel,OrganizationChartViewModel | Gestionan el estado de la ficha personal, el directorio del área y el organigrama. | load() , refresh() , search(query) | Observados por sus pantallas |

#### 2.6.2.5. Bounded Context Software Architecture Component Level Diagrams

La Figura 51 presenta el Component Diagram del bounded context Workspace y muestra la organización de sus componentes.

En esta sección se presenta el Component Diagram correspondiente al bounded context Workspace. El diagrama muestra los componentes de la aplicación móvil y del API Backend responsables de la gestión de colaboradores, áreas, puestos, documentos y estructura organizacional.

**Figura 51:** *Component Diagram del bounded context Workspace*

![Component Diagram del bounded context Workspace](assets/Chapter-2/ComponentDiagram-workspace.png)

*Nota.* Componentes responsables de la gestión de colaboradores y estructura organizacional. Elaboración propia.
Enlace de la figura: https://drive.google.com/file/d/1snu8Q_Bu7WsscwNjeOy5MF9ciJHw9bFP/view?usp=sharing

En la Mobile App, **Profile & Directory UI** permite consultar la ficha personal, el directorio y la información organizacional. La lógica de presentación es gestionada por **MyProfileViewModel** y **OrganizationChartViewModel**, los cuales utilizan **EmployeeRepositoryImpl** para coordinar el acceso a información local y remota.

**EmployeeRemoteDataSource** consume los endpoints REST de Workspace, mientras que **EmployeeDao** mantiene localmente una copia de la ficha del colaborador y de la información relevante del área y puesto. Esta separación permite consultar información previamente sincronizada incluso cuando la conexión no está disponible.

En el API Backend, **EmployeesController**, **AreasController**, **PositionsController** y **OrganizationChartController** reciben las solicitudes relacionadas con colaboradores y estructura organizacional. Las operaciones de modificación se delegan a **EmployeeCommandServiceImpl** y **OrganizationCommandServiceImpl**, mientras que **EmployeeQueryServiceImpl** resuelve consultas de colaboradores, estructura y organigrama.

El modelo de dominio está representado principalmente por **Employee**, y la persistencia se realiza mediante los repositorios JPA correspondientes. **WorkspaceContextFacade** expone las capacidades necesarias para que otros bounded contexts consulten información organizacional sin depender directamente del modelo interno de Workspace.

Por último, **SpringDomainEventPublisher** publica eventos como **EmployeeRegistered**, **EmployeeTerminated**, **EmployeeReinstated** y **DirectManagerAssigned**, permitiendo que otros contextos reaccionen a cambios relevantes. En particular, IAM puede crear, deshabilitar o rehabilitar cuentas a partir de los eventos asociados al ciclo de vida del colaborador.

#### 2.6.2.6. Bounded Context Software Architecture Code Level Diagrams

La Figura 52 presenta el Code Diagram del bounded context Workspace y detalla las clases e interfaces que implementan sus responsabilidades.

##### 2.6.2.6.1. Bounded Context Domain Layer Class Diagrams

En esta sección se presenta el diagrama de clases UML correspondiente al Domain Layer del bounded context Workspace.

**Figura 52:** *Domain Layer Class Diagram del bounded context Workspace*

![Domain Layer Class Diagram del bounded context Workspace](assets/Chapter-2/domainlayerdiagram-workspace.png)

*Nota.* Modelo de dominio para colaboradores, áreas, puestos y documentos. Elaboración propia.

Enlace de la figura: https://drive.google.com/file/d/1u8sNJ3E3Mw8CjqBuFX0wjLQ5Fi-nZGcA/view?usp=sharing

El elemento central del modelo es **Employee**, definido como **Aggregate Root**. Esta clase concentra la información personal y laboral del colaborador, incluyendo nombre, documento de identidad, fecha de nacimiento, datos de contacto, dirección, tipo y periodo contractual, estado laboral, área, puesto, jefe directo, historial de asignaciones y documentos asociados.

La información personal se encapsula mediante Value Objects como **PersonName**, **ContactInfo**, **IdentityDocument**, **BirthDate**, **Address** y **EmploymentPeriod**. Estos objetos concentran reglas de validación específicas y evitan que datos relevantes del colaborador sean tratados únicamente como valores primitivos.

**Area** y **Position** son entidades del contexto organizacional. **Area** representa una unidad organizativa de la empresa, mientras que **Position** representa un puesto perteneciente a un área y contiene la remuneración referencial mediante el Value Object **Money**.

La entidad **JobAssignment** conserva el historial de movimientos del colaborador entre áreas y puestos, identificando el tipo de cambio mediante **AssignmentChangeType** y las fechas de inicio y término de cada asignación.

**EmployeeDocument** representa los documentos asociados a un colaborador e incluye la referencia al archivo almacenado externamente mediante FileReference. El tipo de documento se restringe a través de **DocumentType**.

El Aggregate Root mantiene además reglas como la unicidad del documento de identidad entre colaboradores activos, la imposibilidad de que un colaborador sea su propio jefe directo y la restricción de terminar el vínculo de un colaborador mientras mantenga subordinados asignados. Asimismo, cambios de área o puesto generan nuevas entradas en el historial de **JobAssignment**.

##### 2.6.2.6.2. Bounded Context Database Design Diagram

En esta sección se presenta el Database Design Diagram correspondiente al bounded context Workspace.

**Figura 53:** *Database Design Diagram del bounded context Workspace*

![Database Design Diagram del bounded context Workspace](assets/Chapter-2/databasedesigndiagram.png)

*Nota.* Tablas y relaciones de persistencia del bounded context Workspace. Elaboración propia.

Enlace de la figura: https://drive.google.com/file/d/1yczRTCR5K1A8NS5KYfTFhkmCg0iTq5Ys/view?usp=sharing

La tabla principal es **employees**, donde se persiste la información personal y laboral del colaborador. Incluye sus datos de identificación, contacto, dirección, fechas contractuales, estado laboral y las referencias al área, puesto y jefe directo.

La relación jerárquica entre colaboradores se representa mediante **direct_manager_id**, una clave foránea autorreferenciada sobre **employees**. De esta manera, un colaborador puede estar asociado opcionalmente a otro colaborador que actúe como su jefe directo.

La tabla **areas** almacena las unidades organizacionales de la empresa, mientras que **positions** registra los puestos disponibles dentro de cada área. Cada puesto referencia a su área mediante **area_id** e incluye la remuneración referencial y su moneda.

**job_assignments** conserva el historial de cambios de área y puesto de cada colaborador. Cada registro hace referencia al empleado, área y posición correspondientes, e incluye el tipo de cambio y su periodo de vigencia.

Finalmente, **employee_documents** almacena los metadatos de los documentos asociados al colaborador, como tipo, nombre, formato, tamaño, ubicación del archivo y fecha de carga. El archivo físico no se guarda directamente en la base de datos, sino en el servicio de almacenamiento externo representado en el Component Diagram.

### 2.6.3. Bounded Context: Attendance

Contexto de soporte operativo que recibe las marcaciones de entrada y salida del personal y las consolida, según la jornada del puesto, en un registro diario depurado con sus horas efectivas y su clasificación. Es de registro y consulta: no deriva descuentos ni pagos, y para el colaborador los registros son de solo lectura.

#### 2.6.3.1. Domain Layer

Sub-capa Model — Aggregates, Entities, Value Objects y Enumerations

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| AggregateRoot | AttendanceRecord | Registro consolidado de la asistencia de un colaborador en una fecha. Se construye a partir de las marcaciones del día y de la jornada del puesto | Atributos: id, employeeId , workDate , checkInTime, checkOutTime , workedHours , status . Métodos de fábrica: fromPunches(), absence() . Métodos: justify(), isComplete() . Invariantes: un registro por colaborador y fecha,con entrada y salida se calculan las horas efectivas y el estado resulta ON_TIME o LATE según la jornada, con entrada sin salida el estado es INCOMPLETE y las horas quedan vacías, y un día laborable sin marcaciones de un colaborador activo genera ABSENT | Construido desde Punch y WorkSchedule .Referencia EmployeeId. |
| Entity | Punch | Marcación individual de entrada o de salida. | Atributos: id, employeeId, punchedAt, type : PunchType .Método: occurredOn(date) | Insumo del método de fábrica del agregado. |
| Entity | WorkSchedule | Jornada laboral esperada,asociada al puesto, con sus días, su horario y su tolerancia | Atributos: id, positionId, days, timeRange : TimeRange, tolerance : LateTolerance | Referenciada por el cálculo del estado.Tipada sobre PositionId del Shared Kernel. |
| Value Object | TimeRange | Rango horario de la jornada | startTime, endTime, \+ contains(), \+durationInMinutes() | Componente de WorkSchedule |
| Value Object | WorkedHours | Horas efectivamente registradas en la fecha | value : Duration, \+toDecimalHours(), \+ isEmpty() | Derivado por el método de fábrica |
| Value Object | LateTolerance | Minutos de tolerancia antes de considerar tardanza | minutes, \+ allows(delayInMinutes) : boolean | Componente de WorkSchedule |
| Enumerations | AttendanceStatus,PunchType | AttendanceStatus : ON_TIME,LATE, INCOMPLETE, ABSENT,JUSTIFIED. PunchType :CHECK_IN, CHECK_OUT | Valores enumerados | Tipan al agregado ya la entidad |

Sub-capa Model — Commands, Queries y Events

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| Command | RegisterPunchCommand | Registra una marcación de entrada o de salida enviada desde la aplicación móvil. | employeeId, punchedAt, type | Procesado por AttendanceCommandServiceImpl |
| Command | BuildDailyAttendanceCommand | Consolida las marcaciones de una fecha en el registro diario | workDate, employeeId | Ejecutado también por la tarea programada de cierre diario |
| Command | JustifyAttendanceCommand | Registra la justificación de una falta o una tardanza | attendanceRecordId, reason, evidenceUrl | Reservado al rol HR STAFF |
| Command | CreateWorkScheduleCommand,AssignWorkScheduleToPositionCommand | Administran las jornadas laborales y su asignación a los puestos | Campos de cada operación | Restringidos al rol HR STAFF |
| Query | GetAttendanceRecordsByEmployeeIdQuery | Historial de asistencia de un colaborador en un rango de fechas | employeeId, fromDate, toDate | Alimenta la pantalla Mi Asistencia |
| Query | GetDailyAttendanceByAreaQuery | Asistencia de una fecha para los colaboradores de un área | areaId, workDate | Alimenta los indicadores operativos |
| DomainEvent | AttendanceRecordBuilt | Notifica la consolidación del registro diario. Corresponde Al evento Marcación Registrada del canvas | employeeId, workDate, status, occurredOn | Consumido por los indicadoresoperativos |
| DomainEvent | LateArrivalDetected | Notifica una tardanza.Corresponde al evento Tardanza Identificada | employeeId, workDate, delayInMinutes, occurredOn | Consumido por el handler denotificaciones |
| DomainEvent | AbsenceDetected | Notifica una falta de un colaborador activo | employeeId, workDate, occurredOn | Consumido por el handler de notificaciones |
| DomainEvent | OvertimeCalculated | Notifica el sobretiempo respecto de la jornada esperada. Corresponde al evento Sobretiempo Calculado | employeeId, workDate, minutes, occurredOn | Consumido por los indicadores operativos |

Sub-capa Services y Repositories

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| Interface | AttendanceCommandService,AttendanceQueryService | Contratos de escritura y lectura del contexto | handle() sobrecargado | Implementados en Application |
| Interface | AttendanceRecordRepository | Persistencia del agregado | findByEmployeeIdAndWorkDate(), findAllByEmployeeIdAndWorkDateBetween(), existsByEmployeeIdAndWorkDate() | Implementado en Infrastructure. |
| Interface | PunchRepository,WorkScheduleRepository | Persistencia de las marcaciones crudas y de las jornadas | findAllByEmployeeIdAndPunchedAtBetween(), findByPositionId() | Implementado en Infrastructure. |

#### 2.6.3.2. Interface Layer

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| Resource | RegisterPunchResource, JustifyAttendanceResource,CreateWorkScheduleResource | Estructuras de entrada del contexto | Campos de cada comando | Recibidos por los controladores |
| Resource | AttendanceRecordResource,WorkScheduleResource | Respuestas con el registro diario y la jornada del puesto | workDate, checkInTime, checkOutTime, workedHours , status | Producidos por sus assemblers |
| Assembler | AttendanceRecordResourceFromEntityAssembler,RegisterPunchCommandFromResourceAssembler | Transforman entre recursos REST y objetos de dominio | toResourceFromEntity() , toCommandFromResource() | Usados por los controladores |
| Controller | AttendanceController | Endpoints demarcación,consulta y justificación | POST /api/v1/attendance/punches, GET/api/v1/attendance/me, GET/api/v1/attendance/areas/{areaId}, POST/api/v1/attendance/{id}/justification | La consulta por área y la justificación quedan restringidas al rol HR STAFF. |
| Controller | WorkSchedulesController | Endpoints de administración de jornadas | POST /api/v1/work-schedules, GET/api/v1/work-schedules, PUT/api/v1/positions/{id}/work-schedule | Restringido al rol HR STAFF. |

#### 2.6.3.3. Application Layer

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| CommandHandler | AttendanceCommandServiceImpl | Implementa el registro demarcaciones y la consolidación diaria.Recupera la jornada del puesto mediante WorkspaceContextFacade, aplica la tolerancia y clasifica el día. Genera Faltas para los colaboradores activos sin marcación. | Depende de AttendanceRecordRepository, PunchRepository, WorkScheduleRepository, WorkspaceContextFacade y el publicador de eventos | Implementa AttendanceCommandService |
| QueryHandler | AttendanceQueryServiceImpl | Implementa las consultas de historial por colaborador y por área. | Depende de AttendanceRecordRepository | Implementa AttendanceQueryService |
| EventHandler | EmployeeTerminatedEventHandler | Cierra el registro de asistencia a partir de la fecha de baja y deja de generar faltas. | on(event : EmployeeTerminated) | Escucha el evento de Workspace |

#### 2.6.3.4. Infrastructure Layer

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| RepositoryImpl | JpaAttendanceRecordRepository,JpaPunchRepository,JpaWorkScheduleRepository | Implementaciones con SpringData JPA sobre las tablas attendance_records, punches, work_schedules y work_schedule_days. | Extienden JpaRepository y la interfaz del dominio | Persistencia del contexto |
| Scheduler | DailyAttendanceClosingScheduler | Tarea programada que al finalde cada jornada consolida lasmarcaciones del día y genera lasfaltas correspondientes. | runDailyClosing() anotado con @Scheduled | Emite BuildDailyAttendanceCommand |
| DAO(móvil) | AttendanceDao | Copia local del historial de asistencia y cola de marcaciones pendientes de sincronizar cuando el dispositivo está sin conexión. | upsertRecords(), getRecords(), enqueuePendingPunch(), getPendingPunches(), clearPendingPunch() | Room en Kotlin, Drift en Flutter |
| DataSource(móvil) | AttendanceRemoteDataSource | Cliente HTTP de los endpointsde asistencia. | registerPunch(), fetchMyAttendance() | Consumido por AttendanceRepositoryImpl |
| Worker(móvil) | PendingPunchSyncWorker | Trabajo en segundo plano que reenvía las marcaciones encoladas al restablecerse la conectividad. WorkManager enKotlin, workmanager en Flutter | doWork() | Consume el DAO y el data source del contexto. |
| ViewModel(móvil) | CheckInViewModel,MyAttendanceViewModel | Gestionan la pantalla demarcación y el historial de asistencia, indicando cuándo una marcación quedó encolada por falta de conexión. | onPunchRequested(type), load(from, to) | Observados por sus pantallas. |

#### 2.6.3.5. Bounded Context Software Architecture Component Level Diagrams

La Figura 54 presenta el Component Diagram del bounded context Attendance y muestra la relación entre sus componentes.

En esta sección se presenta el Component Diagram correspondiente al bounded context Attendance. El diagrama muestra los componentes que participan en el registro de marcaciones, consulta del historial de asistencia, administración de horarios y consolidación diaria de jornadas.

**Figura 54:** *Component Diagram del bounded context Attendance*

![Component Diagram del bounded context Attendance](assets/Chapter-2/componentdiagram-attendance.png)

*Nota.* Componentes responsables del registro y procesamiento de asistencia. Elaboración propia.

Enlace de la figura: https://drive.google.com/file/d/1J4t1ce5stv-HXrLSA2HhZdxnXsmLmtKm/view?usp=sharing


En la Mobile App, **Attendance UI** permite al colaborador registrar sus marcaciones y consultar su historial. **CheckInViewModel** y **MyAttendanceViewModel** gestionan el estado de estas operaciones y delegan el acceso a los datos en **AttendanceRepositoryImpl**.

El repositorio coordina **AttendanceRemoteDataSource**, utilizado para comunicarse con el API Backend, y **AttendanceDao**, encargado de la persistencia local. Cuando una marcación no puede ser enviada inmediatamente, queda pendiente y **PendingPunchSyncWorker** intenta sincronizarla posteriormente cuando se restablece la conexión.

En el **API Backend**, **AttendanceController** y **WorkSchedulesController** reciben las solicitudes relacionadas con asistencia y horarios. Las operaciones de modificación se delegan a **AttendanceCommandServiceImpl**, mientras que **AttendanceQueryServiceImpl** resuelve las consultas de historial de asistencia.

**AttendanceCommandServiceImpl** utiliza **WorkspaceContextFacade** para obtener información necesaria del colaborador y de su jornada laboral sin acceder directamente al modelo interno de Workspace. Asimismo, construye y actualiza el agregado **AttendanceRecord** y utiliza los repositorios JPA para persistir los cambios.

El contexto incorpora además **DailyAttendanceClosingScheduler**, encargado del cierre diario de jornadas, y **Attendance Event Handlers**, que reaccionan a eventos provenientes de otros contextos, como la baja de un colaborador.

#### 2.6.3.6. Bounded Context Software Architecture Code Level Diagrams

La Figura 55 presenta el Code Diagram del bounded context Attendance y detalla las clases e interfaces que conforman el contexto.

##### 2.6.3.6.1. Bounded Context Domain Layer Class Diagrams

En esta sección se presenta el diagrama de clases UML correspondiente al Domain Layer del bounded context Attendance.

**Figura 55:** *Domain Layer Class Diagram del bounded context Attendance*

![Domain Layer Class Diagram del bounded context Attendance](assets/Chapter-2/domainlayerdiagram-attendance.png)

*Nota.* Modelo de dominio para marcaciones, registros diarios y justificaciones. Elaboración propia.

Enlace de la figura: https://drive.google.com/file/d/12dc4bxpE5hX4UZxYk3-CjdCB3XBWB8c2/view?usp=sharing

El elemento central del dominio es **AttendanceRecord**, definido como **Aggregate Root**. Representa el registro de asistencia de un colaborador para una fecha determinada y contiene la hora de entrada, hora de salida, horas trabajadas y estado de asistencia.

El agregado se construye a partir de las marcaciones **Punch** y del horario correspondiente mediante **fromPunches()**. También permite representar directamente una ausencia mediante **absence()** y registrar una justificación mediante **justify()**.

**Punch** representa cada marcación individual realizada por un colaborador y distingue entre entradas y salidas mediante la enumeración **PunchType**, cuyos valores son **CHECK_IN** y **CHECK_OUT**.

**WorkSchedule** representa el horario correspondiente a un puesto y contiene el rango horario de la jornada, la tolerancia permitida para tardanzas y los días de trabajo establecidos. Para ello utiliza los Value Objects **TimeRange** y **LateTolerance**.

Las horas procesadas se encapsulan mediante **WorkedHours**, que diferencia las horas efectivas y las horas de sobretiempo. Finalmente, **AttendanceStatus** clasifica cada jornada como **ON_TIME**, **LATE**, **ABSENT**, **JUSTIFIED** o **INCOMPLETE**.

##### 2.6.3.6.2. Bounded Context Database Design Diagram

En esta sección se presenta el Database Design Diagram correspondiente al bounded context Attendance.

**Figura 56:** *Database Design Diagram del bounded context Attendance*

![Database Design Diagram del bounded context Attendance](assets/Chapter-2/databasedesogm-attendance.png)

*Nota.* Tablas y relaciones de persistencia del bounded context Attendance. Elaboración propia.

Enlace de la figura: https://drive.google.com/file/d/1e5BoZGv0-PWcaU-l0E1_U2KfwwL12Z8U/view?usp=sharing

La tabla **attendance_records** almacena el registro diario consolidado de cada colaborador. Contiene la fecha de trabajo, las horas de entrada y salida, las horas efectivas, el sobretiempo y el estado final de la jornada. **employee_id** funciona como una referencia lógica al colaborador administrado por el bounded context Workspace.

La tabla **punches** registra cada marcación individual realizada por el colaborador, almacenando el momento de la marcación, su tipo y, cuando corresponda, la referencia al **attendance_record** al que pertenece.

Los horarios laborales se almacenan en **work_schedules**. Cada registro se encuentra relacionado lógicamente con un **position_id** perteneciente a Workspace y define la hora de inicio, hora de término y tolerancia para tardanzas.

Finalmente, **work_schedule**_days complementa al horario almacenando los días de la semana en los que este resulta aplicable. Su clave compuesta por **work_schedule_id** y **day_of_week** permite asociar múltiples días laborales a un mismo horario.

### 2.6.4. Bounded Context: Request

Contexto principal que administra de punta a punta el ciclo de vida de los trámites del colaborador. Los tipos de solicitud son parametrizables: la organización define qué tipos existen, qué campos pide cada uno y si descuentan saldo, de modo que agregar un trámite nuevo no requiere modificar el código. Es el contexto que integra el servicio externo de notificaciones push.

#### 2.6.4.1. Domain Layer

Sub-capa Model — Aggregates, Entities, Value Objects y Enumerations

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| AggregateRoot | Request | Petición formal de un colaborador. Encapsula su tipo, período, valores de campos, adjuntos,aprobador, estado e historial, y custodia las transiciones válidas del flujo. | Atributos: id, requesterId, requestType, period, fieldValues, attachments, approver, status, submittedAt, history. Métodos: approve(), reject(), returnForReview() , resubmit(), cancel(), isAssignedTo(), requestedDays(), isResolved(). Invariantes: todos los campos obligatorios del tipo deben tener valor, el adjunto es obligatorio cuando el tipo lo exige, si el tipo descuenta saldo el disponible en Benefits Debe cubrir los días solicitados, el aprobador es el jefe directo declarado en Workspace y a falta de este el rol HR STAFF, solo el aprobador asignado puede resolverla, el motivo de rechazo y el comentario de revisión son obligatorios, y cada transición agrega una entrada al historial | Compuesto por FieldValue, RequestHistory y FileReference. Referencia RequestType y EmployeeId. |
| Entity | RequestType | Tipo de trámite parametrizable definido por la organización. Determina Los campos que solicita, y exige adjunto y si descuenta saldo. | Atributos: id, name, description, requiresAttachment, balanceDeduction: BalanceDeduction, fields :List<RequestField>, active. Métodos: addField(), deactivate(), deductsBalance() | Referenciada por Request .Compuesta por RequestField. |
| Entity | RequestField | Definición de un campo del formulario de un tipo de solicitud. | Atributos: id, key : FieldKey, label, dataType :FieldDataType, required, displayOrder | Entidad interna de RequestType. |
| Entity | RequestHistory | Anotación de cada transición de estado, con su autor, su comentario y su fecha. Es lo que da trazabilidad completa al flujo. | Atributos: id, actorId, previousStatus , newStatus, comment, occurredAt | Entidad interna de Request .Sostiene el criterio de éxito del100% de solicitudes trazables. |
| Value Object | RequestPeriod | Período solicitado,construido sobre DateRange del SharedKernel. | Atributos de rango de fechas. Métodos: countCalendarDays(), countBusinessDays(holidays) | Componente de Request .Recibe los feriados del servicio externo de calendario. |
| Value Object | Approver | Aprobador resuelto al momento de presentar la solicitud, con el criterio que lo determinó. | Atributos: employeeId , type : ApproverType | Componente de Request .Resuelto mediante WorkspaceContextFacade. |
| Value Object | FieldKey, FieldValue | Clave y valor de cada campo del formulario dinámico. FieldValue valida el contenido contra el FieldDataType declarado. | FieldKey: value. FieldValue: key, value, \+matches(dataType) : boolean | Componentes de Request y RequestField. |
| Enumerations | RequestStatus,ApproverType,BalanceDeduction,FieldDataType | Catálogos del contexto. RequestStatus :IN_PROGRESS,UNDER_REVIEW,APPROVED, REJECTED,CANCELLED. ApproverType :DIRECT_MANAGER,HR_STAFF. BalanceDeduction: NONE,VACATION_DAYS,BENEFIT_BALANCE | Valores enumerados | Tipan al agregado y a sus entidades. |

Sub-capa Model — Commands, Queries y Events

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| Command | CreateRequestTypeCommand,AddRequestFieldCommand,DeactivateRequestTypeCommand | Administran el catálogo de tipos de solicitud y sus campos. | Campos de cada operación | Restringidos al rol HR STAFF |
| Command | SubmitRequestCommand | Presenta una solicitud con sus valores de campos y sus adjuntos | requesterId, requestTypeId, startDate, endDate, fieldValues, attachments | Valida campos obligatorios, adjuntos y saldo. Desencadena RequestSubmitted. |
| Command | ApproveRequestCommand,RejectRequestCommand,ReturnRequestForReviewCommand,ResubmitRequestCommand,CancelRequestCommand | Ejecutan las transiciones del flujo. | requestId , actorId y el motivo o comentario según corresponda | Procesados por RequestCommandServiceImpl |
| Query | GetRequestByIdQuery | Recupera el detalle de una solicitud con su historial. | requestId , requesterId | Verifica la titularidad o la condición de aprobador |
| Query | GetRequestsByRequesterIdQuery | Historial de solicitudes de un colaborador | requesterId , status | Alimenta la bandeja Mis Solicitudes |
| Query | GetPendingRequestsByApproverIdQuery | Solicitudes pendientesde resolución de unaprobador. | approverId | Alimenta la bandeja de aprobación |
| Query | GetActiveRequestTypesQuery | Tipos de solicitud vigentes con sus campos, para construir el formulario en la aplicación | Sin parámetros | Permite que la app arme el formulario sin conocer los tipos de antemano |
| Domain Event | RequestSubmitted | Notifica la presentación de una solicitud.Corresponde al eventoSolicitud Creada del canvas | requestId, requesterId, approverId, requestTypeName, occurredOn | Consumido por el handler de notificaciones, que avisa al aprobador |
| Domain Event | RequestApproved | Notifica la aprobación.Corresponde al eventoSolicitud Aprobada | requestId, requesterId, requestedDays, balanceDeduction, occurredOn | Consumido por Benefits, que descuenta el saldo, y por el handler de notificaciones |
| Domain Event | RequestRejected, RequestReturnedForReview,RequestCancelled | Notifican las demásresoluciones del flujo | requestId , actorId ,motivo o comentario, occurredOn | Consumidos por el handler de notificaciones y, en el caso de la cancelación de una solicitud ya aprobada, por Benefits. |

Sub-capa Services y Repositories

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| Interface | RequestCommandService,RequestQueryService | Contratos de escritura y lectura sobre solicitudes | handle() sobrecargado | Implementados en Application. |
| Interface | RequestTypeCommandService,RequestTypeQueryService | Contratos sobre el catálogo de tipos de solicitud | handle() sobrecargado | Implementados en Application. |
| Interface | RequestRepository | Persistencia del agregado Request | findAllByRequesterId(), findAllByApproverEmployeeIdAndStatus(), existsOverlappingRequest() | Implementado en Infrastructure. |
| Interface | RequestTypeRepository | Persistencia de los tipos de solicitud y sus campos | findAllByActiveTrue(), existsByName() | Implementado en Infrastructure. |

#### 2.6.4.2. Interface Layer

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| Resource | SubmitRequestResource, ResolveRequestResource,ResubmitRequestResource | Estructuras de entrada del flujo de solicitudes. | Campos de cada comando, incluidos los pares clave y valor del formulario dinámico | Recibidos por RequestsController |
| Resource | RequestResource, RequestHistoryResource,RequestTypeResource, RequestFieldResource | Respuestas con el detalle de la solicitud, su historial y la definición de los tipos y sus campos | Campos de cada elemento | Producidos por sus assemblers |
| Assembler | SubmitRequestCommandFromResourceAssembler,RequestResourceFromEntityAssembler,RequestTypeResourceFromEntityAssembler | Transforman entre recursos REST y objetos de dominio. | toCommandFromResource(), toResourceFromEntity() | Usados por los controladores. |
| Controller | RequestsController | Endpoints representación,consulta y resolución de solicitudes. | POST /api/v1/requests, GET/api/v1/requests/me, GET/api/v1/requests/pending-approval, GET/api/v1/requests/{id}, POST/api/v1/requests/{id}/approve, POST/api/v1/requests/{id}/reject, POST/api/v1/requests/{id}/return-for-review, POST/api/v1/requests/{id}/resubmit, POST/api/v1/requests/{id}/cancel | Verifica mediante IamContextFacade que el actor sea el aprobado asignado. |
| Controller | RequestTypesController | Endpoints de administración del catálogo de tipos | POST /api/v1/request-types, GET/api/v1/request-types, POST/api/v1/request-types/{id}/fields | Restringido al rol HR STAFF, salvo la consulta de tipos vigentes |
| Controller | DeviceTokensController | Registra y da debaja el token de dispositivo del usuario para la entrega de notificaciones push | POST /api/v1/device-tokens, DELETE/api/v1/device-tokens/{token} | Consumido por la aplicación móvil al iniciar sesión y al cerrarla |

#### 2.6.4.3. Application Layer

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| CommandHandler | RequestCommandServiceImpl | Implementa el ciclo de vida de la solicitud. Al presentarla resuelve el aprobador con WorkspaceContextFacade , valida los campos obligatorios contra la definición del tipo, verifica de forma síncrona el saldo con BenefitsContextFacade Cuando el tipo descuenta días, calcula los días hábiles descontando feriados y comprueba que no exista un período superpuesto. Al resolverla exige motivo en el rechazo y comentario en la devolución. | Depende de RequestRepository, RequestTypeRepository, WorkspaceContextFacade, BenefitsContextFacade, HolidayCalendarService y el publicador de eventos | Implementa RequestCommandService |
| CommandHandler | RequestTypeCommandServiceImpl | Implementa la administración de tipos de solicitud y sus campos. | Depende de RequestTypeRepository | Implementa RequestTypeCommandService |
| QueryHandler | RequestQueryServiceImpl,RequestTypeQueryServiceImpl | Implementan las consultas del contexto aplicando la verificación de titularidad. | Dependen de los repositorios del contexto | Implementan las interfaces del dominio. |
| EventHandler | RequestNotificationEventHandler | Reacciona a los cinco eventos del contexto enviando la notificación push correspondiente al aprobador o al solicitante. Es el punto donde se integra el servicio externo de tercero declarado en el Capítulo I. | on() sobrecargado para cada evento | Usa NotificationService |
| EventHandler | EmployeeTerminatedEventHandler | Cancela las solicitudes pendientes de un colaborador cesado. | on(event :EmployeeTerminated) | Escucha el evento de Workspace |
| EventHandler | DirectManagerAssignedEventHandler | Reasigna el aprobador de las solicitudes aún no resueltas cuando cambia la línea de reporte | on(event :DirectManagerAssigned) | Escucha el evento de Workspace |
| Interface | NotificationService | Contrato para el envío de notificaciones a los dispositivos de los usuarios. | notifyApprover(), notifyRequester(), registerDeviceToken(), revokeDeviceToken() | Implementado en Infrastructure |
| Interface | HolidayCalendarService | Contrato para obtener los feriados nacionales del cómputo de días hábiles. | getHolidaysForYear(year,countryCode) :List<LocalDate> | Implementado en Infrastructure |

#### 2.6.4.4. Infrastructure Layer

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| RepositoryImpl | JpaRequestRepository,JpaRequestTypeRepository | Implementaciones con SpringData JPA sobre las tablas requests, request_field_values, request_attachments, request_history, request_types y request_fields | Extienden JpaRepository y la interfaz del dominio | Persistencia del contexto. |
| RepositoryImpl | JpaDeviceTokenRepository | Persistencia de los tokens de dispositivo registrados por cada usuario, necesarios para dirigir las notificaciones push | findAllByUserAccountId() , upsert() , deleteByToken() | Requiere agregar la tabla device_tokens al esquema. |
| ServiceImpl | FirebaseCloudMessagingNotificationService | Implementación de NotificationService sobre Firebase Cloud Messaging.Constituye la integración con un servicio externo de terceros exigida por el enunciado | notifyApprover(), notifyRequester(), sendToDevice(token,payload) | Consulta JpaDeviceTokenRepository |
| ServiceImpl | PublicHolidayApiAdapter | Implementación de HolidayCalendarService que consume una API pública de feriados nacionales del Perú, con copia en caché para tolerar la indisponibilidad del proveedor | getHolidaysForYear() | Integración externa adicionaldeclarada en el Capítulo I. |
| DAO(móvil) | RequestDao, RequestTypeDao | Copia local de las solicitudes propias, de la bandeja de aprobación y de la definición de los tipos vigentes, para consulta y armado del formulario sin conectividad | upsertAll(), getMyRequests(), getPendingApprovals(), getActiveTypes() | Room en Kotlin, Drift en Flutter. |
| DataSource(móvil) | RequestRemoteDataSource | Cliente HTTP de los endpoints de solicitudes y tipos | submit(), fetchMyRequests(), fetchPendingApprovals(), approve(), reject(), fetchActiveTypes() | Consumido por RequestRepositoryImpl |
| Adapter(móvil) | PushNotificationReceiver | Recibe los mensajes de Firebase Cloud Messaging, construye la notificación del sistema operativo y habilita resolver la solicitud desde la propia notificación. EnKotlin extiende FirebaseMessagingService ; en Flutter usa firebase_messaging .Constituye el acceso al sistema de notificaciones del dispositivo declarado en el Capítulo I. | onMessageReceived(), onNewToken(),buildApprovalAction() | Registra el token mediante DeviceTokensController |
| ViewModel(móvil) | MyRequestsViewModel,ApprovalInboxViewModel,NewRequestViewModel | Gestionan la bandeja personal, la bandeja de aprobación y el formulario dinámico, que se construye a partir de la definición de campos del tipo seleccionado | load(), selectType(), submit(), approve(), reject() | Observados por sus pantallas |

#### 2.6.4.5. Bounded Context Software Architecture Component Level Diagrams

La Figura 57 presenta el Component Diagram del bounded context Request y muestra los componentes responsables del ciclo de vida de las solicitudes.

En esta sección se presenta el Component Diagram correspondiente al bounded context Request. El diagrama muestra los componentes responsables de la creación, seguimiento, aprobación y notificación de solicitudes.

**Figura 57:** *Component Diagram del bounded context Request*

![Component Diagram del bounded context Request](assets/Chapter-2/componentdiagram-request.png)

*Nota.* Componentes responsables del ciclo de vida y aprobación de solicitudes. Elaboración propia.

Enlace de la figura: https://drive.google.com/file/d/1N2LySDDv1rNeUwn2AUpTihYr5-i9wkFa/view?usp=sharing

En la **Mobile App**, **Requests UI** permite al usuario crear solicitudes y consultar su estado. **MyRequestsViewModel**, **ApprovalInboxViewModel** y **NewRequestViewModel** administran los flujos de consulta, aprobación y registro respectivamente.

**RequestRepositoryImpl** coordina el acceso local y remoto. Para ello utiliza **RequestDao**, encargado de la persistencia local, y **RequestRemoteDataSource**, que consume los endpoints expuestos por el API Backend.

**PushNotificationReceiver** procesa las notificaciones recibidas mediante Firebase Cloud Messaging y permite actualizar el estado mostrado en la aplicación cuando una solicitud cambia.

En el API Backend, **RequestsController**, **RequestTypesController** y **DeviceTokensController** reciben las peticiones relacionadas con solicitudes, tipos configurables y dispositivos registrados para notificaciones.

Las operaciones de modificación son gestionadas por **RommandequestCServiceImpl** y **RequestTypeCommandServiceImpl**, mientras que **RequestQueryServiceImpl** resuelve las consultas del contexto.

**WorkspaceContextFacade** permite obtener información del solicitante y del aprobador desde Workspace, mientras que **BenefitsContextFacade** se utiliza cuando una solicitud requiere validar o actualizar saldos de beneficios, como días de vacaciones.

Los cambios relevantes del flujo generan eventos que son procesados por **Request Event Handlers** y **Benefits Event Handlers**. Asimismo, **FirebaseCloudMessagingNotificationService** se encarga de enviar notificaciones push a los dispositivos correspondientes.

#### 2.6.4.6. Bounded Context Software Architecture Code Level Diagrams

La Figura 58 presenta el Code Diagram del bounded context Request y detalla las clases, interfaces y relaciones utilizadas para implementar sus procesos.

##### 2.6.4.6.1. Bounded Context Domain Layer Class Diagrams

En esta sección se presenta el diagrama de clases UML correspondiente al Domain Layer del bounded context Request.

**Figura 58:** *Domain Layer Class Diagram del bounded context Request*

![Domain Layer Class Diagram del bounded context Request](assets/Chapter-2/domainlayerdiagram-request.png)

*Nota.* Modelo de dominio para solicitudes y reglas de aprobación. Elaboración propia.

Enlace de la figura: https://drive.google.com/file/d/1Lk0D9DUH0DdP33kduoc0NmlrtiwCWX8l/view?usp=sharing

El elemento central del dominio es **Request**, definido como **Aggregate Root**. Representa una solicitud realizada por un colaborador y contiene el solicitante, tipo de solicitud, periodo solicitado, campos dinámicos, archivos adjuntos, aprobador, estado actual, fecha de envío e historial de cambios.

El agregado administra operaciones como **approve()**, **reject()**, **returnForReview()**, **resubmit()** y **cancel()**, controlando las transiciones permitidas entre los diferentes estados del flujo.

**RequestType** representa la configuración de cada tipo de solicitud y define propiedades como nombre, descripción, obligatoriedad de adjuntos, forma de afectación de saldos y los campos adicionales que deben ser completados.

**RequestField** permite definir dinámicamente los datos requeridos para cada tipo de solicitud, mientras que **FieldValue** conserva los valores introducidos por el usuario. El tipo de dato permitido se restringe mediante **FieldDataType**.

**RequestPeriod** encapsula el intervalo temporal de la solicitud, soportando fechas y, cuando corresponda, rangos de horas.

**Approver** representa al responsable de resolver la solicitud y distingue mediante **ApproverType** entre **DIRECT_MANAGER** y **HR_STAFF**.

Finalmente, **RequestStatus** controla el ciclo de vida de la solicitud mediante los estados **IN_PROGRESS**, **UNDER_REVIEW**, **APPROVED**, **REJECTED** y **CANCELLED**.

##### 2.6.4.6.2. Bounded Context Database Design Diagram

En esta sección se presenta el Database Design Diagram correspondiente al bounded context Request.

**Figura 59:** *Database Design Diagram del bounded context Request*

![Database Design Diagram del bounded context Request](assets/Chapter-2/databasedesigndiagram-request.png)

*Nota.* Tablas y relaciones de persistencia del bounded context Request. Elaboración propia.

Enlace de la figura: https://drive.google.com/file/d/16NBJXgYZkB3oYzyT12GFBHEugMPOqqFa/view?usp=sharing

La tabla principal es **requests**, donde se almacena cada solicitud junto con el colaborador solicitante, el tipo de solicitud, periodo, aprobador, estado y fechas de creación y envío. Tanto **requester_id** como **approver_employee_id** funcionan como referencias lógicas hacia el bounded context Workspace.

La tabla **request_types** almacena la configuración de los tipos de solicitud disponibles, incluyendo si requieren adjuntos, si afectan algún saldo y si se encuentran activos.

**request_fields** define los campos configurables pertenecientes a cada tipo de solicitud, especificando su clave, etiqueta, tipo de dato, obligatoriedad y orden de presentación.

Los valores introducidos para esos campos se almacenan en **request_field_values**, utilizando una clave compuesta por **request_id** y **field_key**.

**request_attachments** conserva los metadatos de los archivos adjuntos asociados a una solicitud, incluyendo nombre, tipo de contenido, tamaño, ubicación de almacenamiento y fecha de carga.

Finalmente, **request_history** mantiene la trazabilidad de las transiciones de estado, registrando el estado anterior, el nuevo estado, el colaborador que realizó la acción, el comentario asociado y la fecha en que ocurrió.

### 2.6.5. Bounded Context: Benefits

Contexto de soporte que administra los incentivos corporativos y controla la acumulación, el uso y el saldo de los días de descanso vacacional. Modela el saldo como unagregado con historial de movimientos, de modo que toda variación quede explicada y sea reversible.

#### 2.6.5.1. Domain Layer

Sub-capa Model — Aggregates, Entities, Value Objects y Enumerations

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| AggregateRoot | VacationBalance | Saldo de vacaciones de un colaborador, con el historial de movimientos que lo explica.Garantiza que el saldo nunca quede negativo y que toda variación quede registrada | Atributos: id, employeeId, accruedDays, usedDays, movements :List<VacationMovement>, lastAccrualDate. Métodos: accrue(), use() , reverse(), adjust(), availableDays(), has Available(days) : boolean . Invariantes: el saldo disponible nunca es negativo, cada operación agrega un movimiento tipificado, y la reversión solo procede sobre un uso previamente registrado | Compuesto por VacationMovement .Referencia EmployeeId y RequestId del SharedKernel. |
| AggregateRoot | BenefitAssignment | Asignación de un beneficio a uncolaborador en un período, consus entregas. | Atributos: id, employeeId, benefitType , quantity, period : DateRange, status :AssignmentStatus, deliveries :List<BenefitDelivery>. Métodos: registerDelivery(), cancel() , isFullyDelivered(). Invariantes: no se duplica la asignación de un mismo tipo a un mismo colaborador en un mismo período, y una asignación cancelada no admite entregas | Compuesto por BenefitDelivery. Referencia BenefitType |
| Entity | BenefitType | Tipo de beneficio del catálogo de la organización, con su unidad de medida. | Atributos: id, name, description, unit :BenefitUnit, recurring, active. Métodos: activate(), desactivate() | Referenciada por BenefitAssignment |
| Entity | BenefitDelivery | Entrega concreta de un beneficio asignado, con su fecha y su constancia | Atributos: id, deliveredAt, quantity, remarks | Entidad interna de BenefitAssignment. Evita las omisiones de entrega declaradas como dolor en el Capítulo I. |
| Entity | VacationMovement | Movimiento que afecta el saldo de vacaciones, con su tipo, su cantidad y su origen. | Atributos: id, type : VacationMovementType, days, requestId : RequestId, occurredAt, remarks | Entidad interna de VacationBalance. Es la trazabilidad del saldo |
| Value Object | VacationDays | Cantidad de días de vacaciones,con su aritmética validada | value : int, \+ add(), \+ subtract(), \+isPositive() . Invariante: no admite valores negativos | Componente de VacationBalance y VacationMovement |
| Value Object | BenefitQuantity | Cantidad asignada de un beneficio, interpretada según la unidad del tipo. | value : BigDecimal , unit : BenefitUnit, \+isCompatibleWith(type) | Componente de BenefitAssignment . |
| Enumerations | BenefitUnit,AssignmentStatus,VacationMovementType | BenefitUnit : MONEY, DAYS,UNITS AssignmentStatus :ASSIGNED, DELIVERED,CANCELLED VacationMovementType :ACCRUAL, USAGE, REVERSAL,MANUAL_ADJUSTMENT | Valores enumerados | Tipan a los agregados y entidades del contexto. |

Sub-capa Model — Commands, Queries y Events

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| Command | CreateBenefitTypeCommand,DeactivateBenefitTypeCommand | Administran el catálogo de tipos de beneficio | Campos de cada operación | Restringidos al rol HR STAFF |
| Command | AssignBenefitCommand,RegisterBenefitDeliveryCommand,CancelBenefitAssignmentCommand | Administran la asignación y la entrega de beneficios. | employeeId, benefitTypeId, quantity, period, deliveredAt | Procesados por BenefitCommandServiceImpl |
| Command | AccrueVacationDaysCommand | Acredita los días generados en el período | employeeId, days, accrualDate | Emitido por la tarea programada de acumulación |
| Command | UseVacationDaysCommand | Descuenta días del saldo al aprobarse una solicitud. | employeeId , days , requestId | Emitido por RequestApprovedEventHandler |
| Command | ReverseVacationUsageCommand | Restituye días al cancelarse una solicitud ya aprobada. | employeeId , requestId | Emitido por RequestCancelledEventHandler |
| Command | AdjustVacationBalanceCommand | Ajuste manual del saldo,con motivo obligatorio | employeeId, days, remarks | Restringido al rol HR STAFF. Queda Registrado como MANUAL ADJUSTMENT |
| Query | GetVacationBalanceByEmployeeIdQuery | Saldo vigente de un colaborador. | employeeId | Alimenta la pantalla de saldo y la validación síncrona de Request |
| Query | GetVacationMovementsByEmployeeIdQuery | Historial de movimientos del saldo. | employeeId, fromDate, toDate | Permite al colaborador entender por qué su saldo cambió. |
| Query | GetBenefitAssignmentsByEmployeeIdQuery | Beneficios asignados a un colaborador | employeeId , year | Alimenta la pantalla Mis Beneficios |
| DomainEvent | VacationBalanceUpdated | Notifica la actualización del saldo. Corresponde al evento Saldo Actualizado Del canvas. | employeeId, availableDays, movementType, occurredOn | Consumido por los indicadores operativos |
| DomainEvent | BenefitAssigned | Notifica la asignación del beneficio.Corresponde al eventoBeneficio Asignado | assignmentId, employeeId, benefitTypeName, occurredOn | Consumido por el handler de notificaciones |
| DomainEvent | BenefitDelivered | Notifica la entrega efectiva de un beneficio | assignmentId, deliveredAt, occurredOn | Consumido por los indicadores operativos |

Sub-capa Services y Repositories

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| Interface | BenefitCommandService,VacationBalanceCommandService | Contratos de escritura sobre beneficios y saldos | handle() sobrecargado | Implementados en Application. |
| Interface | BenefitQueryService | Contrato de lectura sobre beneficios, saldos y movimientos. | handle() sobrecargado | Implementados en Application. |
| Interface | VacationBalanceRepository | Persistencia del agregado VacationBalance | findByEmployeeId() , existsByEmployeeId() | Implementado en Infrastructure. |
| Interface | BenefitAssignmentRepository,BenefitTypeRepository | Persistencia de las asignaciones y del catálogo. | findAllByEmployeeIdAndPeriod(), existsByEmployeeIdAndTypeAndPeriod(), findAllByActiveTrue() | Implementado en Infrastructure. |

#### 2.6.5.2. Interface Layer

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| Resource | CreateBenefitTypeResource,AssignBenefitResource, RegisterDeliveryResource,AdjustBalanceResource | Estructuras de entrada del contexto. | Campos de cada comando | Recibidos por los controladores. |
| Resource | VacationBalanceResource,VacationMovementResource,BenefitAssignmentResource,BenefitTypeResource | Respuestas con el saldo, sus movimientos, las asignaciones y el catálogo. | accruedDays , usedDays, availableDays, movements, benefitTypeName, status | Producidos por sus assemblers |
| Resource | VacationBalanceResourceFromEntityAssembler,BenefitAssignmentResourceFromEntityAssembler,AssignBenefitCommandFromResourceAssembler | Transforman entre recursos REST y objetos de dominio. | toResourceFromEntity(), toCommandFromResource() | Usados por los controladores |
| Controller | VacationBalancesController | Endpoints de consulta y ajuste del saldo de vacaciones. | GET /api/v1/vacation-balances/me, GET/api/v1/vacation-balances/me/movements, GET/api/v1/vacation-balances/{employeeId}, POST/api/v1/vacation-balances/{employeeId}/adjustments | Las rutas por identificador y elajuste quedan restringidos alrol HR STAFF |
| Controller | BenefitsController, BenefitTypesController | Endpoints de asignación,entrega y administración del catálogo. | POST /api/v1/benefits, GET/api/v1/benefits/me, POST/api/v1/benefits/{id}/deliveries, POST /api/v1/benefit-types, GET/api/v1/benefit-types | Restringidos según rol |
| Facade | BenefitsContextFacade | Fachada que expone a Request la verificación síncrona de saldo disponible. | hasAvailableVacationDays(employeeId,days) : boolean, fetchAvailableDays(employeeId) : int | Consumida por RequestCommandServiceImpl .Implementa la validación previa declarada en la invariante del agregado Request |

#### 2.6.5.3. Application Layer

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| CommandHandler | VacationBalanceCommandServiceImpl | Implementa laacumulación, el uso, lareversión y el ajuste manual, verificando que el saldo no quede negativo y registrando cada operación como movimiento tipificado | Depende de VacationBalanceRepository , WorkspaceContextFacade y el publicador de eventos | Implementa VacationBalanceCommandService |
| CommandHandler | BenefitCommandServiceImpl | Implementa la administración del catálogo, la asignación y la entrega, impidiendo duplicar la asignación de un tipo a un colaborador en un mismo período. | Depende de BenefitAssignmentRepository y BenefitTypeRepository | Implementa BenefitCommandService. |
| QueryHandler | BenefitQueryServiceImpl | Implementa las consultas de saldo, movimientos y beneficios asignados. | Depende de los repositorios del contexto | Implementa BenefitQueryService |
| EventHandler | RequestApprovedEventHandler | Reacciona a la aprobación de una solicitud que descuenta saldo,registrando el uso de días de forma automática e inmediata. Implementa la regla de negocio declarada en el Bounded Context Canvas. | on(event : RequestApproved) | Emite ReverseVacationUsageCommand |
| EventHandler | RequestCancelledEventHandler | Reacciona a la cancelación de una solicitud ya aprobada restituyendo los días. | on(event : RequestCancelled) | Emite ReverseVacationUsageCommand |
| EventHandler | EmployeeRegisteredEventHandler,EmployeeReinstatedEventHandler | Inicializan o reabren el saldo del colaborador y programan su acumulación según el tipo de contrato y la fecha de ingreso. | on() para cada evento | Escuchan los eventos de Workspace. |

#### 2.6.5.4. Infrastructure Layer

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| RepositoryImpl | JpaVacationBalanceRepository,JpaBenefitAssignmentRepository,JpaBenefitTypeRepository | Implementaciones con Spring DataJPA sobre las tablas vacation_balances, vacation_movements, benefit_assignments, benefit_deliveries y benefit_types. | Extienden JpaRepository y la interfaz del dominio | Persistencia del contexto. |
| Scheduler | VacationAccrualScheduler | Tarea programada que acredita de forma periódica los días generados por cada colaborador activo, según su fecha de ingreso y su tipo de contrato. | runMonthlyAccrual() anotado con @Scheduled | Emite AccrueVacationDaysCommand .Consulta WorkspaceContextFacade |
| DAO(móvil) | BenefitsDao | Copia local del saldo, sus movimientos recientes y los beneficios del colaborador. Es uno de los datos que la hipótesis del Capítulo I exige disponible sin conexión. | upsertBalance(), getBalance(), upsertBenefits(), getBenefits() | Room en Kotlin, Drift en Flutter |
| DataSource(móvil) | BenefitsRemoteDataSource | Cliente HTTP de los endpoints de saldo y beneficios. | fetchMyBalance(), fetchMyMovements(), fetchMyBenefits() | Consumido por BenefitsRepositoryImpl |
| Repository(móvil) | BenefitsRepositoryImpl | Coordina la fuente remota con la copia local y expone el saldo aunque el dispositivo esté sin conexión,indicando la fecha de la última sincronización. | observeBalance(), refresh(), getLastSyncAt() | Consumido por los ViewModels |
| ViewModel(móvil) | VacationBalanceViewModel,MyBenefitsViewModel | Gestionan las pantallas de saldo y de beneficios, incluida la indicación de datos sincronizados previamente cuando no hay conectividad. | load(), refresh() | Observados por sus pantallas. |

#### 2.6.5.5. Bounded Context Software Architecture Component Level Diagrams

La Figura 60 presenta el Component Diagram del bounded context Benefits y muestra la organización de sus componentes principales.

En esta sección se presenta el Component Diagram correspondiente al bounded context Benefits. El diagrama muestra los componentes responsables de la consulta, asignación y administración de beneficios, así como de la gestión del saldo vacacional.

**Figura 60:** *Component Diagram del bounded context Benefits*

![Component Diagram del bounded context Benefits](assets/Chapter-2/componentdiagram-benefits.png)

*Nota.* Componentes responsables de beneficios y saldos de vacaciones. Elaboración propia.

Enlace de la figura: https://drive.google.com/file/d/1FqwhOyFuLW2HtsZg15rZIalOnShbMzrB/view?usp=sharing

En la **Mobile App**, **Benefits UI** permite visualizar saldos de vacaciones, movimientos y beneficios asignados. **VacationBalanceViewModel** y **MyBenefitsViewModel** gestionan el estado mostrado al usuario y delegan el acceso a los datos en **BenefitsRepositoryImpl**.

**BenefitsRepositoryImpl** coordina la información obtenida mediante **BenefitsRemoteDataSource** con la copia local gestionada por **BenefitsDao**, permitiendo mantener disponibles los datos previamente sincronizados.

En el **API Backend**, **VacationBalancesController** y **BenefitsController** exponen los endpoints de consulta y gestión del contexto. Las consultas son procesadas por **BenefitQueryServiceImpl**, mientras que las operaciones que modifican saldos o asignaciones son gestionadas por **VacationBalanceCommandServiceImpl** y **BenefitCommandServiceImpl**.

**BenefitsContextFacade** expone capacidades relacionadas con la consulta de saldos hacia otros bounded contexts. En particular, Request puede utilizar esta fachada para validar la disponibilidad de días de vacaciones antes de continuar con una solicitud.

**VacationAccrualScheduler** ejecuta periódicamente el proceso de acumulación de vacaciones, mientras que **Benefits Event Handlers** reaccionan a eventos relevantes como solicitudes aprobadas o cambios en la situación laboral del colaborador.

#### 2.6.5.6. Bounded Context Software Architecture Code Level Diagrams

La Figura 61 presenta el Code Diagram del bounded context Benefits y detalla sus clases e interfaces de implementación.

##### 2.6.5.6.1. Bounded Context Domain Layer Class Diagrams

En esta sección se presenta el diagrama de clases UML correspondiente al Domain Layer del bounded context Benefits.

**Figura 61:** *Domain Layer Class Diagram del bounded context Benefits*

![Domain Layer Class Diagram del bounded context Benefits](assets/Chapter-2/domainlayerdiagram-benefits.png)

*Nota.* Modelo de dominio para beneficios y saldos vacacionales. Elaboración propia.

Enlace de la figura: https://drive.google.com/file/d/1FozKzdchcgiZcZdPwhldm1R0hLgv-YXg/view?usp=sharing

El dominio contiene dos Aggregate Roots principales: **BenefitAssignment** y **VacationBalance**.

**BenefitAssignment** representa la asignación de un beneficio a un colaborador o a un área determinada. Contiene el tipo de beneficio, el colaborador beneficiado, el área de origen, el periodo de validez, la cantidad asignada, su estado y, cuando corresponde, la información de entrega.

**BenefitType** representa el tipo de beneficio y define propiedades como nombre, descripción, unidad y si posee o no un saldo asociado. **BenefitDelivery** registra la entrega efectiva de un beneficio previamente asignado.

**VacationBalance** representa el saldo vacacional individual de un colaborador. Mantiene los días acumulados, usados y los movimientos que explican cada modificación del saldo.

Cada variación del saldo se representa mediante **VacationMovement**, el cual identifica el tipo de movimiento, cantidad de días, motivo, autor y, cuando corresponda, la solicitud que originó el cambio.

**VacationDays** encapsula la cantidad de días de vacaciones y permite operaciones de suma y resta controladas, mientras que **BenefitQuantity** representa la cantidad asignada de un beneficio.

##### 2.6.5.6.2. Bounded Context Database Design Diagram

En esta sección se presenta el Database Design Diagram correspondiente al bounded context Benefits.

**Figura 62:** *Database Design Diagram del bounded context Benefits*

![Database Design Diagram del bounded context Benefits](assets/Chapter-2/databasedesigndiagram-benefits.png)

*Nota.* Tablas y relaciones de persistencia del bounded context Benefits. Elaboración propia.

Enlace de la figura: https://drive.google.com/file/d/1ota4FWcYZmuB1wyYk0KBeMJAbUyxHYiB/view?usp=sharing

La tabla **benefit_types** almacena la definición de los tipos de beneficio disponibles, incluyendo su nombre, descripción, unidad, estado y si manejan saldo.

**benefit_assignments** registra la asignación concreta de un beneficio, relacionándolo con el tipo de beneficio, el colaborador y, cuando corresponde, el área de origen. También almacena el periodo de validez, la cantidad asignada y el estado de la asignación.

**benefit_deliveries** registra la entrega efectiva de un beneficio asociado a una asignación determinada, incluyendo la fecha, el colaborador que registró la entrega y observaciones adicionales.

La tabla **vacation_balances** mantiene un único saldo por colaborador y almacena los días acumulados y utilizados. **employee_id** funciona como referencia lógica hacia Workspace.

Finalmente, **vacation_movements** registra cada modificación del saldo vacacional, identificando el tipo de movimiento, cantidad de días, motivo, autor y, cuando corresponde, la solicitud de Request que originó la operación.

### 2.6.6. Bounded Context: Payroll

Contexto de soporte que actúa como repositorio centralizado y seguro de las boletas de pago. Es de consulta y no de cálculo: la boleta la emite el sistema de planilla de la organización y Flowboard la pública y controla el estado de su depósito. El sueldo de referencia por puesto vive en Workspace, no aquí.

#### 2.6.6.1. Domain Layer

Sub-capa Model — Aggregates, Entities, Value Objects y Enumerations

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| AggregateRoot | Payslip | Boleta de pago de un colaborador en un período,con su archivo, su estado de publicación y su estado de depósito. Custodiar la regla de seguridad a nivel de fila. | Atributos: id, employeeId , payrollPeriod ,file :FileReference , issueDate, netAmount : Money, publicationStatus, publishedAt, payment : PaymentDetails .Métodos: publish(), replaceFile(), markAsPaid(), markAsObserved(), isVisibleTo(employeeId) Invariantes:nada se calcula, la boleta la emite el sistema de planilla de la organización; una boleta por colaborador y período, con reemplazo explícito en lugar de duplicado; toda boleta nueva iniciaUNDER_REVIEW y PENDING; solo las boletas PUBLISHED son visibles y solo para su propio colaborador; y el archivo debe ser PDF dentro del tamaño configurado | Referencia PayrollPeriod, EmployeeId, Money y FileReference |
| Entity | PayrollPeriod | Período de planilla al que corresponden las boletas, consu ventana de vigencia | Atributos: id, period : PayPeriod, openedAt, closedAt. Métodos: close(), isOpen() | Referenciada por Payslip |
| Value Object | PayPeriod | Identificación del período, por año y mes | year, month, \+toDisplayString(),+ isBefore() | Componente de PayrollPeriod |
| Value Object | PaymentDetails | Estado y datos del depósito de haberes. | status : PaymentStatus, paidOn, observationReason, \+isSettled() | Componente de Payslip. Permite al área identificar los pagos pendientes sin revisar el sistema contable |
| Enumerations | PaymentStatus,PublicationStatus | PaymentStatus: PENDING,PAID, OBSERVED PublicationStatus :UNDER_REVIEW, PUBLISHED | Valores enumerados | Tipan al agregado |

Sub-capa Model — Commands, Queries y Events

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| Command | OpenPayrollPeriodCommand,ClosePayrollPeriodCommand | Abren y cierran el período de planilla | year, month | Restringidos al rol HR STAFF. |
| Command | UploadPayslipCommand | Carga la boleta emitida por el sistema de planilla | employeeId, payrollPeriodId, file, issueDate, netAmount | Rechazado si ya existe una boleta para ese colaborador y período. |
| Command | ReplacePayslipFileCommand | Reemplaza el archivo de una boleta ya cargada | payslipId, file, issueDate, netAmount | Deja constancia del reemplazo |
| Command | PublishPayslipCommand | Publica la boleta y la hace visible para su colaborador | payslipId | Desencadena PayslipPublished. |
| Command | MarkPaymentAsPaidCommand,MarkPaymentAsObservedCommand | Actualizan el estado del depósito | payslipId, paidOn o reason | Desencadenan los eventos de pago |
| Query | GetPayslipsByEmployeeIdQuery | Boletas publicadas de un colaborador, por período | employeeId, year | Alimenta la pantalla Mis Boletas |
| Query | GetPayslipDownloadUrlQuery | Resuelve el enlace temporal de descarga de una boleta | payslipId, requesterId | Verifica la titularidad antes de resolver |
| Query | GetPendingPaymentsByPeriodQuery | Boletas con depósito pendiente observado de un período. | payrollPeriodId | Alimenta los indicadores del área |
| DomainEvent | PayslipPublished | Notifica la publicación de una boleta. Corresponde al evento Boleta Cargada del canvas | payslipId, employeeId, period, occurredOn | Consumido por el handler de notificaciones |
| DomainEvent | PaymentMarkedAsPaid, PaymentObserved | Notifican el cambio de estado del depósito. Corresponden al evento Estado Actualizado | payslipId, paidOn o reason, occurredOn | Consumidos por los indicadores operativos |
| DomainEvent | PayslipDownloaded | Deja registro de auditoría del acceso a información remunerativa.Corresponde al evento Boleta Descargada. | payslipId, employeeId, occurredOn | Sostiene la trazabilidad que exige la Ley N.° 29733. |

Sub-capa Services y Repositories

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| Interface | PayrollCommandService,PayrollQueryService | Contratos de escritura y lectura del contexto | handle() sobrecargado | Implementados en Application. |
| Interface | PayslipRepository,PayrollPeriodRepository | Persistencia del agregado ydel período | findAllByEmployeeIdAndPublicationStatus() , existsByEmployeeIdAndPayrollPeriodId() , findAllByPaymentStatus() , findByPeriod() | Implementados en Infrastructure. |
| Interface | PayslipFileStorageService | Contrato para almacenar el archivo y emitir enlaces temporales de descarga | store(), generateTemporaryDownloadUrl(ref, ttlMinutes), delete() | Implementados en Infrastructure. |

#### 2.6.6.2. Interface Layer

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| Resource | UploadPayslipResource, MarkPaymentResource,OpenPeriodResource | Estructuras de entrada del contexto. La carga de la boleta se recibe como multipart/form-data | Campos de cada comando | Recibidos por los controladores. |
| Resource | PayslipResource, PayrollPeriodResource | Respuestas con los metadatos de la boleta del período. La Respuesta no incluye el archivo, sino un enlace temporal. | id, period, issueDate, netAmount, publicationStatus, paymentStatus, downloadUrl | Producidos por sus assemblers |
| Assembler | PayslipResourceFromEntityAssembler,UploadPayslipCommandFromResourceAssembler | Transforman entre recursos REST y objetos de dominio. | toResourceFromEntity() , toCommandFromResource() | Usados por los controladores. |
| Controller | PayslipsController | Endpoints de carga,publicación, consulta y descarga de boletas, y de actualización del estado de pago. | POST /api/v1/payslips, PUT/api/v1/payslips/{id}/file, POST/api/v1/payslips/{id}/publish, GET/api/v1/payslips/me, GET/api/v1/payslips/{id}/download-url, PATCH /api/v1/payslips/{id}/payment | Verifica en cada lectura que el solicitante sea el titular o tenga rol HR STAFF |
| Controller | PayrollPeriodsController | Endpoints de apertura,cierre y consulta de períodos. | POST /api/v1/payroll-periods, POST/api/v1/payroll-periods/{id}/close, GET/api/v1/payroll-periods | Restringido al rol HR STAFF |

#### 2.6.6.3. Application Layer

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| CommandHandler | PayrollCommandServiceImpl | Implementa la apertura y cierre de períodos, la carga, el reemplazo y la publicación de boletas, y la actualización del estado de depósito. Valida el tipo y el tamaño del archivo e impide la duplicación por colaborador y período | Depende de PayslipRepository, PayrollPeriodRepository, PayslipFileStorageService y el publicador de eventos | Implementa PayrollCommandService |
| QueryHandler | PayrollQueryServiceImpl | Implementa las consultas aplicando en cada resolución la verificación de titularidad y de estado de publicación.Pública PayslipDownloaded al emitir un enlace de descarga. | Depende de PayslipRepository y PayslipFileStorageService | Implementa PayrollQueryService |

#### 2.6.6.4. Infrastructure Layer

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| RepositoryImpl | JpaPayslipRepository,JpaPayrollPeriodRepository | Implementaciones con Spring DataJPA sobre las tablas payslips y payroll_periods. | Extienden JpaRepository y la interfaz del dominio | Persistencia del contexto |
| ServiceImpl | ObjectStoragePayslipFileService | Implementación de PayslipFileStorageService . Guarda el archivo fuera de la base de datos y emite enlaces firmados de vigencia limitada, de modo que la boleta no quede expuesta en una URL pública permanente. | store(), generateTemporaryDownloadUrl(), delete() | Implementa la interfaz del dominio. |
| DAO(móvil) | PayslipDao | Copia local de los metadatos de las boletas, sin los archivos, para que el colaborador vea su listado y el estado de cada depósito sin conexión. | upsertAll() , getPayslips(year) | El archivo se descarga bajo demanda y solo con conectividad |
| DataSource(móvil) | PayrollRemoteDataSource | Cliente HTTP de los endpoints de boletas. | fetchMyPayslips(), requestDownloadUrl() | Consumido por PayrollRepositoryImpl |
| ViewModel(móvil) | MyPayslipsViewModel | Gestiona la pantalla de boletas. Antes De exponer el listado o de abrir un documento invoca BiometricAuthenticator del contexto IAM, conforme al control que exige una nueva autenticación antes de mostrar información altamente sensible. | Depende de BiometricAuthenticator. Métodos: requestAccess(), load(), openPayslip(id) | Observado por MyPayslipsScreen. Es donde el componente de aprendizaje autónomo cumple su función de negocio. |

#### 2.6.6.5. Bounded Context Software Architecture Component Level Diagrams

La Figura 63 presenta el Component Diagram del bounded context Payroll y muestra la interacción entre sus componentes.

En esta sección se presenta el Component Diagram correspondiente al bounded context Payroll.

**Figura 63:** *Component Diagram del bounded context Payroll*

![Component Diagram del bounded context Payroll](assets/Chapter-2/componentdiagram-payroll.png)

*Nota.* Componentes responsables de boletas y estados de pago. Elaboración propia.

Enlace de la figura: https://drive.google.com/file/d/1bVXUmi_qM8hRHICWA4V5EpjW11_sGIr0/view?usp=sharing

En la **Mobile App**, los componentes del contexto deben permitir al colaborador consultar sus boletas y visualizar la información asociada a cada periodo de pago. La capa de presentación delega la recuperación de datos en el repositorio correspondiente, que coordina el acceso remoto al API Backend y, cuando aplique, la copia local de información previamente sincronizada.

En el **API Backend**, los controladores del contexto exponen las operaciones relacionadas con periodos y boletas. Las operaciones de consulta recuperan la información persistida, mientras que las operaciones de administración permiten registrar, reemplazar o publicar las boletas correspondientes.

El contexto se integra con Workspace para identificar al colaborador propietario de cada boleta y con el almacenamiento de archivos para conservar el documento asociado. Esta separación mantiene a Payroll enfocado en la publicación y consulta de información, sin asumir responsabilidades de cálculo salarial.

#### 2.6.6.6. Bounded Context Software Architecture Code Level Diagrams

La Figura 64 presenta el Code Diagram del bounded context Payroll y detalla las clases e interfaces que soportan sus operaciones.

##### 2.6.6.6.1. Bounded Context Domain Layer Class Diagrams

En esta sección se presenta el diagrama de clases UML correspondiente al Domain Layer del bounded context Payroll.

**Figura 64:** *Domain Layer Class Diagram del bounded context Payroll*

![Domain Layer Class Diagram del bounded context Payroll](assets/Chapter-2/domainlayerdiagram-payroll.png)

*Nota.* Modelo de dominio para periodos, boletas y pagos. Elaboración propia.

Enlace de la figura: https://drive.google.com/file/d/1q9KABHKNucaI5ybmjg2eHFTvobhnK1Rc/view?usp=sharing

El elemento central del dominio es **Payslip**, definido como **Aggregate Root**. Representa una boleta de pago perteneciente a un colaborador para un periodo determinado e incluye la referencia al archivo, fecha de emisión, monto neto, estado de publicación y detalles del pago.

El agregado permite operaciones como **publish()**, **replaceFile()**, **markAsPaid()** y **markAsObserved()**, que controlan los cambios permitidos sobre la boleta.

**PayrollPeriod** representa el periodo de nómina al que pertenece una boleta y utiliza el Value Object **PayPeriod** para identificar el año y mes correspondiente. El modelo establece que debe existir un único **PayrollPeriod** por periodo.

**PaymentDetails** encapsula el estado del pago, la fecha efectiva y, cuando corresponde, el motivo de observación. La enumeración **PaymentStatus** restringe los posibles estados a **PENDING**, **PAID** y **OBSERVED**.

Por otro lado, **PublicationStatus** distingue entre boletas **UNDER_REVIEW** y **PUBLISHED**, permitiendo controlar qué documentos pueden ser visualizados por el colaborador.

El agregado también utiliza objetos compartidos como **EmployeeId**, **Money** y **FileReference**. Entre sus principales reglas se establece que existe una sola boleta por colaborador y periodo, que únicamente las boletas publicadas pueden ser consultadas por el colaborador y que Payroll registra el monto y estado del pago sin realizar cálculos salariales.

##### 2.6.6.6.2. Bounded Context Database Design Diagram

En esta sección se presenta el Database Design Diagram correspondiente al bounded context Payroll.

**Figura 65:** *Database Design Diagram del bounded context Payroll*

![Database Design Diagram del bounded context Payroll](assets/Chapter-2/databasedesigndiagram-payroll.png)

*Nota.* Tablas y relaciones de persistencia del bounded context Payroll. Elaboración propia.

Enlace de la figura: https://drive.google.com/file/d/1gexNLUMXLYZlXSQ3wS2YsN5HE5MdtA_d/view?usp=sharing

La tabla **payroll_periods** almacena los periodos de pago administrados por el contexto, identificados mediante el año, mes y fecha programada de pago.

La tabla principal **payslips** almacena cada boleta asociada a un colaborador y a un periodo determinado. Incluye el nombre y ubicación del archivo, tipo de contenido, tamaño, fecha de emisión, monto neto, moneda y estado de publicación.

**employee_id** funciona como una referencia lógica hacia el bounded context Workspace, mientras que **payroll_period_id** constituye la relación interna con **payroll_periods**.

La tabla también conserva información relacionada con el pago mediante **payment_status**, **paid_on** y **observation_reason**. De esta forma, Payroll puede representar si una boleta se encuentra pendiente, pagada u observada sin asumir responsabilidades de cálculo de remuneraciones.

El diseño mantiene separado el **periodo de nómina** de la **boleta individual**, permitiendo que múltiples colaboradores posean una boleta correspondiente al mismo periodo y conservando la independencia del contexto respecto de Workspace.

### 2.6.7. Bounded Context: Wellbeing

Contexto de soporte enfocado en el clima laboral físico. Registra las lecturas ambientales de los espacios de trabajo captadas por dispositivos y las traduce en un indicador de salud ocupacional según umbrales configurables. Flowboard no provee ni comercializa sensores: administra su inventario y consume las lecturas que estos reporten, y en esta versión dichas lecturas se generan como datos de prueba.

#### 2.6.7.1. Domain Layer

Sub-capa Model — Aggregates, Entities, Value Objects y Enumerations

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| AggregateRoot | Office | Espacio de trabajo de la organización. Agrupa sus dispositivos, sus lecturas y sus umbrales, y determina el indicador de habitabilidad vigente. | Atributos: id, name, location : OfficeLocation , areaId : AreaId, devices, thresholds, currentIndicator :  HealthIndicator . Métodos: linkDevice(), unlinkDevice(), configureThreshold(), registerReading(), evaluateIndicator(). Invariantes: nombre único, un dispositivo solo puede estar vinculado a una oficina a la vez, y no se aceptan lecturas de un tipo sin umbral configurado | Compuesto por Device , EnvironmentalReading y MetricThreshold . Referencia AreaId del Shared Kernel. |
| Entity | Device | Dispositivo de captación instalado en una oficina, con su código, su estado y las métricas que soporta. | Atributos: id, code : DeviceCode , model , status :DeviceStatus, supportedMetrics : List<MetricType>, linkedAt . Métodos: link(), unlink(), deactivate(), supports(metric) | Entidad interna de Office.Tipada por DeviceStatus |
| Entity | EnvironmentalReading | Lectura de una métrica física en un instante, con su clasificación frente al umbral vigente. | Atributos: id, deviceId, metricType, value :MetricValue, capturedAt, indicator :HealthIndicator. Método: classifyAgainst(threshold) | Entidad interna de Office |
| Entity | MetricThreshold | Configuración de los rangos de una métrica para una oficina. | Atributos: id, metricType, ranges :List<ThresholdRange>. Método: classify(value): HealthIndicater | Entidad interna de Office |
| Value Object | OfficeLocation | Ubicación del espacio de trabajo. | address, floor, reference | Componente de Office |
| Value Object | DeviceCode | Código único del dispositivo dentro del inventario. | value, \+ isValid() | Componente de Device |
| Value Object | MetricValue | Magnitud de la lectura con su unidad de medida. | magnitude: BigDecimal, unit, \+isWithin(range) | Componente de EnvironmentalReading |
| Value Object | ThresholdRange | Rango de una métrica asociado a un nivel del indicador. | minValue, maxValue, indicator :HealthIndicator, \+contains(value) | Componente de MetricThreshold |
| Enumerations | MetricType,HealthIndicator,DeviceStatus | MetricType : TEMPERATURE,ILLUMINATION,AIR_QUALITY. HealthIndicator :OPTIMAL, ACCEPTABLE,POOR, HAZARDOUS. DeviceStatus :IN_INVENTORY, LINKED,INACTIVE | Valores enumerados | Tipan al agregado y a sus entidades |

Sub-capa Model — Commands, Queries y Events

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| Command | RegisterOfficeCommand | Da de alta una oficina y la asocia a un área organizativa | name , location , areaId | Procesado por WellbeingCommandServiceImpl |
| Command | RegisterDeviceCommand,LinkDeviceToOfficeCommand,UnlinkDeviceCommand | Administrar el inventario de dispositivos y su vinculación a oficinas. | code, model, supportedMetrics, officeId | Restringidos al rol HR_STAFF |
| Command | ConfigureMetricThresholdCommand | Define los rangos de una métrica para una oficina.Corresponde al mensaje Configurar Umbrales de Alerta del canvas | officeId , metricType , ranges | Restringidos al rol HR_STAFF |
| Command | CaptureEnvironmentalReadingCommand | Registra una lectura reportada por un dispositivo.Corresponde al mensaje Capturar Lectura Ambiental | deviceCode , metricType , magnitude , unit , capturedAt | Procesado por WellbeingCommandServiceImpl , que la clasifica y recalcula el indicador |
| Query | GetOfficesQuery | Oficinas de la organización con su indicador vigente | areaId | Alimenta la vista general de sedes |
| Query | GetReadingsByOfficeIdQuery | Lecturas de una oficina en un rango de tiempo. | officeId, metricType, from, to | Alimenta la vista de monitoreo |
| Query | GetHealthIndicatorByOfficeIdQuery | Indicador vigente de una oficina. | officeId | Alimenta los indicadores operativos |
| Query | GetDeviceInventoryQuery | Inventario de dispositivos consu estado y su oficina | status | Restringida al rol HR STAFF |
| DomainEvent | ReadingCaptured | Notifica el registro de una lectura. Corresponde al evento Lectura Capturada del canvas. | officeId, deviceId, metricType, magnitude, occurredOn | Consumido por el proceso de clasificación. |
| DomainEvent | IndicatorClassified | Notifica la actualización del indicador de una oficina.Corresponde al evento Indicador Clasificado. | officeId , indicator , occurredOn | Consumido por los indicadores operativos |
| DomainEvent | HazardousConditionDetected | Notifica que una lectura alcanzó el nivel HAZARDOUS.Implementa la regla que exige emitir una alerta inmediata.Corresponde al evento Alerta Ambiental Emitida | officeId, readingId, metricType, magnitude, occurredOn | Consumido por EnvironmentalAlertEventHandler |

Sub-capa Services y Repositories

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| Interface | WellbeingCommandService,WellbeingQueryService | Contratos de escritura y lectura del contexto | handle() sobrecargado | Implementados en Application. |
| Interface | OfficeRepository | Persistencia del agregado Office Persistencia de las lecturas | findByAreaId() , existsByName(), findByDeviceCode() | Implementado en Infrastructure |
| Interface | EnvironmentalReadingRepository | Persistencia de las lecturas | findAllByOfficeIdAndCapturedAtBetween(), findLatestByOfficeIdAndMetricType() | Implementado en Infrastructure |

#### 2.6.7.2. Interface Layer

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| Resource | RegisterOfficeResource, RegisterDeviceResource,ConfigureThresholdResource, CaptureReadingResource | Estructuras de entrada del contexto. | Campos de cada comando | Recibidos por los controladores |
| Resource | OfficeResource, DeviceResource,EnvironmentalReadingResource,HealthIndicatorResource | Respuestas con las oficinas, su inventario, sus lecturas y su indicador. | name, location , areaName, currentIndicator, metricType, magnitude, capturedAt | Producidos por sus assemblers |
| Assembler | OfficeResourceFromEntityAssembler,EnvironmentalReadingResourceFromEntityAssembler,CaptureReadingCommandFromResourceAssembler | Transforman entre recursos REST y objetos de dominio. | toResourceFromEntity() , toCommandFromResource() | Usados por los controladores. |
| Controller | OfficesController | Endpoints de alta de oficinas,configuración de umbrales y consulta de indicadores | POST /api/v1/offices, GET /api/v1/offices, PUT /api/v1/offices/{id}/thresholds, GET/api/v1/offices/{id}/indicator | Restringido al rol HR STAFF,salvo la consulta del indicador |
| Controller | DevicesController | Endpoints de administración del inventario de dispositivos. | POST /api/v1/devices,GET /api/v1/devices ,POST /api/v1/offices/{id}/devices ,DELETE/api/v1/offices/{id}/devices/{deviceId} | Restringido al rol HR STAFF. |
| Controller | EnvironmentalReadingsController | Punto de ingreso de las lecturas y su consulta histórica. | POST /api/v1/offices/{officeId}/readings, GET /api/v1/offices/{officeId}/readings | El endpoint de ingreso se protege con una credencial de servicio, no con el token de usuario. |

#### 2.6.7.3. Application Layer

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| CommandHandler | WellbeingCommandServiceImpl | Implementa el alta de oficinas, el inventario y vinculación de dispositivos, la configuración de umbrales y el registro de lecturas.Al registrar una lectura la clasifica contra el umbral vigente, recalcula el indicador de la oficina y, si alcanza el nivel HAZARDOUS,pública la alerta. | Depende de OfficeRepository , EnvironmentalReadingRepository y el publicador de eventos | Implementa WellbeingCommandService |
| QueryHandler | WellbeingQueryServiceImpl | Implementa las consultas de oficinas, lecturas, indicadores e inventario. | Depende de los repositorios del contexto | Implementa WellbeingQueryService |
| EventHandler | EnvironmentalAlertEventHandler | Reacciona a una condición peligrosa enviando una notificación inmediata a las cuentas con rol HR STAFF, que son quienes asumen la responsabilidad de seguridad y salud ocupacional en el alcance del proyecto. | on(event :HazardousConditionDetected) | Usa NotificationService del contexto Request |
| EventHandler | AreaCreatedEventHandler | Habilita el registro de oficinas asociadas a un área recién creada | on(event : AreaCreated) | Escucha el evento de Workspace. |

#### 2.6.7.4. Infrastructure Layer

| Tipo | Nombre | Descripción y responsabilidad | Miembros principales | Relación con otros elementos |
| :---- | :---- | :---- | :---- | :---- |
| RepositoryImpl | JpaOfficeRepository,JpaEnvironmentalReadingRepository | Implementaciones con SpringData JPA sobre las tablas offices, devices, device_supported_metrics, metric_thresholds, threshold_ranges y environmental_readings. | Extienden JpaRepository y la interfaz del dominio | Persistencia del contexto |
| Adapter | SensorReadingIngestionAdapter | Punto de entrada de las lecturas provenientes de los dispositivos. Traduce el formato del proveedor al comando de dominio y valida la credencial de servicio del emisor. | ingest(payload), validateServiceCredential() | Emite CaptureEnvironmentalReadingComman |
| Seeder | EnvironmentalReadingSeeder | Generador de lecturas de prueba que alimenta el contexto mientras la organización no disponga de dispositivos instalados. Está declarado de forma explícita en el alcance del proyecto. | seedReadingsForOffice(officeId,days) | Activo solo en los perfiles de desarrollo y de demostración |
| DAO(móvil) | WellbeingDao | Copia local del indicador vigente de cada oficina | upsertIndicators(), getIndicators() | Room en Kotlin, Drift en Flutter |
| DataSource(móvil) | WellbeingRemoteDataSource | Cliente HTTP de los endpoints de oficinas e indicadores | fetchOffices(), fetchIndicator(), fetchReadings() | Consumido por WellbeingRepositoryImpl |
| ViewModel(móvil) | WellbeingDashboardViewModel | Gestiona la vista de monitoreo ambiental. En la aplicación móvil este contexto es de solo lectura: el inventario de dispositivos y la configuración de umbrales se administran desde la experiencia de administración. | load() , selectOffice() , refresh() | Observado por WellbeingDashboardScreen |

#### 2.6.7.5. Bounded Context Software Architecture Component Level Diagrams

La Figura 66 presenta el Component Diagram del bounded context Wellbeing y muestra la organización de sus componentes principales.

En esta sección se presenta el Component Diagram correspondiente al bounded context Wellbeing. El diagrama muestra los componentes encargados de registrar oficinas y dispositivos, recibir lecturas ambientales, clasificarlas y exponer indicadores para su consulta desde la aplicación móvil.

**Figura 66:** *Component Diagram del bounded context Wellbeing*

![Component Diagram del bounded context Wellbeing](assets/Chapter-2/componentdiagram-wellbeing.png)

*Nota.* Componentes responsables del monitoreo ambiental y sus indicadores. Elaboración propia.

Enlace de la figura: https://drive.google.com/file/d/12vyMi-MQLcCmbG9bNR7d726iB0cFdjfL/view?usp=sharing

En la **Mobile App**, **Wellbeing UI** muestra al usuario los indicadores ambientales correspondientes a las sedes registradas. **WellbeingDashboardViewModel** administra el estado de esta información y delega su recuperación en **WellbeingRepositoryImpl**.

**WellbeingRepositoryImpl** coordina los datos obtenidos desde **WellbeingRemoteDataSource** con la copia local administrada por **WellbeingDao**, permitiendo mantener disponible la información ambiental recientemente sincronizada.

En el API Backend, **OfficesController**, **DevicesController** y **EnvironmentalReadingsController** exponen los endpoints relacionados con oficinas, inventario de dispositivos, configuración de umbrales y lecturas ambientales.

Las operaciones de consulta son procesadas por **WellbeingQueryServiceImpl**, mientras que **WellbeingCommandServiceImpl** administra el registro y configuración de oficinas y dispositivos, además de procesar las lecturas recibidas.

**SensorReadingIngestionAdapter** recibe las lecturas provenientes del **Sistema de Sensores Ambientales** y las envía al servicio de aplicación para su registro y clasificación. El modelo de dominio **Office** concentra la configuración de la oficina, sus dispositivos y las lecturas ambientales asociadas.

Finalmente, **Wellbeing Event Handlers** procesa eventos relevantes del contexto. Cuando se detecta una condición clasificada como peligrosa, **FirebaseCloudMessagingNotificationService** permite enviar una notificación al personal correspondiente.

#### 2.6.7.6. Bounded Context Software Architecture Code Level Diagrams

La Figura 67 presenta el Code Diagram del bounded context Wellbeing y detalla sus clases e interfaces de implementación.

##### 2.6.7.6.1. Bounded Context Domain Layer Class Diagrams

En esta sección se presenta el diagrama de clases UML correspondiente al Domain Layer del bounded context Wellbeing.

**Figura 67:** *Domain Layer Class Diagram del bounded context Wellbeing*

![Domain Layer Class Diagram del bounded context Wellbeing](assets/Chapter-2/domainlayerdiagram-wellbeing.png)

*Nota.* Modelo de dominio para espacios, métricas y umbrales ambientales. Elaboración propia.

Enlace de la figura: https://drive.google.com/file/d/1kuUnHmtumps9wziuJqwDGgZSF1mPYcqF/view?usp=sharing

El elemento central del dominio es **Office**, definido como **Aggregate Root**. Representa una sede física registrada en Flowboard y mantiene su nombre, ubicación, estado y los dispositivos asociados a ella.

**Device** representa cada dispositivo capaz de generar lecturas ambientales. Cada dispositivo posee un código, un estado y un conjunto de métricas soportadas. La enumeración **DeviceStatus** permite clasificarlo como **IN_INVENTORY**, **LINKED** o **INACTIVE**.

**EnvironmentalReading** representa una lectura obtenida desde un dispositivo y contiene la oficina, dispositivo, valor medido, fecha de captura y clasificación ambiental resultante.

Las métricas ambientales se representan mediante **MetricValue**, que combina un **MetricType** con su correspondiente valor. **MetricType** restringe las métricas admitidas a **TEMPERATURE**, **ILLUMINATION** y **AIR_QUALITY**.

**MetricThreshold** define los criterios utilizados para clasificar cada lectura. Para ello utiliza diferentes **ThresholdRange**, cada uno asociado a un **HealthIndicator**. Los indicadores posibles son **OPTIMAL**, **ACCEPTABLE**, **POOR** y **HAZARDOUS**.

##### 2.6.7.6.2. Bounded Context Database Design Diagram

En esta sección se presenta el Database Design Diagram correspondiente al bounded context Wellbeing.

**Figura 68:** *Database Design Diagram del bounded context Wellbeing*

![Database Design Diagram del bounded context Wellbeing](assets/Chapter-2/databasedesingdiagram-wellbeing.png)

*Nota.* Tablas y relaciones de persistencia del bounded context Wellbeing. Elaboración propia.

Enlace de la figura: https://drive.google.com/file/d/1beMKRbzfaEdriqcP_b3e9esvD33PUfBY/view?usp=sharing

La tabla **offices** almacena las sedes registradas en el sistema, incluyendo su nombre, edificio, piso, referencia de ubicación y estado.

La tabla **devices** registra los dispositivos vinculados a cada oficina. Cada dispositivo posee un código único, una referencia hacia la oficina correspondiente y un estado operativo.

**device_supported_metrics** permite registrar las métricas que cada dispositivo es capaz de medir. Su clave compuesta por **device_id** y **metric_type** evita duplicar una misma capacidad para un dispositivo.

La tabla **environmental_readings** almacena las lecturas ambientales generadas por los dispositivos, incluyendo oficina, dispositivo, tipo de métrica, valor medido, clasificación ambiental y fecha de registro.

Por otro lado, **metric_thresholds** define los umbrales configurados para cada tipo de métrica, mientras que **threshold_ranges** almacena los rangos específicos asociados a cada indicador de salud ambiental.

El diseño permite separar claramente la configuración de oficinas y dispositivos, las reglas de clasificación ambiental y las lecturas registradas, manteniendo la trazabilidad de cada medición desde su dispositivo de origen hasta el indicador resultante.

<div style="page-break-after: always;"></div>

# Capítulo III: Solution UI/UX Design

## 3.1. Product design

En este capítulo se traducen las decisiones de dominio del Capítulo II en una propuesta concreta de interfaz e interacción para los tres productos que conforman el alcance: el Landing Page, la aplicación móvil nativa en Kotlin y la aplicación móvil cross-platform en Flutter. El orden de las secciones refleja el orden en que se tomaron las decisiones. Primero se fija el sistema de diseño, porque es lo que da coherencia visual a los tres productos. Después se define cómo se organiza y se etiqueta el contenido, porque esa estructura condiciona qué pantallas existen. Recién entonces se presentan los wireframes, los wireflows, los mock-ups, los user flows y el prototipo navegable.

Dos restricciones del proyecto atraviesan todo el capítulo. La primera es que el segmento de colaboradores generales accede desde un teléfono Android de gama media o de entrada, con conectividad intermitente, lo que obliga a que cada pantalla resuelva una tarea completa sin depender de la red para mostrar lo que ya se sincronizó. La segunda es la Ley N.° 29733 de Protección de Datos Personales, que exige que cada colaborador acceda únicamente a su propia información laboral, y que en la interfaz se materializa en una separación estricta entre la experiencia de administración y la de autogestión.

### 3.1.1. Style Guidelines

El sistema de diseño de Flowboard se apoya en Material Design 3 y se implementa de forma nativa en cada producto: con los componentes de Material 3 de Jetpack Compose en la aplicación nativa, con los widgets de Material de Flutter en la aplicación cross-platform y con HTML y CSS propios en el Landing Page. La decisión de partir de un design system existente responde a una restricción del segmento objetivo: los usuarios ya conocen los patrones de Android, de modo que reutilizar sus componentes reduce el costo de aprendizaje y evita que el equipo invierta esfuerzo en reinventar comportamientos que el sistema operativo ya resuelve.

#### 3.1.1.1. General Style Guidelines

**Branding**

La identidad visual de Flowboard se construye sobre el mismo principio que guía al producto: la información laboral debe ser clara y estar disponible sin intermediarios. La marca evita cualquier recurso decorativo que compita con los datos que la plataforma expone.

- **Logotipo:** combina un isotipo y el nombre de la marca en tipografía Inter Bold. El isotipo representa un tablero de flujo formado por tres bloques desplazados que sugieren el paso de una solicitud entre estados, y funciona de forma autónoma cuando el espacio disponible es reducido, como en el icono de la aplicación o en la barra superior.

- **Versiones:** se definen tres. La principal en Primary (#39608F) sobre fondo claro, la inversa en blanco (#FFFFFF) sobre fondo Primary o Dark Primary, y la monocromática en Primary Text (#191C20) para documentos impresos y exportaciones en escala de grises.

- **Área de resguardo:** alrededor del logotipo se reserva un margen libre equivalente a la altura de la letra F del logotipo por cada lado. Ningún otro elemento gráfico o de texto invade esa zona.

- **Tamaño mínimo:** el logotipo completo no se reproduce por debajo de 120dp de ancho en pantalla. Por debajo de ese umbral se utiliza únicamente el isotipo, con un mínimo de 24dp.

- **Usos no permitidos:** no se deforma la proporción del logotipo, no se altera su paleta fuera de las tres versiones definidas, no se aplican sombras ni contornos, y no se coloca sobre fotografías o fondos de bajo contraste que comprometan su legibilidad.

**Typography**

Flowboard presenta fichas de personal, saldos, boletas y estados de solicitudes, es decir, contenido donde la lectura rápida y la precisión numérica son más importantes que la expresividad tipográfica. Por eso se adopta una sola familia, Inter, en las variantes Regular, Medium y Semi Bold.

Inter fue diseñada para optimizar la legibilidad en pantallas de alta densidad de píxeles, lo que resulta determinante en un teléfono de gama de entrada, donde el texto se lee a menor tamaño físico que en un monitor. Al ser una fuente de código abierto y amplia adopción, garantiza un comportamiento visual consistente entre la aplicación nativa, la aplicación en Flutter y el Landing Page.

La escala tipográfica se expresa en sp, de modo que respeta el tamaño de fuente que el usuario haya configurado en su dispositivo. Esta decisión es parte del diseño inclusivo: un colaborador con baja visión que haya ampliado la tipografía del sistema verá la aplicación ampliada sin que los textos se recorten, porque ningún contenedor fija una altura en píxeles absolutos.

| Nivel | Tamaño | Variante | Color | Uso |
| :---- | :----: | :---- | :---- | :---- |
| Título de pantalla | 22sp | Inter Regular | Primary Text #191C20 | Título en la barra superior y encabezado de hojas inferiores |
| Encabezado de sección | 16sp | Inter Medium | Primary Text #191C20 | Títulos de tarjetas y agrupadores dentro del contenido |
| Cuerpo de texto | 14sp | Inter Regular | Primary Text #191C20 | Contenido principal, valores de los campos y filas de listado |
| Texto secundario | 14sp | Inter Regular | Secondary Text #43474E | Descripciones de apoyo, ayudas de campo y metadatos |
| Etiqueta | 12sp | Inter Medium | Secondary Text #43474E | Rótulos de la barra de navegación, chips y pies de campo |
| Etiqueta activa | 12sp | Inter Semi Bold | Primary Text #191C20 | Destino seleccionado en la barra de navegación |

**Figura 69:** *Tipografía y jerarquía visual de Flowboard*

![Tipografía y jerarquía visual de Flowboard](assets/Chapter-3/tipografia-jerarquia.png)

*Nota.* Escala tipográfica en sp aplicada a las pantallas de la aplicación móvil, con la variante de Inter y el color asignado a cada nivel. Elaboración propia.

**Colors**

La paleta se construye sobre un azul pizarra institucional que transmite sobriedad corporativa sin recurrir a saturaciones altas, que resultan fatigosas en jornadas de consulta repetida. Los colores se aplican mediante el esquema de color de Material 3, de modo que los componentes reciben el tono que les corresponde según su rol y no mediante valores escritos directamente en cada pantalla.

| Rol | Hexadecimal | Aplicación |
| :---- | :----: | :---- |
| Primary | #39608F | Acciones principales, enlaces, botones de texto e iconos activos |
| Dark Primary | #2A5079 | Estados presionados y encabezados de alto énfasis |
| Light Primary | #D7E3F8 | Indicador del destino activo, contenedores de icono y avatares |
| Primary Text | #191C20 | Títulos y valores críticos |
| Secondary Text | #43474E | Descripciones, iconos inactivos y rótulos de apoyo |
| Surface | #F8F9FF | Fondo general de las pantallas |
| Surface Container | #F1F3FA | Hojas inferiores y superficies elevadas |
| Navigation Surface | #ECEEF4 | Fondo de la barra de navegación inferior |
| Card Surface | #FFFFFF | Tarjetas y listados sobre el fondo general |
| Outline | #E5E7EE | Bordes de tarjeta y separadores de fila |
| Accent | #D3C0D8 | Puntos de énfasis y marcadores de sección |
| Text sobre Primary | #FFFFFF | Texto e iconos sobre fondos de color primario |

**Figura 70:** *Paleta de colores de Flowboard*

![Paleta de colores de Flowboard](assets/Chapter-3/paleta-colores.png)

*Nota.* Códigos hexadecimales y rol asignado a cada color dentro del esquema de Material 3 compartido por el Landing Page y las dos aplicaciones móviles. Elaboración propia.

**Verificación de contraste**

Las combinaciones cromáticas se verificaron contra el criterio 1.4.3 de la WCAG 2.1, que exige una relación de contraste mínima de 4.5:1 para texto normal y 3:1 para texto de gran tamaño, y contra el criterio 1.4.11, que exige 3:1 para componentes de interfaz e indicadores gráficos portadores de información.

| Combinación | Relación | Resultado |
| :---- | :----: | :---- |
| Primary Text #191C20 sobre Surface #F8F9FF | 16.27:1 | Cumple AAA |
| Primary Text #191C20 sobre Card Surface #FFFFFF | 17.10:1 | Cumple AAA |
| Secondary Text #43474E sobre Surface #F8F9FF | 8.88:1 | Cumple AAA |
| Secondary Text #43474E sobre Navigation Surface #ECEEF4 | 8.05:1 | Cumple AAA |
| Secondary Text #43474E sobre Surface Container #F1F3FA | 8.42:1 | Cumple AAA |
| Blanco #FFFFFF sobre Primary #39608F | 6.47:1 | Cumple AA |
| Blanco #FFFFFF sobre Dark Primary #2A5079 | 8.33:1 | Cumple AAA |
| Primary #39608F sobre Surface #F8F9FF | 6.16:1 | Cumple AA |
| Primary #39608F sobre Light Primary #D7E3F8 | 5.00:1 | Cumple AA |
| Primary Text #191C20 sobre Light Primary #D7E3F8 | 13.22:1 | Cumple AAA |

Dos precisiones sobre esta verificación. El color Outline #E5E7EE alcanza una relación de 1.24:1 sobre blanco, muy por debajo del umbral del criterio 1.4.11, por lo que se emplea exclusivamente como separador decorativo y nunca como único portador de información: toda agrupación delimitada por un borde cuenta además con un encabezado de texto que la identifica. Del mismo modo, ningún estado se comunica solo mediante color. Los chips de estado de las solicitudes, de la asistencia y de los pagos incorporan siempre la palabra que nombra el estado, de manera que un usuario con discromatopsia distingue Pendiente de Aprobado por el texto y no por el matiz.

**Spacing**

La arquitectura de espaciados adopta una unidad base de 8dp. Todos los márgenes, rellenos y dimensiones de los componentes se ajustan a múltiplos de ese valor, lo que facilita la implementación simultánea en Jetpack Compose y en Flutter y asegura un ritmo visual uniforme entre ambas aplicaciones.

| Medida | Valor | Aplicación |
| :---- | :----: | :---- |
| Margen lateral de contenido | 16dp | Separación entre el borde de la pantalla y el contenido |
| Separación entre tarjetas | 12dp | Espacio vertical entre elementos consecutivos de una lista |
| Relleno interno de tarjeta | 16dp | Espacio entre el borde de la tarjeta y su contenido |
| Radio de tarjeta | 12dp | Esquinas de tarjetas y campos de texto |
| Radio de hoja inferior | 28dp | Esquinas superiores de las hojas desplegables |
| Altura de la barra superior | 64dp | Barra con el título de pantalla y las acciones |
| Altura de la barra de navegación | 80dp | Barra inferior con los cinco destinos |
| Área táctil mínima | 48dp | Todo elemento accionable, incluidos los iconos de 24dp |

El último valor merece una justificación propia. Material Design establece 48dp como área táctil mínima porque equivale aproximadamente a nueve milímetros físicos, que es la medida promedio de la yema de un dedo. En Flowboard esta regla se aplica sin excepción: los iconos se dibujan a 22dp o 24dp, pero su contenedor accionable mide 48dp, de modo que el usuario no necesita precisión para activarlos. Es una decisión de diseño inclusivo, porque beneficia en particular a usuarios con temblor o con movilidad reducida en las manos.

**Figura 71:** *Componentes base de la interfaz móvil*

![Componentes base de la interfaz móvil](assets/Chapter-3/componentes-base.png)

*Nota.* Especificación de botones, campos de texto, chips de estado, tarjetas y listados, con sus medidas y sus estados. Elaboración propia.

**Figura 72:** *Retícula de 8dp y áreas táctiles*

![Retícula de 8dp y áreas táctiles](assets/Chapter-3/areas-tactiles.png)

*Nota.* Aplicación de la unidad base de 8dp a los márgenes y rellenos de una pantalla tipo, con el área táctil de 48dp superpuesta sobre los elementos accionables. Elaboración propia.

**Tone of communication**

Las cuatro dimensiones del tono de voz se definen a partir de la naturaleza del contenido que la plataforma expone. Flowboard muestra remuneraciones, saldos de vacaciones y estados de solicitudes, es decir, información sobre la que el usuario toma decisiones y sobre la que puede haber desacuerdo con su empleador. Eso condiciona las cuatro decisiones.

- **Serio antes que divertido:** no se emplean recursos humorísticos ni mensajes informales en confirmaciones, errores ni estados vacíos. El humor resta credibilidad en una pantalla que muestra cuánto gana una persona o cuántos días de descanso le quedan.

- **Formal moderado antes que casual:** se usa un registro profesional, sin jerga pero también sin lenguaje burocrático ni tecnicismos legales innecesarios. La interfaz dice "Tu solicitud está pendiente de aprobación por Juan Pérez" y no "La petición se encuentra en estado de evaluación por la instancia autorizadora correspondiente".

- **Respetuoso antes que irreverente:** los mensajes no interpelan ni culpan al usuario. Un error de validación indica qué falta y cómo corregirlo, sin señalarlo como responsable del fallo.

- **Sereno antes que entusiasta:** las confirmaciones informan sin celebrar y sin signos de exclamación. Una solicitud aprobada se comunica como un hecho, porque el valor que la plataforma ofrece es la certeza y no la emoción.

Estas cuatro decisiones se aplican de forma consistente en el Landing Page y en las dos aplicaciones móviles, y se mantienen en las dos versiones idiomáticas de la interfaz, en_US y es_419.

**Web Style Guidelines**

El Landing Page es el único producto del alcance que se consume desde un navegador, por lo que es el único que requiere un comportamiento adaptable por ancho de ventana. Se definen dos puntos de corte, en 600px y en 1024px, que separan la presentación en una columna para teléfono, dos columnas para tableta y tres columnas para escritorio. La decisión de trabajar primero la versión de teléfono y después ampliarla responde al mismo hallazgo que justifica todo el proyecto: el visitante del segmento de colaboradores llega mayoritariamente desde el navegador de su celular.

El Landing Page reutiliza la paleta, la tipografía y la escala de espaciado definidas arriba, pero expresadas en píxeles y rem en lugar de dp y sp. Los llamados a la acción emplean Primary sobre fondo claro para la acción principal y un botón de contorno para la secundaria, de modo que en cada bloque existe una sola acción visualmente dominante.

**Mobile Style Guidelines**

Las dos aplicaciones móviles comparten el mismo lienzo de referencia de 360dp de ancho, que corresponde a la clase de ventana compacta de Android y cubre la mayor parte de los equipos de gama media y de entrada del segmento objetivo. Sobre ese lienzo se fijan cuatro reglas que ambas implementaciones deben respetar por igual.

La primera es que la navegación principal vive en una barra inferior de cinco destinos y nunca en un menú lateral, porque el pulgar alcanza con comodidad la franja inferior de la pantalla y no el borde superior izquierdo. La segunda es que las acciones destructivas o irreversibles, como cancelar una solicitud o registrar un cese, se confirman en una hoja inferior y no en un cuadro de diálogo centrado, para mantener la confirmación dentro del área alcanzable. La tercera es que los formularios largos se dividen en pasos, de modo que ninguna pantalla exija desplazamiento vertical extenso con el teclado abierto. La cuarta es que todo contenido que ya fue sincronizado permanece visible sin conexión, acompañado de la marca temporal de su última actualización, en lugar de mostrarse vacío.

La diferencia entre la implementación nativa y la cross-platform no debe producir diferencias visuales. Kotlin con Jetpack Compose y Flutter con sus widgets de Material parten del mismo Material Design 3, de modo que los mismos tokens de color, tipografía y espaciado se declaran una vez por producto y producen el mismo resultado. El único punto donde las dos implementaciones difieren de forma deliberada es el componente biométrico, por razones que se explican en la sección de prototipado.

### 3.1.2. Information Architecture

La arquitectura de información de Flowboard responde a una tensión propia del producto: la plataforma administra siete dominios de negocio, pero el colaborador general entra a resolver una sola duda puntual y rara vez vuelve el mismo día. Si la estructura reflejara los siete bounded contexts tal como están modelados, el usuario tendría que entender el modelo de dominio para encontrar su saldo de vacaciones. Por eso la organización del contenido no copia la arquitectura del software, sino que parte de las tareas que cada segmento declaró en las entrevistas.

#### 3.1.2.1. Organization Systems

La Figura 73 presenta los sistemas de organización de la información utilizados para estructurar el contenido y las funcionalidades de Flowboard.

La aplicación se divide en dos experiencias que se determinan por el rol de la cuenta autenticada. No existen dos aplicaciones ni dos accesos distintos: el usuario inicia sesión una sola vez y la plataforma reconoce si es personal de Recursos Humanos o colaborador, y construye la barra de navegación en consecuencia. El personal de Recursos Humanos dispone además de la vista de autogestión, porque también es colaborador de la organización y consulta sus propias boletas y su propio saldo.

**Experiencia de autogestión del colaborador**

Agrupa lo que una persona necesita sobre su propio vínculo laboral: su perfil y su expediente documental, su historial de asistencia y la justificación de inasistencias, sus solicitudes y el seguimiento de su estado, sus beneficios y su saldo de vacaciones, y sus boletas de pago con el estado del depósito.

**Experiencia de administración de Recursos Humanos**

Agrupa la operación sobre el resto de la organización: el ciclo de vida del colaborador con su ficha, su expediente y sus movimientos de puesto, el catálogo de áreas y posiciones, el organigrama, la asistencia por área y por persona, los tipos de solicitud y la bandeja de trámites, el catálogo y la asignación de beneficios, la carga de boletas y el control de pagos, y los indicadores ambientales de los espacios de trabajo.

**Rol de aprobador**

El colaborador que tiene personal a cargo recibe una bandeja de solicitudes por aprobar dentro de su propia experiencia de autogestión. No se trata de una tercera experiencia ni de un permiso otorgado manualmente: la condición de aprobador se deriva de tener subordinados asignados en Workspace, de modo que aparece y desaparece sola cuando cambia la estructura organizacional.

**Sistemas de organización visual**

- **Organización jerárquica:** se aplica a la estructura organizacional y al orden de lectura dentro de cada pantalla. En el organigrama la jerarquía visual reproduce la estructura real de la organización en el orden Organización, Área, Colaborador. En el panel de Recursos Humanos, los indicadores agregados ocupan el nivel superior y el detalle por colaborador queda subordinado a ellos mediante el tamaño tipográfico y el contraste definidos en la sección 3.1.1.1.

- **Organización secuencial:** se aplica a los procesos que el usuario completa paso a paso, donde el orden es crítico porque cada paso condiciona al siguiente. En móvil esta organización cumple además una función práctica, que es evitar formularios extensos sobre una pantalla de 360dp con el teclado abierto. Se estructuran tres flujos por pasos: el registro de un nuevo colaborador, que avanza de datos personales a contrato y asignación de área, puesto y jefe directo; la creación de una solicitud, que avanza de la selección del tipo al detalle con validación de saldo y luego a la revisión y envío; y la resolución de una solicitud, que avanza de la revisión del detalle a la decisión y al registro obligatorio del motivo cuando se rechaza.

- **Organización matricial:** se aplica a los conjuntos de datos bidimensionales, que son el control de asistencia de un período, con colaboradores en un eje y días en el otro, y el registro de beneficios entregados, con colaboradores en un eje y tipos de beneficio en el otro. Aquí se tomó una decisión de adaptación al medio: una matriz completa resulta ilegible en un ancho de 360dp, de modo que en la aplicación móvil la matriz se presenta colapsada en un listado filtrable por área y por período, donde cada fila resume el estado de un colaborador y abre el detalle día por día al tocarla. La estructura de los datos sigue siendo matricial, pero la navegación la recorre por una dimensión a la vez.

**Esquemas de categorización del contenido**

- **Según audiencia:** es el criterio primario de división del sistema. Tras la autenticación, la plataforma canaliza al usuario hacia la experiencia de administración o la de autogestión según el rol de su cuenta. Esta separación no responde solo a la usabilidad, sino a la restricción legal de la Ley N.° 29733, que obliga a que cada colaborador acceda exclusivamente a su información personal.

- **Por tópicos:** es el criterio organizativo interno dentro de cada experiencia. El contenido se agrupa en los dominios que el usuario reconoce, que son colaboradores, asistencia, solicitudes, beneficios y vacaciones, boletas, y espacios de trabajo. La nomenclatura se mantiene alineada con el Ubiquitous Language definido en la sección 2.3.6 para evitar que una misma entidad reciba nombres distintos en pantallas distintas.

- **Cronológico:** se aplica a todas las entidades que constituyen registros históricos, que son la asistencia, las solicitudes, la entrega de beneficios, los movimientos del saldo de vacaciones y las boletas. En todos los casos el ordenamiento por defecto es descendente, del más reciente al más antiguo, porque el patrón de consulta observado en las entrevistas se concentra en el período en curso.

- **Alfabético:** se aplica como ordenamiento por defecto en los listados donde el usuario busca una persona o una unidad concreta y no existe una prioridad temporal, que son el directorio de colaboradores ordenado por apellido y el listado general de áreas y posiciones.

**Figura 73:** *Sistemas de organización de la aplicación móvil*

![Sistemas de organización de la aplicación móvil](assets/Chapter-3/sistemas-organizacion.png)

*Nota.* Distribución de los contenidos entre la experiencia de autogestión y la de administración, con el esquema de categorización aplicado a cada grupo. Elaboración propia.

#### 3.1.2.2. Labelling Systems

El sistema de etiquetado se rige por cuatro criterios. El primero es la sintaxis concisa: ninguna etiqueta de navegación supera las dos palabras, porque los rótulos de la barra inferior disponen de alrededor de 64dp de ancho y un texto más largo se trunca. El segundo es la consistencia semántica: un mismo concepto recibe la misma etiqueta en todas las pantallas, en los mensajes del sistema y en las notificaciones push. El tercero es la orientación a la acción, de modo que los botones nombran lo que hacen y no el objeto sobre el que actúan. El cuarto es el uso de la primera persona en la experiencia de autogestión, que distingue de inmediato lo propio de lo ajeno: el colaborador ve "Mis solicitudes" y el personal de Recursos Humanos ve "Todas las solicitudes".

**Etiquetas de navegación principal**

| Experiencia | Destinos de la barra inferior |
| :---- | :---- |
| Autogestión del colaborador | Inicio, Solicitudes, Asistencia, Boletas, Perfil |
| Administración de Recursos Humanos | Panel, Colaboradores, Solicitudes, Asistencia, Más |

**Etiquetas de estado**

Los estados son el conjunto de etiquetas más sensible del producto, porque son los que el usuario interpreta para saber si debe actuar. Todos se representan mediante un chip que combina color y texto, nunca color solo.

| Conjunto | Etiquetas |
| :---- | :---- |
| Estado de una solicitud | Pendiente, En revisión, Aprobado, Rechazado, Cancelada |
| Estado de asistencia del día | Puntual, Tardanza, Inasistencia, Incompleto, Justificado |
| Estado del colaborador | Activo, Suspendido, Cesado |
| Estado del depósito de una boleta | Pendiente, Pagado, Observado |
| Indicador ambiental de un espacio | Óptimo, Aceptable, Deficiente, Peligroso |

**Asociaciones de etiquetas**

Algunas etiquetas funcionan como promesa de lo que el usuario encontrará en otro lugar y por eso se eligieron de forma deliberada. "Perfil" agrupa los datos personales, el expediente documental y el organigrama del área, de modo que el colaborador no busca sus contratos en una sección aparte. "Más" concentra en la experiencia de administración todo lo que no cabe en los cuatro primeros destinos, que son áreas y posiciones, tipos de solicitud, beneficios, boletas y espacios de trabajo, y evita que la barra inferior supere los cinco destinos que Material Design admite. "Cuenta y seguridad" reúne el cambio de contraseña, el desbloqueo biométrico, el idioma y los términos, porque las entrevistas mostraron que el usuario asocia esas cuatro cosas con la noción de configuración de su acceso.

#### 3.1.2.3. SEO Tags and Meta Tags

**Landing Page**

El Landing Page se encuentra desplegado y sus etiquetas se encuentran ya implementadas. El idioma por defecto del sitio es el español latinoamericano, con alternancia a inglés mediante el selector del encabezado.

| Etiqueta | Valor |
| :---- | :---- |
| Title | Flowboard, gestión de personas desde el celular de tu equipo |
| Meta description | Flowboard reúne la ficha del colaborador, la asistencia, las solicitudes, los beneficios y las boletas en una sola app móvil |
| Meta keywords | recursos humanos, gestión de colaboradores, control de asistencia, saldo de vacaciones, solicitudes laborales, autogestión del colaborador, Flowboard |
| Meta author | Performily |
| Meta robots | index, follow |
| Meta viewport | width=device-width, initial-scale=1 |

El Title combina el nombre de la marca con la propuesta de valor en una sola frase, lo que permite que el resultado de búsqueda se entienda sin necesidad de leer la descripción. La descripción enumera los cinco dominios que el producto cubre, porque las consultas del segmento objetivo no se formulan por el nombre del producto, que es desconocido, sino por la necesidad concreta. Las palabras clave se escogieron sobre esa misma base, priorizando expresiones que un analista de Recursos Humanos escribiría al buscar una herramienta.

**ASO de las aplicaciones móviles**

Las dos aplicaciones se distribuyen durante el ciclo mediante Firebase App Distribution y no mediante una tienda pública, pero los elementos de App Store Optimization se definen igual, porque condicionan el nombre que aparece bajo el icono en el lanzador de Android y porque constituyen el insumo de una eventual publicación en Google Play.

| Elemento | Valor | Límite de Google Play |
| :---- | :---- | :----: |
| App Title | Flowboard: RR.HH. en tu móvil | 30 caracteres |
| App subtitle | Vacaciones, boletas y solicitudes en tu celular | 80 caracteres |
| App keywords | recursos humanos, boletas de pago, vacaciones, asistencia, solicitudes, permisos, beneficios, colaborador, RRHH, autogestión | No aplica como campo propio |
| App description | Flowboard reúne en una sola aplicación todo lo que necesitas saber sobre tu vínculo laboral. Consulta tu ficha, tu puesto y tu jefe directo. Revisa tu asistencia del período y justifica una inasistencia. Envía solicitudes de vacaciones, licencias y permisos, y sigue su estado hasta la respuesta. Consulta tu saldo de vacaciones y los beneficios que te corresponden. Descarga tus boletas de pago y verifica el estado de cada depósito. Si tienes personal a cargo, resuelve las solicitudes de tu equipo desde la notificación, sin abrir la computadora. Tu información sensible queda protegida con la huella o el rostro de tu propio dispositivo, y lo que ya sincronizaste permanece disponible aunque te quedes sin señal. | 4000 caracteres |

El App Title antepone el nombre de la marca al descriptor funcional porque Android trunca el texto bajo el icono alrededor de los doce caracteres, de modo que lo primero que el usuario lee debe ser el nombre del producto. En Google Play las palabras clave no constituyen un campo independiente como en App Store, sino que se indexan desde el título, la descripción breve y la descripción completa, razón por la cual los términos listados aparecen distribuidos de forma natural dentro del texto de la descripción y no como una enumeración aislada.

#### 3.1.2.4. Searching Systems

La búsqueda cumple funciones distintas en cada experiencia, y por eso se resolvió de dos maneras.

En la experiencia de administración la búsqueda es el principal medio de acceso al contenido, porque el personal de Recursos Humanos trabaja sobre un universo de cientos de colaboradores. El listado de colaboradores incorpora un campo de búsqueda persistente en la barra superior que consulta por nombre, apellido y documento de identidad, y devuelve resultados conforme se escribe. Debajo del campo se disponen chips de filtro por área y por estado del colaborador, que se combinan entre sí y con el texto buscado. Los resultados conservan el formato de fila del listado original, con el nombre, el puesto, el área y el chip de estado, de modo que el usuario no necesita reinterpretar una presentación distinta. Cuando ninguna combinación arroja coincidencias, la pantalla muestra un estado vacío que indica qué criterios están aplicados y ofrece limpiarlos, en lugar de un listado en blanco sin explicación.

En la experiencia de autogestión no se ofrece búsqueda por texto, y la decisión es deliberada. El colaborador consulta exclusivamente su propia información, cuyo volumen es reducido, de modo que un campo de búsqueda añadiría un paso sin resolver ninguna tarea. En su lugar se ofrece filtrado directo: los períodos en el historial de asistencia y en el listado de boletas, y los chips de estado en el listado de solicitudes. Este filtrado es también el mecanismo de recuperación cuando el usuario está sin conexión, porque opera sobre los datos ya almacenados en el dispositivo.

La bandeja del aprobador incorpora un caso intermedio, con botones segmentados que separan las solicitudes pendientes de las ya resueltas y chips que filtran por tipo de trámite, porque el volumen que maneja un jefe de área es mayor que el de un colaborador pero mucho menor que el de Recursos Humanos.

#### 3.1.2.5. Navigation Systems

La Figura 74 presenta el mapa de navegación de la aplicación móvil y muestra las rutas principales entre sus pantallas.

La navegación se apoya en cinco mecanismos, cada uno asignado a un tipo de recorrido.

- **Barra de navegación inferior:** es el mecanismo principal y permanece visible en todas las pantallas de primer nivel. Contiene cinco destinos, que es el máximo que Material Design admite antes de que los rótulos se trunquen, y su composición depende del rol de la cuenta según la tabla de la sección 3.1.2.2. El destino activo se señala con el rótulo en Inter Semi Bold y con un contenedor en Light Primary detrás del icono, es decir, con dos señales simultáneas y no solo con color.

- **Barra superior con retroceso:** gobierna la profundidad. Toda pantalla de segundo nivel o posterior presenta el título de la sección y un control de retroceso que devuelve al nivel anterior, de modo que el usuario siempre dispone de una salida sin recurrir al gesto del sistema.

- **Hojas inferiores:** resuelven las decisiones puntuales que no justifican abandonar la pantalla actual, como elegir un idioma, confirmar una cancelación, registrar el motivo de un rechazo o autenticarse con biometría. Se eligieron por encima de los diálogos centrados porque aparecen en la franja inferior de la pantalla, que es la que el pulgar alcanza con comodidad.

- **Pestañas:** segmentan un mismo contenido cuando existe más de una vista equivalente, como en áreas y posiciones o en el detalle del colaborador, y evitan multiplicar destinos en la barra inferior.

- **Navegación desde la notificación:** la notificación push de un cambio de estado abre directamente el detalle de la solicitud que la originó, sin pasar por el listado. Este recorrido es el que sostiene la hipótesis HS-05, porque reduce a un toque la distancia entre el aviso y la acción del aprobador, que es un usuario de baja frecuencia.

La retroalimentación del sistema se entrega mediante snackbars en la parte inferior para las confirmaciones de acciones completadas, mediante mensajes en línea bajo el campo correspondiente para los errores de validación, y mediante estados vacíos explicativos cuando un listado no tiene contenido. Ninguna de las tres interrumpe el flujo con un diálogo modal.

**Figura 74:** *Mapa de navegación de la aplicación móvil*

![Mapa de navegación de la aplicación móvil](assets/Chapter-3/mapa-navegacion.png)

*Nota.* Destinos de primer nivel por rol y profundidad de navegación hacia las pantallas de detalle, con el recorrido que abre la notificación push. Elaboración propia.

### 3.1.3. Landing Page UI Design

El Landing Page es el primer punto de contacto público con Flowboard y su único objetivo es conseguir que el visitante descargue la aplicación o solicite una demostración. Traduce las decisiones de las dos secciones anteriores de tres maneras. De la guía de estilo toma la paleta, la tipografía Inter y la escala de espaciado, de modo que quien llega a la aplicación después de visitar el sitio reconoce el mismo producto. De la arquitectura de información toma la división por audiencia, que aquí se materializa en un bloque que presenta las dos experiencias por separado en lugar de describir una funcionalidad genérica. Y del tono de comunicación toma el registro sereno, visible en que ningún titular promete transformaciones ni emplea signos de exclamación.

La estructura se resolvió en nueve secciones, codificadas de LP-01 a LP-09, que recorren la propuesta de valor, las funcionalidades, los beneficios medibles, las dos experiencias, el modo de uso sin computadora, la protección biométrica de la información sensible, los siete módulos del producto, las preguntas frecuentes y el cierre con los llamados a la acción. El pie de página agrupa los accesos en tres columnas, Producto, Para ti y Legal, esta última con los términos del servicio y la política de privacidad que exige la Ley N.° 29733.

El sitio se encuentra desplegado y accesible en https://performily-mobile.github.io/flowboard-mobile-landing-page/

#### 3.1.3.1. Landing Page Wireframe

La Figura 75 presenta el wireframe del Landing Page para la versión de navegador de escritorio.

Los wireframes fijan la estructura y el orden de lectura de las nueve secciones sin comprometer color ni tipografía, y se elaboraron en las dos resoluciones de referencia. La versión de navegador de escritorio distribuye el contenido en dos y tres columnas según el bloque, mientras que la versión de navegador móvil colapsa todo a una sola columna, reordena los llamados a la acción para que queden dentro del primer desplazamiento y convierte el menú del encabezado en un control desplegable.

El orden de las secciones responde a una decisión de arquitectura de información y no a una convención. El bloque de seguridad, que normalmente ocuparía un lugar secundario, se sitúa antes del detalle de módulos porque la objeción que el equipo anticipa en el segmento de colaboradores no es funcional sino de privacidad: la pregunta es si su remuneración queda expuesta al instalar una aplicación del empleador en un teléfono personal. Responderla antes de enumerar funcionalidades evita que el visitante abandone la página con esa duda sin resolver.

En la propuesta se aplican los principios de diseño inclusivo definidos para el producto. El contenido conserva una jerarquía de encabezados correcta de H1 a H3 que permite recorrer la página con un lector de pantalla, cada bloque interactivo recibe foco visible en un orden lógico, las imágenes informativas cuentan con texto alternativo y ningún mensaje depende únicamente del color para ser comprendido.

**Figura 75:** *Wireframe del Landing Page, versión de navegador de escritorio*

![Wireframe del Landing Page en escritorio](assets/Chapter-3/landing-wireframe-desktop.png)

*Nota.* Secciones LP-01 a LP-09 en su distribución de dos y tres columnas, con el encabezado fijo y el pie de página en tres bloques. Elaboración propia.

**Figura 76:** *Wireframe del Landing Page, versión de navegador móvil*

![Wireframe del Landing Page en móvil](assets/Chapter-3/landing-wireframe-mobile.png)

*Nota.* Las mismas secciones colapsadas a una columna, con el menú desplegable y el llamado a la acción principal dentro del primer desplazamiento. Elaboración propia.

#### 3.1.3.2. Landing Page Mock-up

Las Figuras 77 y 78 presentan los mock-ups del Landing Page en sus versiones de navegador de escritorio y navegador móvil.

Los mock-ups aplican sobre esos wireframes el sistema de diseño de la sección 3.1.1.1. El azul pizarra Primary se reserva para la acción principal de cada bloque, de modo que en ninguna sección compiten dos botones por la misma atención, y el Light Primary se emplea como fondo de las secciones intercaladas para marcar el ritmo de lectura sin introducir un color nuevo. Los mock-ups se codifican de MK-01 a MK-09 y mantienen correspondencia uno a uno con los wireframes, de modo que cualquier cambio estructural se puede rastrear entre ambas versiones.

El bloque de las dos experiencias es el que más trabajo de diseño concentró, porque debe comunicar en un solo golpe de vista que se trata de una aplicación y no de dos productos distintos. Se resolvió con dos columnas simétricas que comparten el mismo marco de dispositivo y se diferencian solo por el contenido de la pantalla y por el rótulo del segmento, apoyando visualmente la decisión de producto de mantener un único inicio de sesión que reconoce el rol.

**Figura 77:** *Mock-up del Landing Page, versión de navegador de escritorio*

![Mock-up del Landing Page en escritorio](assets/Chapter-3/landing-mockup-desktop.png)

*Nota.* Aplicación de la paleta, la tipografía Inter y la escala de espaciado sobre las secciones LP-01 a LP-09. Elaboración propia.

**Figura 78:** *Mock-up del Landing Page, versión de navegador móvil*

![Mock-up del Landing Page en móvil](assets/Chapter-3/landing-mockup-mobile.png)

*Nota.* Versión de una columna con los llamados a la acción diferenciados por segmento. Elaboración propia.

### 3.1.4. Mobile Applications UX/UI Design

El diseño de las aplicaciones móviles se construyó en cuatro pasos encadenados. Los wireframes fijan la estructura de cada pantalla, los wireflows muestran cómo se encadenan esas pantallas durante una tarea completa, los mock-ups aplican el sistema de diseño y los user flows describen la lógica de decisión de cada recorrido, incluidos los caminos alternos y los bloqueos por regla de negocio.

Todas las pantallas se codifican con el prefijo MA y una numeración correlativa, de MA-01 a MA-83. Esa codificación es la misma en los wireframes, en los mock-ups, en los wireflows, en los user flows y en el prototipo, de modo que cualquier pantalla se puede rastrear a través de los cinco artefactos con un solo código. El nombre de cada pantalla incorpora además el segmento al que pertenece, Colaborador, RR.HH. o Aprobador, lo que permite verificar de un vistazo que ninguna vista administrativa quedó accesible desde la experiencia de autogestión.

Las dos aplicaciones, la nativa en Kotlin y la cross-platform en Flutter, comparten el mismo conjunto de 83 pantallas. No se diseñaron dos propuestas visuales distintas, porque el objetivo del proyecto es demostrar que una misma experiencia puede implementarse con dos tecnologías y no que cada tecnología produce un producto diferente.

#### 3.1.4.1. Mobile Applications Wireframes

Las Figuras 79 a 88 presentan los wireframes de las aplicaciones móviles, organizados según los módulos funcionales y los perfiles de usuario.

Se elaboraron 83 wireframes sobre un lienzo de 360 por 800dp, que corresponde a la clase de ventana compacta de Android. El conjunto no se limita a los caminos felices: incluye los estados vacíos, los formularios con errores de validación, los bloqueos por regla de negocio, la vista sin conexión y los mensajes del sistema, porque son esas pantallas las que determinan si el usuario entiende qué hacer cuando algo no sale como esperaba.

Entre las pantallas que documentan situaciones excepcionales se encuentran la cuenta inhabilitada por cese del colaborador, el acceso restringido cuando se intenta alcanzar información de un tercero, la solicitud rechazada por saldo de vacaciones insuficiente, el cese bloqueado porque el colaborador tiene subordinados asignados, la boleta duplicada para un mismo período, la búsqueda sin resultados, la bandeja del aprobador sin pendientes, el espacio de trabajo sin lecturas recientes y el saldo de vacaciones consultado sin conexión.

Los wireframes se distribuyen entre los bounded contexts del modelo de dominio de la siguiente manera.

| Grupo | Bounded context | Pantallas |
| :---- | :---- | :---- |
| Acceso, cuenta y pantallas transversales | IAM | MA-01 a MA-13, MA-82 |
| Autogestión del perfil | Workspace | MA-14 a MA-17 |
| Administración de colaboradores y estructura | Workspace | MA-18 a MA-33, MA-83 |
| Asistencia y control horario | Attendance | MA-34 a MA-36, MA-76 a MA-78 |
| Solicitudes del colaborador | Request | MA-37 a MA-46 |
| Bandeja del aprobador | Request | MA-47 a MA-51, MA-79 |
| Administración de solicitudes | Request | MA-52 a MA-56 |
| Beneficios y saldo de vacaciones | Benefits | MA-57 a MA-63, MA-80 |
| Boletas y estado de pagos | Payroll | MA-64 a MA-69 |
| Espacios de trabajo e indicadores ambientales | Wellbeing | MA-70 a MA-75, MA-81 |

Elaborado en Figma: https://www.figma.com/design/WFdHq0SwabwQAXZEAVd9an/Flowboard-Mobile---Wireframes

**Figura 79:** *Wireframes de acceso, cuenta y pantallas transversales, MA-01 a MA-13 y MA-82*

![Wireframes de acceso y cuenta](assets/Chapter-3/wireframes-iam.png)

*Nota.* Inicio de sesión único con reconocimiento de rol, cambio obligatorio de contraseña temporal, desbloqueo biométrico y pantallas de cuenta y seguridad. Elaboración propia.

**Figura 80:** *Wireframes de autogestión del perfil, MA-14 a MA-17*

![Wireframes de autogestión del perfil](assets/Chapter-3/wireframes-workspace-colaborador.png)

*Nota.* Inicio del colaborador, perfil laboral, expediente documental y organigrama del área. Elaboración propia.

**Figura 81:** *Wireframes de administración de colaboradores y estructura, MA-18 a MA-33 y MA-83*

![Wireframes de administración de colaboradores](assets/Chapter-3/wireframes-workspace-rrhh.png)

*Nota.* Panel de Recursos Humanos, directorio con búsqueda y filtros, alta por pasos, ficha, reasignación de puesto, cese, reincorporación, áreas, posiciones y organigrama general. Elaboración propia.

**Figura 82:** *Wireframes de asistencia y control horario, MA-34 a MA-36 y MA-76 a MA-78*

![Wireframes de asistencia](assets/Chapter-3/wireframes-attendance.png)

*Nota.* Historial propio del colaborador, justificación de inasistencia, asistencia por área, detalle por colaborador y reporte de horas y sobretiempo. Elaboración propia.

**Figura 83:** *Wireframes de solicitudes del colaborador, MA-37 a MA-46*

![Wireframes de solicitudes del colaborador](assets/Chapter-3/wireframes-request-colaborador.png)

*Nota.* Listado propio, creación por pasos con validación de saldo, revisión y envío, detalle, cancelación, devolución a revisión y notificaciones. Elaboración propia.

**Figura 84:** *Wireframes de la bandeja del aprobador, MA-47 a MA-51 y MA-79*

![Wireframes de la bandeja del aprobador](assets/Chapter-3/wireframes-request-aprobador.png)

*Nota.* Bandeja por aprobar, revisión de la solicitud, rechazo con motivo obligatorio, devolución a revisión, notificación push y bandeja sin pendientes. Elaboración propia.

**Figura 85:** *Wireframes de administración de solicitudes, MA-52 a MA-56*

![Wireframes de administración de solicitudes](assets/Chapter-3/wireframes-request-rrhh.png)

*Nota.* Solicitudes asignadas a Recursos Humanos, vista general con filtros, catálogo de tipos de solicitud y alta de un tipo nuevo. Elaboración propia.

**Figura 86:** *Wireframes de beneficios y saldo de vacaciones, MA-57 a MA-63 y MA-80*

![Wireframes de beneficios](assets/Chapter-3/wireframes-benefits.png)

*Nota.* Saldo sin conexión, beneficios del colaborador, catálogo, asignación, registro de entrega, ajuste manual del saldo y saldos por colaborador. Elaboración propia.

**Figura 87:** *Wireframes de boletas y estado de pagos, MA-64 a MA-69*

![Wireframes de boletas](assets/Chapter-3/wireframes-payroll.png)

*Nota.* Acceso protegido con biometría, listado por período, visor de boleta, carga masiva, boleta duplicada y control del estado del depósito. Elaboración propia.

**Figura 88:** *Wireframes de espacios de trabajo e indicadores ambientales, MA-70 a MA-75 y MA-81*

![Wireframes de bienestar](assets/Chapter-3/wireframes-wellbeing.png)

*Nota.* Espacios registrados, alta de espacio, vinculación de dispositivo, umbrales por métrica, indicadores, histórico y espacio sin lecturas recientes. Elaboración propia.

#### 3.1.4.2. Mobile Applications Wireflow Diagrams

Las Figuras 89 a 94 presentan los wireflow diagrams de las aplicaciones móviles y muestran la secuencia de pantallas de los flujos principales.

Los wireflows muestran la secuencia de pantallas que recorre un usuario para completar una meta concreta, incorporando como un paso más cada cambio de estado de la interfaz. Se elaboró un wireflow por cada user goal, derivado previamente de un task flow que estableció con el equipo cuál es la ruta típica de pasos antes de dibujar pantalla alguna.

Los seis user goals se definieron a partir de los User Personas de la sección 2.3.1 y cubren los dos segmentos objetivo junto con el subperfil de aprobador. El criterio de selección fue que cada meta correspondiera a una de las hipótesis del proceso Lean UX, de modo que el prototipo permita después contrastarlas.

| Código | User Persona | User goal | Hipótesis asociada |
| :----: | :---- | :---- | :----: |
| UG-01 | Colaborador general | Conocer cuántos días de vacaciones me quedan y qué beneficios me corresponden, sin preguntar a nadie | HS-04 |
| UG-02 | Colaborador general | Solicitar vacaciones y saber en todo momento en qué estado está mi solicitud | HS-05 |
| UG-03 | Colaborador general | Consultar y descargar mi boleta de pago con la certeza de que nadie más puede verla | HS-06 y HS-08 |
| UG-04 | Jefe de área con personal a cargo | Resolver una solicitud de mi equipo en el momento en que recibo el aviso | HS-05 |
| UG-05 | Analista de Recursos Humanos | Dar de alta a un colaborador con su área, su puesto y su jefe directo en un solo registro | HS-01 |
| UG-06 | Analista de Recursos Humanos | Revisar la asistencia de un área y entrar al detalle de un colaborador concreto | HS-03 |

Elaborado en FigJam: https://www.figma.com/board/PL1IkZqE27ejQfWD2XIFny/Flowboard-Mobile---Wireflows-y-User-Flows

**UG-01. Consultar el saldo de vacaciones y los beneficios vigentes**

El recorrido parte del inicio de sesión (MA-01), continúa con el desbloqueo biométrico en los ingresos posteriores al primero (MA-06) y llega al inicio del colaborador (MA-14), donde el saldo de vacaciones se presenta como primer indicador sin necesidad de navegar. Desde allí el usuario entra al detalle de sus beneficios (MA-58) y al histórico de los ya entregados (MA-59). El wireflow incorpora la rama sin conexión (MA-57), en la que la pantalla muestra el último saldo sincronizado junto con la fecha de esa sincronización, en lugar de un error de red.

**Figura 89:** *Wireflow UG-01, consulta del saldo de vacaciones y los beneficios*

![Wireflow UG-01](assets/Chapter-3/wireflow-ug01.png)

*Nota.* Secuencia MA-01, MA-06, MA-14, MA-58 y MA-59, con la rama sin conexión hacia MA-57. Elaboración propia.

**UG-02. Solicitar vacaciones y seguir el estado de la solicitud**

El usuario accede a su listado de solicitudes (MA-37) e inicia el trámite seleccionando el tipo (MA-38). En el detalle (MA-39) introduce las fechas y el sistema valida el saldo disponible en ese mismo paso, de modo que el bloqueo por saldo insuficiente (MA-40) ocurre antes de que el usuario invierta esfuerzo en completar el resto del formulario. Superada la validación, revisa y envía (MA-41) y pasa a seguir el estado desde el detalle (MA-42). El wireflow continúa más allá del envío, porque la meta no termina al enviar sino al obtener respuesta: incorpora la recepción de la notificación (MA-45), la rama de devolución a revisión con reenvío (MA-44) y la de cancelación mientras la solicitud sigue pendiente (MA-43).

**Figura 90:** *Wireflow UG-02, solicitud de vacaciones y seguimiento*

![Wireflow UG-02](assets/Chapter-3/wireflow-ug02.png)

*Nota.* Secuencia MA-37, MA-38, MA-39, MA-41 y MA-42, con las ramas MA-40 por saldo insuficiente, MA-44 por devolución a revisión y MA-43 por cancelación. Elaboración propia.

**UG-03. Consultar y descargar una boleta de pago**

Al entrar a la sección de boletas el usuario encuentra primero una pantalla de acceso protegido (MA-64) que exige verificación biométrica antes de mostrar cualquier dato remunerativo. Resuelta la verificación (MA-06), accede al listado por período (MA-65) y al visor de la boleta con su estado de depósito (MA-66), desde donde la descarga. El wireflow incluye la rama de respaldo mediante contraseña, prevista para el caso en que el dispositivo no disponga de sensor biométrico o el usuario haya optado por no habilitarlo.

**Figura 91:** *Wireflow UG-03, consulta y descarga de una boleta de pago*

![Wireflow UG-03](assets/Chapter-3/wireflow-ug03.png)

*Nota.* Secuencia MA-64, MA-06, MA-65 y MA-66, con la rama de respaldo por contraseña. Elaboración propia.

**UG-04. Resolver una solicitud desde la notificación**

Este es el recorrido más corto del producto y esa brevedad es intencional, porque el aprobador es un usuario de baja frecuencia que no tiene el hábito de abrir la aplicación. Se inicia fuera de ella, en la notificación push (MA-51), que abre directamente la bandeja (MA-47) y el detalle de la solicitud (MA-48). Desde ahí el aprobador resuelve por una de tres vías: aprobar, rechazar con motivo obligatorio (MA-49) o devolver a revisión pidiendo información adicional (MA-50). El wireflow contempla también el estado de bandeja vacía (MA-79).

**Figura 92:** *Wireflow UG-04, resolución de una solicitud desde la notificación*

![Wireflow UG-04](assets/Chapter-3/wireflow-ug04.png)

*Nota.* Secuencia MA-51, MA-47 y MA-48, con las ramas de aprobación, rechazo mediante MA-49 y devolución mediante MA-50. Elaboración propia.

**UG-05. Registrar un nuevo colaborador**

El analista parte de su panel (MA-18), entra al directorio (MA-20) e inicia el alta, que se resolvió en dos pasos para no exigir un formulario extenso sobre una pantalla de 360dp: primero los datos personales (MA-22) y después el contrato junto con la asignación de área, puesto y jefe directo (MA-23). Al confirmar, el sistema genera la credencial temporal y la muestra una sola vez en pantalla, porque en este proyecto la entrega al colaborador la realiza el propio analista de forma directa y no existe un servicio de correo. El recorrido cierra en la ficha del colaborador creado (MA-24).

**Figura 93:** *Wireflow UG-05, registro de un nuevo colaborador*

![Wireflow UG-05](assets/Chapter-3/wireflow-ug05.png)

*Nota.* Secuencia MA-18, MA-20, MA-22, MA-23 y MA-24, con la rama de validación por documento de identidad duplicado. Elaboración propia.

**UG-06. Revisar la asistencia de un área**

Desde el panel (MA-18) el analista entra a la asistencia por área (MA-35), donde aplica el filtro de período y recorre el listado de colaboradores con su resumen del mes. Al tocar una fila accede al detalle día por día de esa persona (MA-36) y, cuando necesita sustentar carga de trabajo, al reporte de horas y sobretiempo (MA-78). Este wireflow es el que materializa la adaptación de la organización matricial descrita en la sección 3.1.2.1, porque muestra cómo una matriz de colaboradores por días se recorre en móvil por una dimensión a la vez.

**Figura 94:** *Wireflow UG-06, revisión de la asistencia de un área*

![Wireflow UG-06](assets/Chapter-3/wireflow-ug06.png)

*Nota.* Secuencia MA-18, MA-35, MA-36 y MA-78, con la rama de período sin registros. Elaboración propia.

#### 3.1.4.3. Mobile Applications Mock-ups

Las Figuras 95 a 104 presentan los mock-ups de las aplicaciones móviles y muestran la propuesta visual de los principales módulos funcionales.

Los mock-ups aplican sobre los 83 wireframes el sistema de diseño definido en la sección 3.1.1.1 y mantienen la misma codificación MA, de modo que la correspondencia entre estructura y presentación es uno a uno y cualquier cambio se puede rastrear entre ambos artefactos.

Tres decisiones de diseño se aprecian de forma transversal en el conjunto. La primera es el uso restringido del color primario: en cada pantalla existe a lo sumo una acción en Primary, de modo que la jerarquía de acciones se resuelve visualmente sin necesidad de leer. La segunda es que todo estado se comunica mediante un chip que contiene la palabra que lo nombra, lo que hace que la interfaz siga siendo comprensible para un usuario con discromatopsia y en pantallas con reproducción de color deficiente, habituales en la gama de entrada. La tercera es que los listados largos se presentan como tarjetas sobre fondo blanco separadas por 12dp, en lugar de filas con separadores finos, porque el borde de 1dp del color Outline no alcanza el contraste necesario para delimitar contenido por sí solo.

Elaborado en Figma: https://www.figma.com/design/PbZic365b3k2R8h824XkKW/Flowboard-Mobile---Mockups

**Figura 95:** *Mock-ups de acceso, cuenta y pantallas transversales, MA-01 a MA-13 y MA-82*

![Mock-ups de acceso y cuenta](assets/Chapter-3/mockups-iam.png)

*Nota.* Aplicación de la paleta y la tipografía sobre el inicio de sesión único, el cambio obligatorio de contraseña y la hoja inferior de desbloqueo biométrico. Elaboración propia.

**Figura 96:** *Mock-ups de autogestión del perfil, MA-14 a MA-17*

![Mock-ups de autogestión del perfil](assets/Chapter-3/mockups-workspace-colaborador.png)

*Nota.* Inicio del colaborador con los indicadores propios en el nivel superior, perfil, expediente y organigrama del área. Elaboración propia.

**Figura 97:** *Mock-ups de administración de colaboradores y estructura, MA-18 a MA-33 y MA-83*

![Mock-ups de administración de colaboradores](assets/Chapter-3/mockups-workspace-rrhh.png)

*Nota.* Panel de Recursos Humanos, directorio con búsqueda y chips de filtro, alta por pasos, ficha y gestión de áreas y posiciones. Elaboración propia.

**Figura 98:** *Mock-ups de asistencia y control horario, MA-34 a MA-36 y MA-76 a MA-78*

![Mock-ups de asistencia](assets/Chapter-3/mockups-attendance.png)

*Nota.* Chips de estado de asistencia, historial propio, justificación de inasistencia y reportes por área y por colaborador. Elaboración propia.

**Figura 99:** *Mock-ups de solicitudes del colaborador, MA-37 a MA-46*

![Mock-ups de solicitudes del colaborador](assets/Chapter-3/mockups-request-colaborador.png)

*Nota.* Listado con chips de estado, creación por pasos, bloqueo por saldo insuficiente y detalle con la trazabilidad del trámite. Elaboración propia.

**Figura 100:** *Mock-ups de la bandeja del aprobador, MA-47 a MA-51 y MA-79*

![Mock-ups de la bandeja del aprobador](assets/Chapter-3/mockups-request-aprobador.png)

*Nota.* Notificación push, bandeja por aprobar, revisión de la solicitud y hojas inferiores de rechazo y devolución. Elaboración propia.

**Figura 101:** *Mock-ups de administración de solicitudes, MA-52 a MA-56*

![Mock-ups de administración de solicitudes](assets/Chapter-3/mockups-request-rrhh.png)

*Nota.* Vista general con botones segmentados y chips de filtro, catálogo de tipos de solicitud y alta de un tipo con campos configurables. Elaboración propia.

**Figura 102:** *Mock-ups de beneficios y saldo de vacaciones, MA-57 a MA-63 y MA-80*

![Mock-ups de beneficios](assets/Chapter-3/mockups-benefits.png)

*Nota.* Saldo sin conexión con su marca temporal, beneficios del colaborador, catálogo, asignación y ajuste manual con motivo obligatorio. Elaboración propia.

**Figura 103:** *Mock-ups de boletas y estado de pagos, MA-64 a MA-69*

![Mock-ups de boletas](assets/Chapter-3/mockups-payroll.png)

*Nota.* Pantalla de acceso protegido, listado por período, visor con el chip de estado del depósito y carga masiva desde Recursos Humanos. Elaboración propia.

**Figura 104:** *Mock-ups de espacios de trabajo e indicadores ambientales, MA-70 a MA-75 y MA-81*

![Mock-ups de bienestar](assets/Chapter-3/mockups-wellbeing.png)

*Nota.* Indicadores ambientales con chip y texto, configuración de umbrales, vinculación de dispositivo e histórico por métrica. Elaboración propia.

#### 3.1.4.4. Mobile Applications User Flow Diagrams

Las Figuras 105 a 110 presentan los user flow diagrams y describen los recorridos principales que puede realizar cada tipo de usuario.

Los user flows se derivan de los wireflows de la sección 3.1.4.2 y conservan su numeración, de modo que cada UG tiene ambos artefactos. La diferencia entre uno y otro es el nivel de abstracción: el wireflow muestra qué ve el usuario en cada paso, mientras que el user flow muestra qué decide el sistema. Por eso los user flows incorporan los nodos de decisión con sus condiciones, el camino esperado y las rutas alternativas que se activan cuando una regla de negocio bloquea el avance.

Las condiciones representadas en los diagramas no son supuestos de diseño, sino las invariantes declaradas en el modelo de dominio del Capítulo II. La validación de saldo de UG-02 corresponde a la regla del agregado VacationBalance, el bloqueo de cese de UG-05 corresponde a la invariante que impide cesar a un colaborador con subordinados asignados, y el ruteo de UG-04 corresponde a la derivación del aprobador a partir de la relación de jefatura en Workspace. Mantener esa correspondencia es lo que permite que el diseño de interacción y la implementación no se contradigan.

| Código | User goal | Caminos alternativos representados |
| :----: | :---- | :---- |
| UF-01 | Consultar saldo de vacaciones y beneficios | Sin conexión, con datos de la última sincronización |
| UF-02 | Solicitar vacaciones y seguir el estado | Saldo insuficiente, adjunto obligatorio ausente, devolución a revisión, cancelación |
| UF-03 | Consultar y descargar una boleta | Verificación biométrica fallida, dispositivo sin sensor, período sin boletas |
| UF-04 | Resolver una solicitud desde la notificación | Rechazo sin motivo, solicitud ya resuelta por otro, bandeja vacía |
| UF-05 | Registrar un nuevo colaborador | Documento de identidad duplicado, campos obligatorios incompletos, área o posición inexistente |
| UF-06 | Revisar la asistencia de un área | Período sin registros, rango de fechas inválido, área sin colaboradores |

Elaborado en FigJam: https://www.figma.com/board/PL1IkZqE27ejQfWD2XIFny/Flowboard-Mobile---Wireflows-y-User-Flows

**Figura 105:** *User flow UF-01, consulta del saldo de vacaciones y los beneficios*

![User flow UF-01](assets/Chapter-3/userflow-uf01.png)

*Nota.* Nodo de decisión sobre la disponibilidad de conexión y ruta alternativa hacia los datos sincronizados localmente. Elaboración propia.

**Figura 106:** *User flow UF-02, solicitud de vacaciones y seguimiento*

![User flow UF-02](assets/Chapter-3/userflow-uf02.png)

*Nota.* Nodos de validación de saldo y de adjunto obligatorio, con las rutas de devolución a revisión y de cancelación. Elaboración propia.

**Figura 107:** *User flow UF-03, consulta y descarga de una boleta de pago*

![User flow UF-03](assets/Chapter-3/userflow-uf03.png)

*Nota.* Nodo de verificación biométrica con la ruta de respaldo por contraseña y la ruta de período sin boletas. Elaboración propia.

**Figura 108:** *User flow UF-04, resolución de una solicitud desde la notificación*

![User flow UF-04](assets/Chapter-3/userflow-uf04.png)

*Nota.* Nodos de decisión del aprobador y validación del motivo obligatorio en el rechazo. Elaboración propia.

**Figura 109:** *User flow UF-05, registro de un nuevo colaborador*

![User flow UF-05](assets/Chapter-3/userflow-uf05.png)

*Nota.* Validaciones de documento duplicado y de campos obligatorios, con la emisión de la credencial temporal mostrada una sola vez. Elaboración propia.

**Figura 110:** *User flow UF-06, revisión de la asistencia de un área*

![User flow UF-06](assets/Chapter-3/userflow-uf06.png)

*Nota.* Validación del rango de fechas y ruta alternativa hacia el estado vacío cuando el período no tiene registros. Elaboración propia.

#### 3.1.4.5. Mobile Applications Prototyping

La Figura 111 presenta el prototipo navegable de las aplicaciones móviles y permite observar la interacción entre las pantallas diseñadas.

El prototipo navegable reproduce los seis user flows de la sección anterior con simulación de interacción y navegación. Los criterios que guiaron las decisiones de interacción son cuatro, y los tres primeros se desprenden directamente del sistema de navegación definido en la sección 3.1.2.5.

El primero es que la transición entre destinos de la barra inferior es inmediata y sin animación de desplazamiento lateral, porque esos cinco destinos son hermanos y no guardan relación de profundidad entre sí. El segundo es que la entrada a una pantalla de detalle sí se anima como avance y el retroceso como retirada, de modo que la animación comunica la profundidad en la que el usuario se encuentra. El tercero es que toda decisión puntual se resuelve en una hoja inferior que se desliza desde el borde inferior, manteniendo la pantalla previa visible y atenuada detrás, lo que permite al usuario cancelar sin perder el contexto. El cuarto es que los tiempos de espera se representan con contenido esqueleto en lugar de un indicador de carga centrado, porque sobre conexiones intermitentes el esqueleto comunica qué va a aparecer y reduce la percepción de demora.

El prototipo se construyó en Figma sobre los mock-ups, conectando las 83 pantallas según las rutas de los user flows, e incluye tanto los caminos esperados como las rutas alternativas por regla de negocio.

Elaborado en Figma: https://www.figma.com/design/RBVdavhWuchp0u7GVx6m7I/Flowboard-Mobile---Prototipo

**Figura 111:** *Conexiones del prototipo navegable de la aplicación móvil en Figma*

![Conexiones del prototipo navegable](assets/Chapter-3/prototipo-conexiones.png)

*Nota.* Pantallas del prototipo conectadas según las rutas de los user flows. Elaboración propia.

**Prototipo de la aplicación**

**Figura 112:** *Captura del video de demostración del prototipo de la aplicación nativa*

![Captura del video del prototipo de la aplicación nativa](assets/Chapter-3/prototipo-nativa-video.png)

*Nota.* Demostración de los recorridos UG-01 a UG-06 sobre el prototipo de la aplicación nativa. Elaboración propia.

Enlace del video: https://upcedupe-my.sharepoint.com/:v:/g/personal/u202412270_upc_edu_pe/IQBgfOGMxH1wSr0UULfjUJYbAT5UvLRQwVWrbpoBJTIHLhI?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=GKF2Uk

<div style="page-break-after: always;"></div>

# Capítulo IV: Product Implementation & Validation

## 4.1. Software Configuration Management

En esta sección se establecen las decisiones y convenciones que el equipo aplica para mantener la consistencia de Flowboard durante todo su ciclo de vida. La solución está formada por tres productos que se versionan, construyen y despliegan de forma independiente: el Landing Page, el RESTful API y la aplicación móvil nativa para Android. Las secciones siguientes describen las herramientas que usa cada integrante, la organización de los repositorios, las convenciones de código y la configuración de despliegue de cada producto.

### 4.1.1. Software Development Environment Configuration

Para el Sprint 1 el equipo configuró un entorno de trabajo común que cubre las actividades de gestión del proyecto, diseño de la experiencia, desarrollo, pruebas, despliegue y documentación. Las herramientas se eligieron respetando las restricciones tecnológicas del curso declaradas en el Capítulo I.

**Project Management y Requirements Management.** El Product Backlog y el tablero del Sprint se gestionan en Trello, donde cada User Story tiene su tarjeta con los criterios de aceptación y los tasks derivados. La coordinación diaria del equipo se realiza por Discord, que también se utiliza para las reuniones de Sprint Planning, Sprint Review y Sprint Retrospective.

**Product UX/UI Design.** Los User Personas, Empathy Maps y Journey Maps se elaboraron en UXPressia. Los wireframes, mock-ups y el prototipo navegable de la aplicación y del Landing Page se construyeron en Figma, y los wireflows y user flows en FigJam. Los diagramas de arquitectura de C4 Model se elaboraron con Structurizr DSL y los diagramas de clases y de base de datos con PlantUML.

**Software Development.** Cada producto tiene su propio entorno:

- *Landing Page:* se desarrolla en Visual Studio Code con HTML5, CSS3 y JavaScript sin frameworks, con un motor de internacionalización propio para inglés y español.
- *RESTful API:* se desarrolla en IntelliJ IDEA o Visual Studio Code con Java 25 (Eclipse Temurin), Spring Boot 4.0.8, Spring Data JPA, Bean Validation y springdoc-openapi 3.0.3. El proyecto se construye con el Maven Wrapper incluido en el repositorio, por lo que no requiere instalar Maven. En desarrollo se usa MySQL 8 local, administrado desde MySQL Workbench.
- *Aplicación móvil nativa:* se desarrolla en Android Studio con Kotlin 2.4.20 y Jetpack Compose (Compose BOM 2026.09.00, Material 3 1.4.0). La arquitectura usa Hilt para inyección de dependencias, Retrofit 3 con Gson y OkHttp para consumir el API, Navigation Compose con rutas tipadas, Room y DataStore para el almacenamiento local, y Android Gradle Plugin 9.4.1 con Kotlin integrado. Las pruebas se ejecutan sobre el emulador de Android Studio (Pixel 10, API 37) y sobre dispositivos físicos.
- *Aplicación móvil multiplataforma (desde el Sprint 2):* se desarrolla en Visual Studio Code o Android Studio con Flutter 3.44 (canal stable) y Dart 3.13. Sigue la misma arquitectura por bounded context de la aplicación nativa, con view models basados en `ChangeNotifier`, `get_it` para inyección de dependencias y `http` para consumir el API. Los paquetes principales son `flutter_secure_storage` para guardar la sesión, `local_auth` para la verificación biométrica, `file_picker` y `path_provider` para los archivos, `url_launcher` para abrir enlaces e `intl` para formatos de fecha y moneda.

En el Sprint 2 el RESTful API incorporó Spring Security con autenticación por tokens JWT para el bounded context IAM y Flyway para versionar los cambios del esquema de la base de datos.

**Software Testing.** Las pruebas unitarias del API se escriben con JUnit 5 y las de la aplicación con JUnit 4, ambas incluidas en las dependencias de cada proyecto. Los endpoints se prueban de forma manual desde Swagger UI con datos de muestra.

**Software Deployment.** El Landing Page se publica en GitHub Pages. El API se empaqueta en una imagen Docker y se despliega como Web Service en Render, conectado a una instancia gestionada de MySQL en Aiven. La distribución de la aplicación a los usuarios de prueba mediante Firebase App Distribution queda prevista para el Sprint 2.

**Software Documentation.** El informe del proyecto se redacta en Markdown dentro de su propio repositorio de GitHub. El API se documenta con OpenAPI Specification a través de Swagger UI, y cada repositorio de código incluye un README.

**Tabla 1:** *Productos y herramientas del entorno de desarrollo*

| Actividad | Producto | Propósito en el proyecto | Tipo | Ruta de referencia / descarga |
| :---- | :---- | :---- | :----: | :---- |
| Project Management | Trello | Product Backlog y tablero del Sprint | SaaS | https://trello.com |
| Project Management | Discord | Reuniones del equipo y coordinación diaria | SaaS / Local | https://discord.com/download |
| Requirements Management | Trello | User Stories con criterios de aceptación | SaaS | https://trello.com |
| Product UX/UI Design | Figma | Wireframes, mock-ups y prototipo navegable | SaaS | https://www.figma.com |
| Product UX/UI Design | FigJam | Wireflows y user flows | SaaS | https://www.figma.com/figjam |
| Product UX/UI Design | UXPressia | User Personas, Empathy Maps y Journey Maps | SaaS | https://uxpressia.com |
| Software Development | Structurizr | Diagramas de C4 Model con Structurizr DSL | SaaS | https://structurizr.com |
| Software Development | PlantUML | Diagramas de clases y de base de datos | Local | https://plantuml.com/download |
| Software Development | Visual Studio Code | Desarrollo del Landing Page y edición del informe | Local | https://code.visualstudio.com/download |
| Software Development | IntelliJ IDEA Community | Desarrollo del RESTful API | Local | https://www.jetbrains.com/idea/download |
| Software Development | Eclipse Temurin JDK 25 | Compilación y ejecución del API | Local | https://adoptium.net |
| Software Development | Android Studio | Desarrollo de la aplicación nativa en Kotlin | Local | https://developer.android.com/studio |
| Software Development | Flutter SDK 3.44 (Dart 3.13) | Desarrollo de la aplicación multiplataforma (Sprint 2) | Local | https://docs.flutter.dev/get-started/install |
| Software Development | Flyway | Migraciones versionadas del esquema de la base de datos (Sprint 2) | Local (dependencia) | https://documentation.red-gate.com/flyway |
| Software Development | MySQL Community Server 8 | Base de datos local de desarrollo | Local | https://dev.mysql.com/downloads/mysql |
| Software Development | MySQL Workbench | Administración de la base de datos local y en la nube | Local | https://dev.mysql.com/downloads/workbench |
| Source Code Management | Git | Control de versiones | Local | https://git-scm.com/downloads |
| Source Code Management | GitHub | Repositorios de la organización Performily-Mobile | SaaS | https://github.com/Performily-Mobile |
| Source Code Management | GitHub Desktop | Cliente gráfico de Git | Local | https://desktop.github.com |
| Software Testing | JUnit 5 / JUnit 4 | Pruebas unitarias del API y de la aplicación | Local (dependencia) | https://junit.org |
| Software Testing | flutter_test | Pruebas de la aplicación multiplataforma | Local (dependencia) | https://api.flutter.dev/flutter/flutter_test/ |
| Software Testing | Swagger UI | Prueba manual de los endpoints | SaaS (embebido en el API) | https://swagger.io/tools/swagger-ui |
| Software Deployment | GitHub Pages | Publicación del Landing Page | SaaS | https://pages.github.com |
| Software Deployment | Docker | Imagen del API para su despliegue | Local | https://www.docker.com/products/docker-desktop |
| Software Deployment | Render | Hosting del API como Web Service | SaaS | https://render.com |
| Software Deployment | Aiven for MySQL | Base de datos MySQL gestionada | SaaS | https://aiven.io/mysql |
| Software Deployment | Firebase App Distribution | Distribución del APK a usuarios de prueba (desde el Sprint 3) | SaaS | https://firebase.google.com/products/app-distribution |
| Software Documentation | OpenAPI / springdoc | Documentación del API | Local (dependencia) | https://springdoc.org |
| Software Documentation | Markdown en GitHub | Informe del proyecto y README de cada repositorio | SaaS | https://github.com/Performily-Mobile/performily-mobile-report |

*Nota.* Elaboración propia.

### 4.1.2. Source Code Management

El equipo utiliza GitHub como plataforma y Git como sistema de control de versiones. Todos los repositorios pertenecen a la organización **Performily-Mobile**, de modo que cada integrante trabaja con permisos de escritura sobre los mismos proyectos y los aportes quedan registrados a nombre de su autor.

**Tabla 2:** *Repositorios de los productos de Flowboard*

| Producto | Repositorio | Contenido |
| :---- | :---- | :---- |
| Landing Page | https://github.com/Performily-Mobile/flowboard-mobile-landing-page | Sitio público en HTML5, CSS3 y JavaScript |
| RESTful API (Web Services) | https://github.com/Performily-Mobile/flowboard-mobile-service | Proyecto Spring Boot con sus pruebas en `src/test` |
| Aplicación móvil nativa | https://github.com/Performily-Mobile/flowboard-mobile-native-application | Proyecto Android en Kotlin y Jetpack Compose con sus pruebas en `app/src/test` |
| Aplicación móvil multiplataforma | https://github.com/Performily-Mobile/flowboard-mobile-multiplatform-application | Proyecto Flutter en Dart, iniciado en el Sprint 2 |
| Informe | https://github.com/Performily-Mobile/performily-mobile-report | Informe del Trabajo Final en Markdown |

*Nota.* Elaboración propia.

**Workflow de control de versiones: GitFlow**

El equipo aplica GitFlow (Driessen, 2010) en los tres repositorios de código, con las siguientes ramas:

- **`main`:** contiene únicamente versiones estables y listas para producción. Cada merge a `main` corresponde a una versión publicada y se etiqueta con su número de versión. GitHub Pages y Render toman el código desde esta rama.
- **`develop`:** es la rama de integración. Todas las funcionalidades terminadas se integran aquí antes de pasar a una versión.
- **Feature branches:** cada funcionalidad se desarrolla en su propia rama, creada desde `develop` e integrada de vuelta mediante pull request revisado por al menos otro integrante. Como el código está organizado por bounded context, en el API y en la aplicación cada bounded context tiene su rama de funcionalidad con el nombre del contexto en minúsculas: `workspace`, `attendance`, `request`, `benefits`, `payroll` y `wellbeing`. En el Landing Page las ramas llevan el prefijo `landing-` seguido de la sección en kebab-case, por ejemplo `landing-hero` o `landing-footer-legal`. A partir del Sprint 2 las nuevas ramas usan el prefijo `feature/`, por ejemplo `feature/iam` o `feature/landing-video`, para distinguirlas de las ramas de release y hotfix.
- **Release branches:** se crean desde `develop` con el nombre `release/<versión>`, por ejemplo `release/1.0.0`. En ellas solo se corrigen errores y se actualiza la versión; al terminar se integran en `main`, donde se crea el tag, y también en `develop`.
- **Hotfix branches:** se crean desde `main` con el nombre `hotfix/<descripción-corta>`, por ejemplo `hotfix/payslips-tab-crash`. Al terminar la corrección se integran en `main` y en `develop` para que el arreglo no se pierda.

**Semantic Versioning**

Las versiones siguen Semantic Versioning 2.0.0 con el formato `MAJOR.MINOR.PATCH`. `MAJOR` aumenta cuando un cambio rompe la compatibilidad, por ejemplo un cambio en el contrato de un endpoint que la aplicación ya consume; `MINOR` aumenta cuando se agregan funcionalidades compatibles, como un nuevo bounded context; y `PATCH` aumenta con correcciones que no cambian el comportamiento esperado. Durante el desarrollo inicial las versiones empiezan en `0.y.z`; la primera versión completa que se entregue a los usuarios de prueba será la `1.0.0`. En la aplicación Android el número se registra en `versionName` y cada compilación distribuida incrementa `versionCode`.

**Conventional Commits**

Los mensajes de commit siguen la especificación Conventional Commits 1.0.0 con el formato:

```
<tipo>(<alcance>): <descripción en imperativo, en inglés y en minúsculas>
```

- **Tipos:** `feat` (nueva funcionalidad), `fix` (corrección), `refactor` (cambio de código sin cambiar el comportamiento), `test` (pruebas), `docs` (documentación), `style` (formato), `build` (dependencias o compilación), `chore` (mantenimiento) y `ci` (integración continua).
- **Alcance:** el bounded context o la sección afectada, por ejemplo `workspace`, `benefits`, `navigation`, `core` o `hero`.
- **Ejemplos reales del Sprint 1:** `feat(benefits): add domain model with benefit assignment and vacation balance aggregates`, `fix(workspace): validate partial addresses and block termination when subordinates check fails`, `build: add springdoc openapi and pluralize dependencies`.

### 4.1.3. Source Code Style Guide & Conventions

**Convenciones generales**

- Todo el código se escribe en inglés: nombres de clases, funciones, variables, archivos, endpoints, tablas y comentarios técnicos. Los textos que ve el usuario están en español y se separan del código mediante archivos de recursos o constantes de presentación.
- Los nombres revelan la intención y se evitan las abreviaturas ambiguas (`registerEmployee` y no `regEmp`).
- Se respeta el Ubiquitous Language definido en el Capítulo II: las clases del dominio usan los mismos términos del negocio, por ejemplo `Employee`, `VacationBalance`, `BenefitAssignment`, `Office` o `MetricThreshold`.
- La sangría es de cuatro espacios en Java y Kotlin y de dos espacios en HTML, CSS, JavaScript y Dart. Los archivos terminan con una línea vacía.

**Landing Page: HTML5, CSS3 y JavaScript**

- *HTML:* se sigue la Google HTML/CSS Style Guide y las recomendaciones de W3Schools “HTML Style Guide and Coding Conventions”: etiquetas y atributos en minúsculas, valores entre comillas dobles, estructura semántica (`header`, `nav`, `main`, `section`, `footer`), jerarquía de encabezados H1 a H3 y atributo `alt` en todas las imágenes informativas.
- *CSS:* clases en kebab-case, variables CSS para los tokens del sistema de diseño (colores, tipografía Inter y escala de espaciado) y diseño mobile-first con media queries.
- *JavaScript:* se sigue la Google JavaScript Style Guide: `camelCase` para variables y funciones, `PascalCase` para clases, `const` y `let` en lugar de `var`, y punto y coma al final de cada sentencia.

**RESTful API: Java y Spring Boot**

- Se sigue la Google Java Style Guide: `PascalCase` para clases, `camelCase` para métodos y atributos y `UPPER_SNAKE_CASE` para constantes.
- La estructura de paquetes respeta las capas del Domain-Driven Design en cada bounded context: `domain` (model, aggregates, entities, valueobjects, commands, queries, events, services, repositories), `application` (command y query services, ACL, event handlers), `infrastructure` (persistencia JPA) e `interfaces` (REST controllers, resources y assemblers).
- Los value objects y los resources se implementan como `record` de Java. Los commands se nombran con verbo en infinitivo (`AssignBenefitCommand`), las queries con `Get…Query` y los eventos en pasado (`BenefitDeliveredEvent`).
- Los endpoints siguen las convenciones de RESTful API: recursos en plural y kebab-case bajo `/api/v1` (`/benefit-types`, `/vacation-balances`), verbos HTTP según la operación y acciones de cambio de estado como subrecursos con `PATCH` o `POST` (`/requests/{id}/approve`).
- Las tablas se nombran en snake_case y plural mediante la estrategia `SnakeCaseWithPluralizedTablePhysicalNamingStrategy`.
- Los errores se devuelven con una estructura única (`code`, `message`, `details`) y los mensajes se internacionalizan con `messages.properties` y `messages_es.properties`.
- Se toman como referencia las guías “Spring Boot Features” para la configuración por perfiles (`dev` y `prod`).

**Aplicación móvil nativa: Kotlin y Jetpack Compose**

- Se siguen las Kotlin Coding Conventions oficiales y la Android Kotlin Style Guide: `PascalCase` para clases y funciones `@Composable`, `camelCase` para funciones y propiedades, y `UPPER_SNAKE_CASE` para constantes.
- Cada bounded context es un paquete dentro de `features` con las capas `domain` (entity, valueobject, repository), `application` (usecase), `infrastructure` (remote, mapper, repository, di) y `presentation` (state, viewmodel, ui/components, ui/screens, ui/navigation). Lo común vive en `core` (designsystem, network, navigation, session).
- Sufijos por responsabilidad: `…Screen`, `…ViewModel`, `…UiState`, `…UseCase`, `…Repository` / `…RepositoryImpl`, `…Service` (Retrofit), `…Dto` y `…Mapper`.
- Los casos de uso exponen `suspend operator fun invoke` y devuelven `Result<T>`. Los ViewModels publican un único `StateFlow<…UiState>` inmutable.
- Las rutas de navegación son objetos o data classes `@Serializable` con sufijo `Route`, y cada bounded context registra su propio `NavGraph`.
- Los colores, la tipografía y los íconos se toman del sistema de diseño de `core/designsystem`, que replica los tokens de Figma; no se escriben colores sueltos dentro de las pantallas.

**Aplicación móvil multiplataforma: Dart y Flutter**

- Se siguen las guías Effective Dart y las reglas de `flutter_lints`, configuradas en `analysis_options.yaml`: `UpperCamelCase` para clases y widgets, `lowerCamelCase` para variables, funciones y constantes, y `snake_case` para los nombres de archivo. La sangría es de dos espacios.
- Cada bounded context es una carpeta dentro de `lib/features` con las mismas capas de la aplicación nativa: `domain` (entity, valueobject, repository), `application` (usecase), `infrastructure` (remote, mapper, repository, local, acl, di) y `presentation` (state, viewmodel, ui/screens, ui/components, ui/navigation). El código compartido vive en `lib/core` (designsystem, di, domain, navigation, network, session y viewmodel).
- Sufijos por responsabilidad, equivalentes a los de la aplicación nativa: `…Screen`, `…ViewModel`, `…UiState`, `…UseCase`, `…Repository` / `…RepositoryImpl`, `…Service`, `…Dto` y `…Mapper`, con archivos como `my_payslips_screen.dart` o `get_my_payslips_use_case.dart`.
- Los colores, la tipografía, los espaciados y los componentes se toman de `lib/core/designsystem`; las pantallas no definen estilos sueltos.

**Gherkin**

Los archivos `.feature` siguen “Gherkin Conventions for Readable Specifications”: un `Feature` por User Story, escenarios con nombre descriptivo, pasos `Given-When-Then` en tercera persona y tablas `Examples` para los casos con datos variables.

### 4.1.4. Software Deployment Configuration

En esta sección se describen los pasos para desplegar cada producto a partir de su repositorio. El diagrama siguiente resume el recorrido de cada uno en cuatro etapas: el repositorio en GitHub, la construcción, el alojamiento o la distribución, y la ejecución en producción. El Landing Page se publica en GitHub Pages, el RESTful API se construye como imagen Docker y se ejecuta en Render conectado a MySQL en Aiven, y la aplicación nativa se genera como APK firmado para instalarla en un dispositivo Android, y su distribución a los testers mediante Firebase App Distribution queda prevista para el Sprint 2. El diagrama complementa el Deployment Diagram de C4 Model de la sección 2.5.3.3, que muestra la misma infraestructura sin el recorrido desde el código.

**Figura 113:** *Deployment Diagram de Flowboard*

![Deployment Diagram de Flowboard](assets/Chapter-4/deployment-pipeline.png)

 *Nota.* Recorrido de despliegue de cada producto, desde su repositorio en GitHub hasta el ambiente de producción. Desde el Sprint 3 la aplicación Flutter se distribuye a los usuarios de prueba mediante Firebase App Distribution. Elaboración propia.

**Landing Page en GitHub Pages**

1. En el repositorio `flowboard-mobile-landing-page`, ir a *Settings › Pages*.
2. En *Build and deployment* seleccionar *Deploy from a branch*, la rama `main` y la carpeta raíz (`/`).
3. Cada vez que se integra un cambio en `main`, GitHub Pages vuelve a publicar el sitio de forma automática.
4. El sitio queda disponible en https://performily-mobile.github.io/flowboard-mobile-landing-page/.

**RESTful API en Render con base de datos en Aiven**

1. *Base de datos:* crear un servicio *Aiven for MySQL* y una base de datos `flowboard`. Aiven entrega el host, el puerto, el usuario y la contraseña, y exige conexión SSL. Como Aiven activa `sql_require_primary_key`, todas las tablas deben tener llave primaria.
2. *Imagen:* el repositorio incluye un `Dockerfile` de dos etapas. La primera usa `eclipse-temurin:25-jdk` para compilar el proyecto con `./mvnw clean package -DskipTests`; la segunda copia el `.jar` sobre `eclipse-temurin:25-jre` y lo ejecuta con `java -XX:MaxRAMPercentage=75 -jar app.jar`.
3. *Servicio:* en Render crear un *Web Service* conectado al repositorio `flowboard-mobile-service`, con runtime *Docker* y rama `main`.
4. *Variables de entorno:* configurar `SPRING_PROFILES_ACTIVE=prod` y las credenciales de la base de datos: `DATABASE_URL` (URL JDBC completa de Aiven con `sslMode=REQUIRED`), `DATABASE_USER` y `DATABASE_PASSWORD`, que `application-prod.properties` lee con la sintaxis `${...}`. Las credenciales nunca se escriben en los archivos de propiedades del repositorio. Render asigna la variable `PORT`, que el API usa con `server.port=${PORT:8080}`.
5. *Esquema:* el perfil `prod` usa `spring.jpa.hibernate.ddl-auto=validate`, por lo que el esquema debe existir antes del primer despliegue. Se crea ejecutando una vez el API con el perfil `dev` contra la base de Aiven, o con el script SQL del proyecto.
6. *Seguridad (desde el Sprint 2):* configurar además `IAM_JWT_SECRET`, el secreto con el que se firman los tokens JWT, e `IAM_JWT_TTL_SECONDS`, su tiempo de vida en segundos (8 horas si no se define). El secreto no se guarda en el repositorio.
7. *Migraciones (desde el Sprint 2):* al iniciar, Flyway aplica las migraciones pendientes con `baseline-on-migrate`, de modo que el esquema que ya existía en Aiven se toma como versión base y los cambios nuevos quedan versionados antes de que Hibernate valide el esquema.
8. *Verificación:* al terminar el despliegue, la raíz del servicio redirige a Swagger UI y `/health` responde el estado del API.

**Aplicación móvil multiplataforma**

1. Instalar el Flutter SDK 3.44 o superior y ejecutar `flutter pub get` en la raíz del repositorio `flowboard-mobile-multiplatform-application`.
2. El cliente HTTP (`lib/core/network/api_client.dart`) apunta por defecto al API desplegado en `https://flowboard-mobile-service.onrender.com/api/v1/`.
3. Generar el instalable de Android con `flutter build apk --release`; el archivo queda en `build/app/outputs/flutter-apk/`.
4. *Firebase App Distribution (desde el Sprint 3):* en la consola de Firebase crear un proyecto, agregar una aplicación Android con el paquete `com.performily.flowboard` (el `applicationId` de `android/app/build.gradle.kts`) y abrir *Release & Monitor › App Distribution*.
5. Subir el archivo `app-release.apk` generado en el paso 3 y escribir las notas de la versión.
6. En *Testers & Groups* crear el grupo de testers de la validación, agregar sus correos y distribuir la versión a ese grupo. Cada tester recibe un correo con el enlace para instalar la aplicación en su celular Android.
7. Para una nueva versión se aumenta `version` en `pubspec.yaml`, se vuelve a ejecutar `flutter build apk --release` y se sube el nuevo APK.


## 4.2. Landing Page & Mobile Application Implementation

En esta sección se presenta el avance de la implementación, las pruebas, la documentación y el despliegue de los productos de Flowboard, organizado por Sprint.

### 4.2.1. Sprint 1

#### 4.2.1.1. Sprint Planning 1

El Sprint 1 tuvo como propósito pasar del diseño elaborado en los Capítulos II y III a una primera versión funcional de los tres productos. En la reunión de planificación el equipo acordó priorizar el Landing Page, que debía estar desplegado para el TB1, y los seis bounded contexts del núcleo del negocio tanto en el RESTful API como en la aplicación nativa, dejando para el Sprint 2 el bounded context IAM, la aplicación cross-platform en Flutter y la distribución de la aplicación por Firebase.

**Tabla 3:** *Sprint Planning 1*

| Sprint # | Sprint 1 |
| :---- | :---- |
| **Sprint Planning Background** | |
| Date | 2026-09-26 |
| Time | 09:00 PM |
| Location | Discord (virtual) |
| Prepared By | Vasquez Llave, Oscar Lizandro |
| Attendees (to planning meeting) | Ávila De La Cruz, Darío Fabián / Diaz Villalba, Diego Alonso / Esquicha Alcántara, Diego Alonso / Galvez Meza, Salym Pool / Vasquez Llave, Oscar Lizandro |
| Sprint 0 Review Summary | Al ser el primer Sprint de implementación, no hay un incremento de software previo. El insumo es el AV1, que dejó listos el Product Backlog priorizado (68 ítems y 198 Story Points), los siete bounded contexts modelados con sus diagramas de clases y de base de datos, el diagrama de despliegue y el prototipo navegable de 83 pantallas en Figma. El feedback del docente sobre el AV1 se centró en mantener la trazabilidad entre User Stories, bounded contexts y pantallas. |
| Sprint 0 Retrospective Summary | Durante el AV1 cada integrante asumió secciones completas del informe, lo que dio claridad sobre las responsabilidades, pero algunas secciones se integraron tarde y requirieron revisión de último momento. Para la implementación se acordó que cada integrante lidere uno o dos bounded contexts de punta a punta (API y aplicación), que cada bounded context tenga su propia rama y que la integración en `develop` se haga mediante pull requests revisados. |
| **Sprint Goal & User Stories** | |
| Sprint 1 Goal | *Our focus is on* publicar el Landing Page de Flowboard y entregar una primera versión de la aplicación nativa conectada a un RESTful API desplegado, con la gestión de colaboradores, asistencia, solicitudes, beneficios y vacaciones, boletas de pago y bienestar laboral. *We believe it delivers* al personal de Recursos Humanos y a los colaboradores un único lugar en su celular para registrar y consultar su información laboral y sus trámites, sin depender de archivos de Excel ni de canales paralelos. *This will be confirmed when* un visitante del Landing Page identifique la propuesta de valor de su segmento y llegue al llamado a la acción en menos de un minuto, y un usuario de Recursos Humanos complete desde la aplicación el registro de un colaborador, la asignación de un beneficio y la revisión de los indicadores de un espacio contra el API desplegado. |
| Sprint 1 Velocity | 168 Story Points |
| Sum of Story Points | 168 Story Points (58 ítems: US08-US35, US37-US57, TS01, TS03, TS05, TS06 y SP01-SP05) |

*Nota.* Elaboración propia.

#### 4.2.1.2. Aspect Leaders and Collaborators

Los aspectos del Sprint 1 corresponden a los productos y bounded contexts que entraron en el alcance: el Landing Page, los seis bounded contexts implementados en el API y en la aplicación, y el despliegue. Cada bounded context tiene un líder que lo implementa de punta a punta, desde el modelo de dominio del API hasta las pantallas de la aplicación, y el resto del equipo colabora con la revisión de los pull requests y la integración en `develop`. Esta distribución es la misma que se refleja en las tareas del Sprint Backlog 1.

**Tabla 4:** *Leadership-and-Collaboration Matrix del Sprint 1*

| Team Member (Last Name, First Name) | GitHub Username | Landing Page | Workspace | Attendance | Request | Benefits | Payroll | Wellbeing | Deployment |
| :---- | :---- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Ávila De La Cruz, Darío Fabián | Darioout7 | C | C | L | C | C | C | C | C |
| Diaz Villalba, Diego Alonso | DiazVillalbaDiego | C | C | C | L | C | C | C | L |
| Esquicha Alcántara, Diego Alonso | DiegoEsquich | C | C | C | C | C | L | C | C |
| Galvez Meza, Salym Pool | SalymGalvez21 | C | C | C | C | L | C | L | C |
| Vasquez Llave, Oscar Lizandro | oscarlizandro | L | L | C | C | C | C | C | C |

*Nota.* L = Leader, C = Collaborator. Elaboración propia.

#### 4.2.1.3. Sprint Backlog 1

La Figura 114 presenta el Sprint Backlog 1, donde se visualizan las historias y tareas seleccionadas para el incremento desarrollado durante el sprint.

El objetivo del Sprint 1 fue publicar el Landing Page y construir la primera versión de la aplicación nativa sobre el RESTful API, cubriendo los Epics EP02 a EP08 y las Technical Stories y Spikes que sostienen el despliegue. Las User Stories se descompusieron en tasks por capa (API y aplicación) y se asignaron según la matriz de líderes. El tablero del Sprint se gestionó en Trello.

**Figura 114:** *Tablero del Sprint 1 en Trello*

![Tablero del Sprint 1 en Trello](assets/Chapter-4/sprint1-backlog-trello.png)

*Nota.* Tablero Sprint Backlog 1 - Moviles en Trello con las columnas To Do, In Process y Done. Elaboración propia.

Enlace del tablero: https://trello.com/b/7W5MS9x6/sprint-backlog-1-moviles

**Tabla 5:** *Sprint Backlog 1*

| User Story Id | User Story Title | Task Id | Task Title | Description | Estimation (Hours) | Assigned To | Status |
| :----: | :---- | :----: | :---- | :---- | :----: | :---- | :----: |
| US52 | Sección principal con propuesta de valor | T01 | Estructura base, tokens de diseño e i18n | Crear index.html, variables CSS del sistema de diseño y el motor de traducciones. | 3 | Oscar | Done |
| US52 | Sección principal con propuesta de valor | T02 | Hero con mockup del dispositivo | Implementar la sección principal con la propuesta de valor, el mockup y los sectores objetivo. | 3 | Oscar | Done |
| US53 | Llamados a la acción por segmento | T03 | Sección de segmentos por rol | Implementar las dos experiencias (RR.HH. y colaborador) con su llamado a la acción y el acceso único. | 3 | Oscar | Done |
| US54 | Presentación de funcionalidades | T04 | Comparativa antes/después y métricas | Implementar el bloque de beneficios medibles con la comparación antes y después. | 2 | Oscar | Done |
| US54 | Presentación de funcionalidades | T05 | Funcionalidades, módulos e integraciones | Presentar los siete módulos del producto y sus integraciones. | 3 | Oscar | Done |
| US55 | Cambio de idioma del sitio | T06 | Selector de idioma en el header | Agregar el selector inglés/español en el header y el menú móvil, conservando la preferencia elegida. | 3 | Oscar | Done |
| US56 | Acceso a términos y política de privacidad | T07 | Footer y páginas legales | Crear terms.html y privacy.html y enlazarlas desde el footer. | 3 | Oscar | Done |
| US57 | Navegación accesible del sitio | T08 | Navegación por teclado y semántica | Asegurar la jerarquía H1-H3, el foco visible y el texto alternativo; corregir el salto de línea del menú. | 2 | Oscar | Done |
| US57 | Navegación accesible del sitio | T09 | Testimonios, FAQ y cierre | Implementar testimonios, preguntas frecuentes y el llamado a la acción final. | 2 | Oscar | Done |
| US08 | Registro de un nuevo colaborador | T10 | Modelo de dominio y capa de aplicación (API) | Agregado Employee, value objects del shared kernel, commands, queries y servicios de aplicación. | 6 | Oscar | Done |
| US08 | Registro de un nuevo colaborador | T11 | Persistencia y endpoints REST (API) | Entidades JPA, adaptadores de repositorio, resources, assemblers y EmployeesController. | 5 | Oscar | Done |
| US08 | Registro de un nuevo colaborador | T12 | Pantalla de registro en dos pasos (app) | RegisterEmployeeScreen con datos personales y contrato/asignación, conectada al API. | 5 | Oscar | Done |
| US09 | Gestión del catálogo de áreas | T13 | Endpoints de áreas (API) | Crear, listar, actualizar, activar y desactivar áreas. | 3 | Oscar | Done |
| US09 | Gestión del catálogo de áreas | T14 | Pantalla de áreas y posiciones (app) | OrganizationScreen con pestañas, hojas de creación y desactivación de área. | 4 | Oscar | Done |
| US10 | Asignación de área y posición | T15 | Job assignments (API y app) | Endpoint de asignaciones de puesto y hoja de reasignación en la ficha del colaborador. | 4 | Oscar | Done |
| US11 | Asignación del jefe directo | T16 | Jefe directo (API y app) | Endpoints PUT/DELETE direct-manager y selección del jefe al registrar o reasignar. | 3 | Oscar | Done |
| US12 | Consulta del organigrama general | T17 | Organigrama (API y app) | Endpoint organization-chart y OrganizationChartScreen. | 5 | Oscar | Done |
| US13 | Consulta del organigrama por área | T18 | Filtro por área del organigrama (app) | Navegación al organigrama de un área y resaltado del colaborador. | 2 | Oscar | Done |
| US14 | Actualización de datos del colaborador | T19 | Edición de datos personales (API y app) | PUT /employees/{id} y EditPersonalDataScreen con validación de dirección parcial. | 4 | Oscar | Done |
| US15 | Cese de un colaborador | T20 | Registro de cese (API y app) | PATCH terminate, hoja de cese y bloqueo cuando tiene subordinados. | 4 | Oscar | Done |
| US16 | Reincorporación de un colaborador | T21 | Reincorporación (API y app) | PATCH reinstate y hoja de reincorporación. | 2 | Oscar | Done |
| US17 | Carga de documentos del expediente | T22 | Documentos del expediente (API y app) | Endpoints de documentos y hoja de carga con almacenamiento local del archivo. | 4 | Oscar | Done |
| US18 | Consulta del expediente documental | T23 | Mi expediente (app) | MyRecordScreen con la lista de documentos del colaborador. | 2 | Oscar | Done |
| US19 | Consulta del perfil laboral propio | T24 | Mi perfil (app) | MyProfileScreen con datos personales, laborales y jerarquía. | 2 | Oscar | Done |
| US20 | Búsqueda y filtrado de colaboradores | T25 | Búsqueda y filtros (API y app) | Búsqueda por nombre/DNI y filtros por área, estado y posición en EmployeesScreen. | 4 | Oscar | Done |
| US21 | Procesamiento de marcaciones | T26 | Modelo de dominio de asistencia (API) | Value objects, entidades, agregados, commands, queries y eventos de Attendance. | 6 | Darío | Done |
| US21 | Procesamiento de marcaciones | T27 | Servicios, infraestructura y conexión con Workspace (API) | Servicios de aplicación, persistencia JPA, ACL a Workspace y tarea programada. | 5 | Darío | Done |
| US21 | Procesamiento de marcaciones | T28 | Registro de marcaciones (app) | Envío de la marcación desde la app y consumo del endpoint /attendance/punches. | 3 | Darío | Done |
| US22 | Consulta del historial de asistencia propio | T29 | Mi asistencia (app) | MyAttendanceScreen y AttendanceRecordsScreen con el historial del colaborador. | 3 | Darío | Done |
| US23 | Consulta de asistencia por colaborador | T30 | Asistencia de un colaborador (app) | AttendanceEmployeeScreen con rango de fechas y justificación. | 3 | Darío | Done |
| US24 | Reporte de asistencia por área | T31 | Asistencia por área (app) | AttendanceAreaScreen con filtro por estado. | 3 | Darío | Done |
| US25 | Reporte de horas trabajadas y sobretiempo | T32 | Horas trabajadas (API y app) | Endpoint de reporte de horas y AttendanceHoursScreen. | 4 | Darío | Done |
| US26 | Catálogo de tipos de solicitud | T33 | Tipos de solicitud (API) | Agregado RequestType con campos configurables y RequestTypesController. | 4 | Diego D. | Done |
| US26 | Catálogo de tipos de solicitud | T34 | Catálogo y nuevo tipo (app) | RequestTypesScreen y NewRequestTypeScreen para RR.HH. | 4 | Diego D. | Done |
| US27 | Creación de una solicitud | T35 | Agregado Request (API) | Value objects, entidades, eventos, agregado, commands y queries de Request. | 6 | Diego D. | Done |
| US27 | Creación de una solicitud | T36 | Asistente de nueva solicitud (app) | NewRequestScreen por pasos con adjuntos y almacenamiento local. | 5 | Diego D. | Done |
| US28 | Validación de saldo al solicitar vacaciones | T37 | Consulta de saldo desde Request (app) | ACL hacia Benefits para validar el saldo antes de enviar. | 2 | Diego D. | Done |
| US29 | Ruteo de la solicitud al aprobador | T38 | Ruteo al aprobador (API) | Servicios de aplicación con ACL a Workspace para obtener el jefe directo. | 3 | Diego D. | Done |
| US30 | Seguimiento de solicitudes propias | T39 | Mis solicitudes y detalle (app) | RequestsScreen y RequestDetailScreen con historial de estados. | 4 | Diego D. | Done |
| US31 | Cancelación de una solicitud propia | T40 | Cancelar solicitud (API y app) | POST /requests/{id}/cancel y acción en el detalle. | 2 | Diego D. | Done |
| US32 | Bandeja de solicitudes por atender | T41 | Bandeja del aprobador (API y app) | Endpoints pending-approval y vista de bandeja para aprobador y RR.HH. | 3 | Diego D. | Done |
| US33 | Aprobación de una solicitud | T42 | Aprobar (API y app) | POST approve y ReviewRequestScreen. | 2 | Diego D. | Done |
| US34 | Rechazo con motivo obligatorio | T43 | Rechazar con motivo (API y app) | POST reject con validación del motivo y diálogo en la app. | 2 | Diego D. | Done |
| US35 | Devolución a revisión | T44 | Devolver y reenviar (API y app) | POST return-for-review y resubmit, con la acción de reenvío en la app. | 3 | Diego D. | Done |
| US37 | Catálogo de beneficios | T45 | Modelo de dominio de Benefits (API) | Agregados BenefitAssignment y VacationBalance, value objects y BenefitType. | 5 | Salym | Done |
| US37 | Catálogo de beneficios | T46 | Catálogo de beneficios (app) | Pestaña Catálogo con creación, activación y desactivación de tipos. | 3 | Salym | Done |
| US38 | Asignación de beneficios | T47 | Asignación a colaborador o área (API) | Commands, servicios de aplicación, ACL a Workspace y vista previa por área. | 4 | Salym | Done |
| US38 | Asignación de beneficios | T48 | Pantalla Asignar beneficio (app) | AssignBenefitScreen con vista previa de colaboradores a recibir y omitidos. | 4 | Salym | Done |
| US39 | Registro de entrega de beneficio | T49 | Registro de entrega (API y app) | POST deliveries y diálogo Registrar entrega en la pestaña Asignaciones. | 3 | Salym | Done |
| US40 | Consulta de beneficios propios | T50 | Mis beneficios (app) | MyBenefitsScreen con pestañas Vigentes y Entregados. | 3 | Salym | Done |
| US41 | Cálculo del saldo de vacaciones | T51 | Política de acumulación y scheduler (API) | VacationAccrualPolicy, acumulación mensual programada y saldos iniciales. | 4 | Salym | Done |
| US41 | Cálculo del saldo de vacaciones | T52 | Saldo de vacaciones sin conexión (app) | MyVacationBalanceScreen con caché local y aviso de datos sincronizados. | 4 | Salym | Done |
| US42 | Ajuste manual del saldo de vacaciones | T53 | Ajuste manual (API y app) | POST adjustments y hoja Ajustar saldo con motivo obligatorio. | 3 | Salym | Done |
| US43 | Carga de boletas de pago | T54 | Modelo y servicios de Payroll (API) | Dominio de boletas y períodos, servicios, adaptadores JPA y ACL a Workspace. | 5 | Diego E. | Done |
| US43 | Carga de boletas de pago | T55 | Cargar boletas (app) | UploadPayslipsScreen conectada a su ViewModel. | 4 | Diego E. | Done |
| US44 | Consulta de boletas propias | T56 | Endpoints de boletas del colaborador (API) | GET /payslips/me, detalle y URL de descarga. | 3 | Diego E. | Done |
| US44 | Consulta de boletas propias | T57 | Mis boletas (app) | Vista del colaborador (MA-64, MA-65) e integración en la pestaña Boletas. | 4 | Diego E. | In Process |
| US45 | Control del estado de pago | T58 | Estado de pago (API y app) | PATCH mark-as-paid / mark-as-observed y PaymentStatusScreen. | 4 | Diego E. | Done |
| US46 | Reporte de pagos por área y período | T59 | Filtros por área y período (app) | Filtros del estado de pagos por área y período. | 2 | Diego E. | Done |
| US47 | Registro de espacios de trabajo | T60 | Agregado Office (API) | Value objects, agregado Office, entidades y repositorios. | 4 | Salym | Done |
| US47 | Registro de espacios de trabajo | T61 | Espacios y nuevo espacio (app) | OfficesScreen y NewOfficeScreen. | 3 | Salym | Done |
| US48 | Registro y asociación de dispositivos ambientales | T62 | Inventario y vinculación (API y app) | Seeder de inventario, endpoints de devices y hoja Vincular dispositivo. | 4 | Salym | Done |
| US49 | Definición de umbrales por métrica | T63 | Umbrales (API y app) | PUT thresholds y ThresholdsScreen con validación de rangos en vivo. | 4 | Salym | Done |
| US50 | Consulta de indicadores ambientales | T64 | Indicadores del espacio (API y app) | GET status y OfficeDetailScreen con avisos de peligro y de datos desactualizados. | 4 | Salym | Done |
| US51 | Histórico y tendencia por métrica | T65 | Histórico (API y app) | GET readings con promedios diarios y ReadingHistoryScreen con gráfico. | 4 | Salym | Done |
| TS01 | Documentación del API con OpenAPI | T66 | Configurar springdoc-openapi | Dependencia springdoc, metadatos del API y anotaciones @Operation en los controllers. | 2 | Oscar | Done |
| TS01 | Documentación del API con OpenAPI | T67 | Redirección raíz a Swagger y health | RootController con redirección a Swagger UI y endpoint /health. | 1 | Diego D. | Done |
| TS03 | Respuesta de error estandarizada | T68 | Infraestructura base de errores | Result, ApplicationError y ResponseEntityAssembler compartidos por todos los contexts. | 3 | Oscar | Done |
| TS05 | Internacionalización de los mensajes del API | T69 | Mensajes i18n | messages.properties y messages_es.properties por bounded context. | 2 | Oscar | Done |
| TS06 | Despliegue de los productos digitales | T70 | Despliegue del Landing Page | Publicación en GitHub Pages desde main. | 1 | Oscar | Done |
| TS06 | Despliegue de los productos digitales | T71 | Dockerfile y perfil prod del API | Dockerfile multi-stage y application-prod.properties para Render y Aiven. | 3 | Diego D. | Done |
| TS06 | Despliegue de los productos digitales | T72 | Distribución de la app | Configurar Firebase App Distribution (prevista para el Sprint 2) | 3 | Diego D. | To Do |
| SP01 | Investigar el formato de las marcaciones | T73 | Spike de marcaciones | Revisar el formato de exportación de relojes de asistencia. | 2 | Darío | Done |
| SP02 | Investigar el envío de mediciones ambientales | T74 | Spike de lecturas ambientales | Definir el endpoint de lecturas y el simulador de datos de prueba. | 2 | Salym | Done |
| SP03 | Evaluar el almacenamiento de documentos y boletas | T75 | Spike de almacenamiento | Comparar almacenamiento local y en la nube para documentos y boletas. | 2 | Diego E. | Done |
| SP04 | Analizar las reglas del saldo de vacaciones | T76 | Spike de vacaciones | Revisar el D. Leg. 713 y definir la política de acumulación. | 2 | Salym | Done |
| SP05 | Evaluar plataformas para el despliegue | T77 | Spike de despliegue | Comparar Render, Railway y Aiven para el API y la base de datos. | 2 | Diego D. | Done |

*Nota.* Elaboración propia.

Al cierre del Sprint quedó en estado *In Process* la vista de boletas del colaborador en la aplicación (US44), cuyo API ya está disponible. Esta tarea pasa al Sprint 2 junto con el bounded context IAM (US01-US07 y TS02), la notificación de cambio de estado (US36), la paginación de listados (TS04), la aplicación cross-platform en Flutter y la distribución de la aplicación por Firebase App Distribution (T72), que no formó parte del alcance de esta entrega.

#### 4.2.1.4. Development Evidence for Sprint Review

Durante el Sprint 1 el equipo implementó los tres productos de la solución.

En el **Landing Page** se desarrollaron las nueve secciones diseñadas en el Capítulo III: el header con selector de idioma y menú móvil, la sección principal con el mockup del dispositivo, la comparación antes y después con métricas, los segmentos por rol con acceso único, las funcionalidades y los módulos, los testimonios, las preguntas frecuentes, el llamado a la acción final, y el footer con los términos del servicio y la política de privacidad.

En el **RESTful API** se implementaron seis de los siete bounded contexts con sus cuatro capas: Workspace, Attendance, Request, Benefits, Payroll y Wellbeing. Se configuraron además la infraestructura compartida (respuesta de error estandarizada, auditoría JPA, perfiles `dev` y `prod`, mensajes internacionalizados), la documentación con springdoc-openapi, el Dockerfile y el redireccionamiento de la raíz a Swagger UI.

En la **aplicación nativa** se construyó la base del proyecto (sistema de diseño tomado de Figma, Hilt, módulo de red, manejo de errores del API y navegación con barra inferior por rol) y los mismos seis bounded contexts, cada uno con sus capas domain, application, infrastructure y presentation, conectados al API. Al cierre del Sprint se integró una rama de correcciones con validaciones, mensajes de error y avisos de datos desactualizados en Workspace, Benefits, Payroll y Wellbeing.

A continuación se presentan los commits de cada repositorio. El cuerpo de los mensajes se omite cuando el commit no lo tiene.

**Tabla 6:** *Commits del repositorio del Landing Page en el Sprint 1*

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| :---- | :---- | :----: | :---- | :---- | :----: |
| Performily-Mobile/flowboard-mobile-landing-page | landing-base-setup | 53fd697 | Initial commit | — | 27/09/2026 |
| Performily-Mobile/flowboard-mobile-landing-page | landing-base-setup | 020902a | feat: add base structure, design tokens and i18n engine | — | 27/09/2026 |
| Performily-Mobile/flowboard-mobile-landing-page | landing-header-navbar | 8feed20 | feat: add header with navigation, language selector and mobile menu | — | 27/09/2026 |
| Performily-Mobile/flowboard-mobile-landing-page | landing-hero | 636a548 | feat: add hero section with device mockup and target sectors | — | 27/09/2026 |
| Performily-Mobile/flowboard-mobile-landing-page | landing-value-metrics | 44c5f0b | feat: add before/after comparison and metrics | — | 27/09/2026 |
| Performily-Mobile/flowboard-mobile-landing-page | landing-segments | f44682b | feat: add role-based segments and single sign-in access | — | 27/09/2026 |
| Performily-Mobile/flowboard-mobile-landing-page | landing-features | eda311a | feat: add key features, modules and integrations | — | 27/09/2026 |
| Performily-Mobile/flowboard-mobile-landing-page | landing-footer-legal | 29bc605 | feat: add testimonials, faq and final call to action | — | 27/09/2026 |
| Performily-Mobile/flowboard-mobile-landing-page | landing-footer-legal | d5da99e | feat: add footer, animations, terms of service and privacy policy | — | 27/09/2026 |
| Performily-Mobile/flowboard-mobile-landing-page | landing-footer-legal | 2dc7606 | fix(header): prevent nav links from wrapping | — | 27/09/2026 |
| Performily-Mobile/flowboard-mobile-landing-page | landing-testimonials-faq-cta | 2d37cba | fix(testimonials): align featured quote with interview record | — | 27/09/2026 |

*Nota.* Elaboración propia a partir del historial de GitHub.

**Tabla 7:** *Commits del repositorio del RESTful API en el Sprint 1*

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| :---- | :---- | :----: | :---- | :---- | :----: |
| Performily-Mobile/flowboard-mobile-service | workspace | cb64407 | feat: add java structure | — | 30/09/2026 |
| Performily-Mobile/flowboard-mobile-service | workspace | 29fbd16 | build: add springdoc openapi and pluralize dependencies | — | 30/09/2026 |
| Performily-Mobile/flowboard-mobile-service | workspace | 5351d1c | chore: configure profiles, i18n messages and jpa auditing | — | 30/09/2026 |
| Performily-Mobile/flowboard-mobile-service | workspace | 15c71a6 | feat: reuse base infrastructure | — | 30/09/2026 |
| Performily-Mobile/flowboard-mobile-service | workspace | bef05be | feat: add shared kernel value objects | — | 30/09/2026 |
| Performily-Mobile/flowboard-mobile-service | workspace | 6d4baf1 | feat: add domain model | — | 30/09/2026 |
| Performily-Mobile/flowboard-mobile-service | workspace | de5012e | feat: add commands, queries and repository ports | — | 30/09/2026 |
| Performily-Mobile/flowboard-mobile-service | workspace | 923e72d | feat: add application services | — | 30/09/2026 |
| Performily-Mobile/flowboard-mobile-service | workspace | 98afdf7 | feat: add jpa persistence layer | — | 30/09/2026 |
| Performily-Mobile/flowboard-mobile-service | workspace | 0c1a236 | feat: add rest resources and assemblers | — | 30/09/2026 |
| Performily-Mobile/flowboard-mobile-service | workspace | 736eb5a | feat: expose rest controllers | — | 30/09/2026 |
| Performily-Mobile/flowboard-mobile-service | workspace | 42d76cd | feat: make address optional and add updatedAt to employees | — | 30/09/2026 |
| Performily-Mobile/flowboard-mobile-service | workspace | 7b6b6f1 | feat: allow assigning the direct manager when registering an employee | — | 30/09/2026 |
| Performily-Mobile/flowboard-mobile-service | workspace | 73bed4a | feat: add employee search, area headcount and pending reassignment chart | — | 30/09/2026 |
| Performily-Mobile/flowboard-mobile-service | attendance | d70b28d | feat(attendance): add valueobjects | — | 01/10/2026 |
| Performily-Mobile/flowboard-mobile-service | attendance | d4bd6f2 | feat(attendance): add entities | — | 01/10/2026 |
| Performily-Mobile/flowboard-mobile-service | attendance | 132fb8a | feat(attendance): add commands | — | 01/10/2026 |
| Performily-Mobile/flowboard-mobile-service | attendance | c8f3aff | feat(attendance): add events | — | 01/10/2026 |
| Performily-Mobile/flowboard-mobile-service | attendance | 543b9dc | feat(attendance): add queries | — | 01/10/2026 |
| Performily-Mobile/flowboard-mobile-service | attendance | d5516d9 | feat(attendance): add domain-repositories | — | 01/10/2026 |
| Performily-Mobile/flowboard-mobile-service | attendance | 5fb9b8b | feat(attendance): add aggregates | — | 01/10/2026 |
| Performily-Mobile/flowboard-mobile-service | attendance | d5ab5ab | refactor(attendance) reorden domain model and repositories | — | 01/10/2026 |
| Performily-Mobile/flowboard-mobile-service | attendance | aca2e5b | feat(attendance): add infrastructure | — | 01/10/2026 |
| Performily-Mobile/flowboard-mobile-service | attendance | 0ebe000 | feat(attendance): add application files | — | 01/10/2026 |
| Performily-Mobile/flowboard-mobile-service | attendance | 9075caa | feat(attendance): add interfaces files | — | 01/10/2026 |
| Performily-Mobile/flowboard-mobile-service | attendance | 005b632 | feat(attendance): add conection with Workspace | — | 01/10/2026 |
| Performily-Mobile/flowboard-mobile-service | attendance | 8659b30 | feat(attendance): Enable scheduling for app tasks | — | 01/10/2026 |
| Performily-Mobile/flowboard-mobile-service | attendance | 1de5f13 | fix(attendance): correct letter | — | 01/10/2026 |
| Performily-Mobile/flowboard-mobile-service | attendance | 5a6e46c | fix(attendance): add import missing | — | 01/10/2026 |
| Performily-Mobile/flowboard-mobile-service | attendance | ee4688b | fix(attendance): correct letter | — | 01/10/2026 |
| Performily-Mobile/flowboard-mobile-service | request | 000c942 | feat(request): add value objects | — | 02/10/2026 |
| Performily-Mobile/flowboard-mobile-service | request | 8c0daff | feat(request): add entities | — | 02/10/2026 |
| Performily-Mobile/flowboard-mobile-service | request | 0929c67 | feat(request): add events | — | 02/10/2026 |
| Performily-Mobile/flowboard-mobile-service | request | e6389ff | feat(request): add request aggregate | — | 02/10/2026 |
| Performily-Mobile/flowboard-mobile-service | request | 91ef9e5 | feat(request): add commands | — | 02/10/2026 |
| Performily-Mobile/flowboard-mobile-service | request | 317a2ed | feat(request): add queries | — | 02/10/2026 |
| Performily-Mobile/flowboard-mobile-service | request | f49986f | feat(request): add domain repositories | — | 02/10/2026 |
| Performily-Mobile/flowboard-mobile-service | request | 16b7e05 | feat(request): add application services and workspace acl | — | 02/10/2026 |
| Performily-Mobile/flowboard-mobile-service | request | 6d701c4 | feat(request): add jpa persistence layer | — | 02/10/2026 |
| Performily-Mobile/flowboard-mobile-service | request | 43a45a5 | feat(request): add rest resources and assemblers | — | 02/10/2026 |
| Performily-Mobile/flowboard-mobile-service | request | 369b149 | chore(request): add i18n error messages | — | 02/10/2026 |
| Performily-Mobile/flowboard-mobile-service | wellbeing | d1da440 | feat(wellbeing): add domain value objects and enumerations | — | 03/10/2026 |
| Performily-Mobile/flowboard-mobile-service | wellbeing | 04ac84c | feat(wellbeing): add office aggregate and device, threshold and reading entities | — | 03/10/2026 |
| Performily-Mobile/flowboard-mobile-service | wellbeing | 4501386 | feat(wellbeing): add commands, queries and repository interfaces | — | 03/10/2026 |
| Performily-Mobile/flowboard-mobile-service | wellbeing | eb8305b | feat(wellbeing): add jpa persistence entities and repository adapters | — | 03/10/2026 |
| Performily-Mobile/flowboard-mobile-service | wellbeing | cb43c5a | feat(wellbeing): add command and query services for offices, devices, thresholds and readings | — | 03/10/2026 |
| Performily-Mobile/flowboard-mobile-service | wellbeing | d1b322b | feat(wellbeing): add device inventory seeder and test reading simulator | — | 03/10/2026 |
| Performily-Mobile/flowboard-mobile-service | wellbeing | b348764 | feat(wellbeing): add rest controllers, resources and assemblers | — | 03/10/2026 |
| Performily-Mobile/flowboard-mobile-service | benefits | 90e9758 | feat: add payroll payslip query APIs and models | — | 04/10/2026 |
| Performily-Mobile/flowboard-mobile-service | benefits | 58dd14a | feat(shared): add AreaId, RequestId and DateRange to the shared kernel | — | 04/10/2026 |
| Performily-Mobile/flowboard-mobile-service | benefits | 42045cf | feat(benefits): add domain model with benefit assignment and vacation balance aggregates | — | 04/10/2026 |
| Performily-Mobile/flowboard-mobile-service | benefits | 8c1fa0a | feat(benefits): add commands, queries, repositories and vacation accrual policy | — | 04/10/2026 |
| Performily-Mobile/flowboard-mobile-service | benefits | ee02e57 | feat(benefits): add application services, workspace acl and benefits context facade | — | 04/10/2026 |
| Performily-Mobile/flowboard-mobile-service | benefits | 0443627 | feat(benefits): add monthly vacation accrual scheduler and initial data | — | 04/10/2026 |
| Performily-Mobile/flowboard-mobile-service | benefits | c659c29 | feat(benefits): add rest controllers, resources and assemblers | — | 04/10/2026 |
| Performily-Mobile/flowboard-mobile-service | payroll | 42a9c65 | delete: version beta payroll structurev1 | — | 05/10/2026 |
| Performily-Mobile/flowboard-mobile-service | payroll | 75540d4 | delete: version beta payroll structurev2 | — | 05/10/2026 |
| Performily-Mobile/flowboard-mobile-service | payroll | 5e87d29 | refactor(payroll): align domain model with class diagram | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-service | payroll | ed55a50 | feat(payroll): add command/query services, JPA adapters and workspace ACL | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-service | payroll | d672d84 | feat(payroll): expose payslip and payroll period endpoints for employees and HR | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-service | workspace | 6ace074 | fix(workspace): read incomplete stored address as absent and keep startup alive if vacation seeding fails | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-service | develop | 110812e | fix(benefits): never stop startup when vacation balance seeding fails | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-service | main | 76e972f | feat(): add deployment configuration | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-service | main | 4a6ec68 | feat: add root redirect to swagger and health endpoint | — | 07/10/2026 |

*Nota.* Elaboración propia a partir del historial de GitHub.

**Tabla 8:** *Commits del repositorio de la aplicación nativa en el Sprint 1*

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| :---- | :---- | :----: | :---- | :---- | :----: |
| Performily-Mobile/flowboard-mobile-native-application | workspace | 916b867 | chore: initialize flowboard android project | — | 04/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | workspace | 4a5170f | chore: initialize flowboard android project | — | 04/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | workspace | cf59331 | chore: add retrofit, hilt, room, datastore and navigation dependencies | — | 04/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | workspace | 53c79d9 | refactor: move theme package to core designsystem | — | 04/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | workspace | 79f3d80 | chore(core): scaffold application class, network module and shared kernel | — | 04/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | workspace | 56bca67 | chore(Workspace): scaffold domain layer | — | 04/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | workspace | 475df2c | chore(Workspace): scaffold DTOs and retrofit services | — | 04/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | workspace | 6a6a4c9 | chore(Workspace): scaffold repository implementations and hilt modules | — | 04/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | workspace | 029041a | chore(Workspace): scaffold use cases | — | 04/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | workspace | 9163ec0 | chore(Workspace): scaffold presentation layer | — | 04/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | workspace | f0bc10e | chore(Navigation): scaffold AppNavHost | — | 04/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | workspace | 275eb1d | refactor(Workspace): restructure bounded context into DDD four-layer architecture | — | 05/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | workspace | 5d51d2d | chore: enable core library desugaring for java.time support | — | 05/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | workspace | f572c30 | feat(core): add Flowboard theme colors, typography and icons from Figma | — | 05/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | workspace | 679062f | feat(core): add Hilt application, network module, API call handler and shared kernel | — | 05/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | workspace | 6203997 | feat(Workspace): implement domain entities, value objects and repository contracts | — | 05/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | workspace | b7be5da | feat(Workspace): implement use cases for employees, areas, positions and organization chart | — | 05/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | workspace | 94bc7b0 | feat(Workspace): implement Retrofit services, DTOs, mappers and repositories | — | 05/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | workspace | 6a2bd89 | feat(Workspace): add employees screen with search and filters | — | 05/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | workspace | 820e04a | feat(Workspace): add two-step register employee screen | — | 05/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | workspace | f13b118 | feat(Workspace): add employee detail screen with data, job and record tabs | — | 05/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | workspace | c8c03aa | feat(Workspace): add areas and positions management screen | — | 05/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | workspace | 3efc193 | feat(Workspace): add organization chart screen | — | 05/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | workspace | f6a2ee3 | feat(Navigation): add WorkspaceNavGraph and register it in AppNavHost | — | 05/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | workspace | 3f6ebbd | chore: update project files | — | 05/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | workspace | 54623ad | feat(Workspace): implement employees, register, detail, organization and organization chart views connected to backend | — | 05/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | payroll | f1716c6 | feat: add payslips viewer collaborator | — | 05/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | payroll | 99328c3 | feat: add payslips config collaborator | — | 05/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | payroll | 6c08bc3 | feat: add period payroll collaborator | — | 05/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | payroll | ba07c84 | feat: add section payroll collaborator | — | 05/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | workspace | c19e66d | feat(workspace): add domain contracts for employee lifecycle, documents and area deactivation | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | workspace | 0e1ccd0 | feat(workspace): connect lifecycle, document and area endpoints in infrastructure | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | workspace | d838a0c | feat(workspace): add use cases for reassignment, termination, reinstatement and documents | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | workspace | 9b03214 | feat(workspace): add employee actions, edit personal data, area deactivation and my profile screens | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | navigation | 927a386 | feat(core): add role-based bottom navigation bar and more options screen | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | attendance | 19d30e5 | feat(attendance): add attendance domain value objects | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | attendance | 04de8a5 | feat(attendance): add attendance domain entities | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | attendance | ba2a863 | feat(attendance): add AttendanceRepository interface | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | attendance | cd4af49 | feat(attendance): add remote DTOs and Retrofit services for attendance management | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | attendance | 156ac2e | feat(attendance): add attendance mapper | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | attendance | db5c4f5 | feat(attendance): add API and repository modules | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | attendance | 2aa935e | feat(attendance): add attendance repository | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | wellbeing | 7be230a | feat(wellbeing): add domain model for offices, devices, thresholds and readings | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | attendance | be47b35 | feat(attendance): add attendance application | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | wellbeing | 23f5255 | feat(wellbeing): add use cases for offices, devices, thresholds and history | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | wellbeing | 1118945 | feat(wellbeing): add retrofit services, dtos and mappers, repositories and hilt modules | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | attendance | 594755d | feat(attendance): add UI states for attendance screens | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | attendance | 7c13634 | feat(attendance): add view models for attendance | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | attendance | 25c4f6f | feat(attendance): add reusable UI components | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | attendance | 41a1202 | feat(Attendance): add attendances screens | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | attendance | d8771da | feat(Attendance): add navigation graph and routes | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | wellbeing | f156f37 | feat(wellbeing): add wellbeing navigation graph | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | benefits | 29d34ab | feat(benefits): add domain model for benefit types, assignments and vacation balances | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | benefits | 4b8d65e | feat(benefits): add vacation balance adjustment screens | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | benefits | 3139ff5 | feat(benefits): add benefits navigation graph | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | benefits | 003d526 | feat(navigation): open benefits from the more menu | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | attendance | 408b823 | feat: add attendance navigation graph | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | payroll | 81d0b94 | feat(Payroll): implement domain entities, value objects and repository contracts | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | payroll | ec7f855 | feat(Payroll): implement use cases for payslip upload, publication and payment status | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | payroll | 3452734 | feat(Payroll): implement Retrofit services, DTOs, mappers, repositories and Workspace ACL | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | payroll | 06458f3 | feat(core): add payroll color tokens and forward arrow icon | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | payroll | dc24a75 | feat(Payroll): add HR upload payslips and payment status screens connected to ViewModels | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | payroll | fa26995 | feat(Navigation): register PayrollNavGraph in AppNavHost and link Boletas y pagos from More | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | attendance | 3dd7d1a | refactor(navigation): remove attendance route from AppNavHost | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | request | eb64325 | feat(Request): add domain model with entities, value objects and repository ports | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | request | 2f2c447 | feat(Request): add remote DTOs and Retrofit services for requests and request types | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | request | 19f3b1b | feat(Request): add mappers, repository implementations and local attachment storage | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | request | 307b56d | feat(Request): add ACL adapters to Workspace and Benefits and Hilt modules | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | request | 6efec87 | feat(Request): add query use cases for my requests, approval inbox and HR view | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | request | 5386b01 | feat(Request): add use cases to submit, cancel, resubmit, approve, reject and return requests | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | request | a0ba7bf | feat(Request): add request type catalog use cases | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | request | 2f75d1f | feat(Request): add shared UI components, formatters and error messages | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | request | 49ccea1 | feat(Request): add requests tab with my requests, approval inbox and HR views | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | request | 994d2a9 | feat(Request): add new request wizard with vacation balance check | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | attendance | 49b669b | feat(attendance): add status filter to AttendanceAreaViewModel | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | attendance | c8baa0f | feat(Attendance): add status filter to attendance area UI state | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | attendance | 5fc4af5 | feat(Attendance): add attendance header and section tabs components | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | attendance | e70f9b3 | refactor(attendance): update screens of attendance | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | attendance | 9c96c1c | refactor(attendance): update navigation of attendance | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | request | 6e330d5 | feat(Request): add request detail with history, cancel and resubmit | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | request | edf6f89 | feat(Request): add approver review screen and resolved team requests | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | request | 860a147 | feat(Request): add request types catalog and new request type form for HR | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | request | 8a4fbf2 | feat(Request): add RequestNavGraph with request routes | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | request | ee2484e | feat(Navigation): register RequestNavGraph in AppNavHost and link request types from More | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | request | 77449d6 | fix(): add imports on FlowboardApp.kt | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | fixes | 5429569 | feat(core): expose ApiException.details from backend errors | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | fixes | 3896044 | fix(workspace): validate partial addresses and block termination when subordinates check fails | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | fixes | 8bb4680 | fix(benefits): harden validation, error messages and stale data handling | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | fixes | 75fa331 | fix(payroll): handle cancellation, duplicates and orphan files; add file validation use case | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | fixes | 032520f | fix(wellbeing): separate save errors, add retry, cancelable polling and stale data banners | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | attendance | d31fb5e | refactor(attendance): update registerPunch return type to Result<Long> | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | attendance | 16d98c3 | feat(attendance): update API endpoints and enrich repository records with workspace metadata | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | attendance | a44bb6a | feat(attendance): update employee service endpoints and punch registration return type | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | attendance | 41cc464 | feat(attendance): reformat attendance presentation components | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | attendance | 959871a | feat(attendance): update AreaDto and EmployeeSummaryDto with additional fields | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | attendance | ba078ee | refactor(navigation): disable attendance, requests, and payslips routes | — | 07/10/2026 |

*Nota.* Elaboración propia a partir del historial de GitHub.

#### 4.2.1.5. Testing Suite Evidence for Sprint Review

En el Sprint 1 las pruebas se concentraron en las reglas de negocio de mayor riesgo: el cálculo del saldo de vacaciones, la asignación y entrega de beneficios, y la validación de umbrales ambientales, porque un error en ellas afecta directamente lo que el colaborador ve en su celular. Se elaboraron pruebas unitarias del API con JUnit 5 y de la aplicación con JUnit 4, y las pruebas de aceptación de los Web Services bajo el enfoque BDD, escritas en Gherkin a partir de los criterios de aceptación de las User Stories del Capítulo II.

**Unit Tests del RESTful API**

Las pruebas del API se ubican en `src/test/java` del repositorio `flowboard-mobile-service`. Usan repositorios en memoria y un servicio externo de Workspace simulado, de modo que verifican el dominio y los servicios de aplicación sin levantar Spring ni la base de datos.

**Tabla 9:** *Unit Tests del RESTful API*

| Clase de prueba | Clase probada | Comportamientos verificados | User Story | N.° de tests |
| :---- | :---- | :---- | :----: | :----: |
| `DateRangeTest` | `DateRange` (shared kernel) | Ambos extremos se incluyen; rangos que comparten un día se superponen y los consecutivos no; se rechaza un fin anterior al inicio. | US38 | 3 |
| `BenefitAssignmentTest` | `BenefitAssignment` | Una asignación nueva inicia como ASSIGNED; no se asignan tipos inactivos; las unidades son enteras; la asignación por área crea una por colaborador; la entrega pasa a DELIVERED y no se registra dos veces. | US38, US39 | 8 |
| `VacationBalanceTest` | `VacationBalance` | Disponibles = acumulados − usados; una solicitud aprobada suma a usados; no se descuenta más de lo disponible ni la misma solicitud dos veces; la reversión devuelve los días una sola vez; el ajuste exige motivo y no deja el saldo negativo. | US41, US42 | 11 |
| `VacationDaysTest` | `VacationDays` | Acepta medios días con dos decimales; rechaza negativos y más de dos decimales. | US41 | 2 |
| `VacationAccrualPolicyTest` | `VacationAccrualPolicy` | Ingreso reciente (2 meses = 5 días); año completo con tope de 30 días; vacaciones ya tomadas; solo acumula quien ingresó antes del mes. | SP04, US41 | 4 |
| `BenefitCommandServiceImplTest` | `BenefitCommandServiceImpl` | Nombre de tipo duplicado sin importar mayúsculas; asignación a colaborador activo; rechazo de inactivos, de períodos superpuestos y de tipos desactivados; asignación por área que omite a quien ya lo tiene. | US37, US38 | 9 |
| `VacationBalanceCommandServiceImplTest` | `VacationBalanceCommandServiceImpl` | Apertura con antigüedad; un saldo por colaborador; descuento idempotente ante eventos repetidos; rechazo sin días suficientes; ajuste con autor existente y motivo. | US41, US42 | 7 |
| `BenefitsContextFacadeImplTest` | `BenefitsContextFacadeImpl` | Request consulta de forma síncrona si el colaborador tiene días suficientes. | US28 | 1 |
| **Total** | | | | **45** |

*Nota.* Elaboración propia.

**Unit Tests de la aplicación nativa**

Las pruebas de la aplicación se ubican en `app/src/test/java` y verifican los casos de uso, los validadores del dominio y los formateadores de la capa de presentación, que son los que deciden qué mensaje y qué valor ve el usuario.

**Tabla 10:** *Unit Tests de la aplicación nativa*

| Clase de prueba | Clases probadas | Comportamientos verificados | User Story | N.° de tests |
| :---- | :---- | :---- | :----: | :----: |
| `ThresholdRangesValidatorTest` | `ThresholdRangesValidator` | Rangos contiguos válidos; los valores sugeridos de las tres métricas son válidos; superposición, vacío, máximo menor que el mínimo, fuera del rango físico y menos de dos niveles. | US49 | 7 |
| `WellbeingUseCasesTest` | `LinkDeviceUseCase`, `CreateOfficeUseCase`, `DefineThresholdUseCase`, `GetReadingHistoryUseCase` | El código del dispositivo se normaliza; sin código no se llama al API; campos opcionales vacíos se envían nulos; umbrales superpuestos no se envían; el histórico rechaza fechas futuras y rangos invertidos. | US47-US51 | 7 |
| `WellbeingPresentationTest` | `WellbeingFormatters`, `ReadingHistory.summary()` | Problema persistente con 3 días o más; episodio puntual con 1 o 2; aviso para configurar umbrales; formatos de valores y tiempo transcurrido. | US50, US51 | 5 |
| `BenefitsUseCasesTest` | `AssignBenefitUseCase`, `RegisterDeliveryUseCase`, `CreateBenefitTypeUseCase`, `AdjustVacationBalanceUseCase` | Validación de cantidad, unidades enteras, tipo inactivo y fechas; la entrega no es futura ni anterior a la vigencia, no se repite y la registra el usuario actual; el ajuste exige motivo y no deja el saldo negativo. | US37-US42 | 11 |
| `BenefitsPresentationTest` | `BenefitsFormatters`, `VacationBalanceMapper`, `BenefitsMapper`, `benefitsMessage` | Cantidades en soles, días y unidades; días con signo y periodos; títulos de movimientos; orden de movimientos; envío de `employeeId` o `areaId`; traducción de los errores del API. | US38-US42 | 6 |
| **Total** | | | | **36** |

*Nota.* Elaboración propia.

**Figura 115:** *Ejecución de los Unit Tests del RESTful API*

![Ejecución de los Unit Tests del API](assets/Chapter-4/tests-api.png)

*Nota.* Resultado de `./mvnw test` en el repositorio del API. Elaboración propia.

**Figura 116:** *Ejecución de los Unit Tests de la aplicación nativa*

![Ejecución de los Unit Tests de la aplicación](assets/Chapter-4/tests-app.png)

*Nota.* Resultado de *Run Tests* sobre `app/src/test` en Android Studio. Elaboración propia.

**Acceptance Tests de los Web Services (BDD)**

Los escenarios de aceptación se escriben en Gherkin a partir de los criterios de aceptación de las User Stories y se ubican en `src/test/resources/features` del repositorio del API. Cada escenario se ejecuta contra el API con datos de muestra. A continuación se presentan los archivos `.feature` del Sprint 1.

**US38: Asignación de beneficios** (`benefit-assignment.feature`)

```gherkin
Feature: Benefit assignment
  As HR staff
  I want to assign benefits to an employee or to a whole area
  So that I keep a record of who is entitled to each incentive

  Background:
    Given the benefit type "Vales de consumo" measured in "MONEY" is active

  Scenario: Assign a benefit to an active employee
    Given the employee 7 is active
    When HR assigns "Vales de consumo" for 150.00 to the employee 7 from "2026-10-01" to "2026-10-31"
    Then the response status is 201
    And the assignment status is "ASSIGNED"

  Scenario: Assign a benefit to a whole area skipping who already has it
    Given the area 1 has 48 active employees
    And 2 of them already have "Vales de consumo" between "2026-10-01" and "2026-10-31"
    When HR assigns "Vales de consumo" for 150.00 to the area 1 from "2026-10-01" to "2026-10-31"
    Then the response status is 201
    And the assigned count is 46
    And the skipped count is 2

  Scenario: Reject an overlapping assignment
    Given the employee 7 already has "Vales de consumo" between "2026-10-01" and "2026-10-31"
    When HR assigns "Vales de consumo" for 150.00 to the employee 7 from "2026-10-15" to "2026-11-15"
    Then the response status is 409
```

**US39: Registro de entrega de beneficio** (`benefit-delivery.feature`)

```gherkin
Feature: Benefit delivery
  As HR staff
  I want to register the actual delivery of a benefit
  So that I keep control of what has already been granted

  Scenario: Register the delivery of an assigned benefit
    Given the assignment 12 is "ASSIGNED"
    When HR registers its delivery on "2026-10-04" with notes "Entregado en recepción"
    Then the response status is 201
    And the assignment status is "DELIVERED"

  Scenario: A delivery cannot be registered twice
    Given the assignment 12 is "DELIVERED"
    When HR registers its delivery on "2026-10-05"
    Then the response status is 422
```

**US41 y US42: Saldo de vacaciones y ajuste manual** (`vacation-balance.feature`)

```gherkin
Feature: Vacation balance
  As HR staff
  I want each employee's vacation balance to stay up to date and to adjust it with a reason
  So that manual calculations and disputes over days disappear

  Scenario: Query the balance of an employee
    Given the employee 7 has 22 accrued days and 8 used days
    When the employee 7 queries the vacation balance
    Then the response status is 200
    And the available days are 14

  Scenario Outline: Manual adjustment
    Given the employee 7 has 14 available days
    When HR adjusts the balance with operation "<operation>", <days> days and reason "<reason>"
    Then the response status is <status>

    Examples:
      | operation | days | reason                   | status |
      | ADD       | 1    | Corrección de saldo 2025 | 201    |
      | DEDUCT    | 15   | Corrección de saldo 2025 | 422    |
      | ADD       | 1    |                          | 400    |
```

**US49 y US50: Umbrales e indicadores ambientales** (`office-thresholds.feature`)

```gherkin
Feature: Environmental thresholds and indicators
  As HR staff
  I want to define the ranges of each environmental metric and see the state of a workspace
  So that I can detect conditions that affect the employees

  Scenario: Define contiguous ranges for CO2
    Given the office 1 exists
    When HR defines the "AIR_QUALITY" ranges:
      | indicator  | minValue | maxValue |
      | OPTIMAL    | 0        | 600      |
      | ACCEPTABLE | 600      | 1000     |
      | POOR       | 1000     | 1500     |
      | HAZARDOUS  | 1500     | 5000     |
    Then the response status is 200

  Scenario: Reject overlapping ranges
    Given the office 1 exists
    When HR defines the "AIR_QUALITY" ranges:
      | indicator  | minValue | maxValue |
      | OPTIMAL    | 0        | 700      |
      | ACCEPTABLE | 600      | 1000     |
    Then the response status is 400

  Scenario: A hazardous reading is shown in the office status
    Given the office 1 has the "AIR_QUALITY" ranges above
    And the device "SNS-0042" linked to the office 1 sends 1650 for "AIR_QUALITY"
    When HR queries the status of the office 1
    Then the "AIR_QUALITY" indicator is "HAZARDOUS"
```

**Tabla 11:** *Commits relacionados con Testing en el Sprint 1*

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| :---- | :---- | :----: | :---- | :---- | :----: |
| Performily-Mobile/flowboard-mobile-service | benefits | 42045cf | feat(benefits): add domain model with benefit assignment and vacation balance aggregates | — | 04/10/2026 |
| Performily-Mobile/flowboard-mobile-service | develop | c659c29 | feat(benefits): add rest controllers, resources and assemblers | — | 04/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | wellbeing | 23f5255 | feat(wellbeing): add use cases for offices, devices, thresholds and history | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | benefits | 29d34ab | feat(benefits): add domain model for benefit types, assignments and vacation balances | — | 06/10/2026 |

*Nota.* Elaboración propia.

#### 4.2.1.6. Execution Evidence for Sprint Review

Las figuras de esta sección documentan la ejecución funcional de los módulos implementados durante el Sprint 1 y sirven como evidencia del comportamiento observado en las aplicaciones.

Como resultado del Sprint 1 se obtuvieron el Landing Page publicado y una versión ejecutable de la aplicación nativa conectada al RESTful API. La aplicación muestra una barra inferior según el rol: en el Sprint 1 se entrega la vista de Recursos Humanos, con Panel, Personal, Solicitudes, Asistencia y Más, y la vista del colaborador se completa en el Sprint 2. Las capturas siguientes muestran las vistas de Recursos Humanos con datos de muestra registrados en el API.

**Landing Page**

**Figura 117:** *Landing Page, sección principal*

![Landing Page, sección principal](assets/Chapter-4/landing-hero.png)

*Nota.* Propuesta de valor, mockup del dispositivo y selector de idioma. Elaboración propia.

**Figura 118:** *Landing Page, segmentos por rol*

![Landing Page, segmentos por rol](assets/Chapter-4/landing-segmentos.png)

*Nota.* Experiencias de Recursos Humanos y del colaborador con su llamado a la acción. Elaboración propia.

**Figura 119:** *Landing Page, funcionalidades y módulos*

![Landing Page, funcionalidades y módulos](assets/Chapter-4/landing-funcionalidades.png)

*Nota.* Los siete módulos del producto y sus integraciones. Elaboración propia.

**Figura 120:** *Landing Page, términos del servicio y política de privacidad*

![Landing Page, términos y privacidad](assets/Chapter-4/landing-legal.png)

*Nota.* Páginas legales enlazadas desde el footer. Elaboración propia.

**Figura 121:** *Landing Page, vista en navegador móvil*

![Landing Page en móvil](assets/Chapter-4/landing-responsive.png)

*Nota.* Versión de una columna con el menú desplegable. Elaboración propia.

**Aplicación nativa: vista de Recursos Humanos**

**Figura 122:** *Aplicación, lista de colaboradores con búsqueda y filtros*

![Colaboradores](assets/Chapter-4/app-workspace-colaboradores.png)

*Nota.* Workspace, US20. Elaboración propia.

**Figura 123:** *Aplicación, ficha del colaborador*

![Ficha del colaborador](assets/Chapter-4/app-workspace-ficha.png)

*Nota.* Workspace, pestañas de datos, puesto y expediente (US10, US14, US17). Elaboración propia.

**Figura 124:** *Aplicación, organigrama*

![Organigrama](assets/Chapter-4/app-workspace-organigrama.png)

*Nota.* Workspace, US12 y US13. Elaboración propia.

**Figura 125:** *Aplicación, asistencia por área*

![Asistencia por área](assets/Chapter-4/app-attendance-area.png)

*Nota.* Attendance, US24. Elaboración propia.

**Figura 126:** *Aplicación, bandeja de solicitudes y revisión*

![Bandeja de solicitudes](assets/Chapter-4/app-request-bandeja.png)

*Nota.* Request, US32 a US35. Elaboración propia.

**Figura 127:** *Aplicación, catálogo y asignaciones de beneficios*

![Beneficios](assets/Chapter-4/app-benefits-rrhh.png)

*Nota.* Benefits, US37 a US39. Elaboración propia.

**Figura 128:** *Aplicación, carga de boletas y estado de pagos*

![Boletas y pagos](assets/Chapter-4/app-payroll-rrhh.png)

*Nota.* Payroll, US43, US45 y US46. Elaboración propia.

**Figura 129:** *Aplicación, indicadores de un espacio de trabajo*

![Indicadores del espacio](assets/Chapter-4/app-wellbeing-indicadores.png)

*Nota.* Wellbeing, US48 y US50, con el aviso de nivel peligroso. Elaboración propia.

**Figura 130:** *Aplicación, umbrales e histórico por métrica*

![Umbrales e histórico](assets/Chapter-4/app-wellbeing-historico.png)

*Nota.* Wellbeing, US49 y US51. Elaboración propia.

Enlace del video: https://upcedupe-my.sharepoint.com/:v:/g/personal/u202412663_upc_edu_pe/IQBbq2q7T9zbSqz_xRKaZkarAT-D3ADs4kU4wRpbRbo-15c?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=yYhCCv

#### 4.2.1.7. Services Documentation Evidence for Sprint Review

En el Sprint 1 se documentaron con OpenAPI Specification los endpoints de los seis bounded contexts implementados. La documentación se genera con springdoc-openapi a partir de las anotaciones @Operation, @Parameter, @Schema y @ApiResponses de los controllers y resources, y se publica con Swagger UI en el mismo servicio. Todos los endpoints responden JSON; los errores usan la estructura única { "code", "message", "details" }, por ejemplo {"code": "OFFICE_CONFLICT", "message": "..."} con estado 409.

- Swagger UI local: http://localhost:8080/swagger-ui/index.html
- Swagger UI desplegado: https://flowboard-mobile-service.onrender.com/swagger-ui/index.html
- Especificación OpenAPI: /v3/api-docs
- Repositorio: https://github.com/Performily-Mobile/flowboard-mobile-service

**Tabla 12:** *Endpoints documentados con OpenAPI en el Sprint 1*

| Bounded Context | Verbo HTTP | Endpoint | Acción | Parámetros | Respuesta |
| :---- | :----: | :---- | :---- | :---- | :----: |
| Attendance | POST | `/attendance/punches` | Registra una marcación de entrada o salida | Body: employeeId, punchedAt, type | 201 |
| Attendance | GET | `/attendance/employees/{employeeId}` | Historial de asistencia de un colaborador | Path: employeeId<br>Query: from, to | 200 |
| Attendance | GET | `/attendance/me` | Historial de asistencia del colaborador autenticado | Query: employeeId, from, to | 200 |
| Attendance | GET | `/attendance/areas/{areaId}` | Asistencia de un área en un día | Path: areaId<br>Query: workDate | 200 |
| Attendance | POST | `/attendance/{attendanceRecordId}/justification` | Registra la justificación de una incidencia | Path: attendanceRecordId<br>Body: reason, evidenceUrl | 200 |
| Attendance | POST | `/attendance/{employeeId}/build/{workDate}` | Consolida el registro diario a partir de las marcaciones | Path: employeeId, workDate | 201 |
| Attendance | GET | `/attendance/reports/employees/{employeeId}/hours` | Horas trabajadas de un colaborador | Path: employeeId<br>Query: from, to | 200 |
| Attendance | GET | `/attendance/reports/areas/{areaId}` | Reporte de asistencia por área | Path: areaId<br>Query: from, to | 200 |
| Attendance | POST | `/work-schedules` | Crea un horario laboral | Body: positionId, startTime, endTime, toleranceMinutes, days | 201 |
| Attendance | GET | `/work-schedules` | Lista los horarios laborales | — | 200 |
| Attendance | GET | `/work-schedules/{id}` | Obtiene un horario laboral | Path: id | 200 |
| Attendance | PUT | `/work-schedules/positions/{positionId}/work-schedule/{workScheduleId}` | Asigna un horario a una posición | Path: positionId, workScheduleId | 200 |
| Benefits | POST | `/benefit-types` | Crea un tipo de beneficio | Body: name, description, hasBalance, unit | 201 |
| Benefits | GET | `/benefit-types` | Lista el catálogo de beneficios | Query: activeOnly | 200 |
| Benefits | GET | `/benefit-types/{benefitTypeId}` | Obtiene un tipo de beneficio | Path: benefitTypeId | 200 |
| Benefits | PATCH | `/benefit-types/{benefitTypeId}/activate` | Activa un tipo de beneficio | Path: benefitTypeId | 200 |
| Benefits | PATCH | `/benefit-types/{benefitTypeId}/deactivate` | Desactiva un tipo de beneficio | Path: benefitTypeId | 200 |
| Benefits | POST | `/benefits` | Asigna un beneficio a un colaborador o a un área | Body: benefitTypeId, employeeId, areaId, quantity, startDate, endDate | 201 |
| Benefits | GET | `/benefits` | Lista las asignaciones de beneficios | Query: status, benefitTypeId | 200 |
| Benefits | GET | `/benefits/area-preview` | Previsualiza la asignación masiva a un área | Query: benefitTypeId, areaId, startDate, endDate | 200 |
| Benefits | GET | `/benefits/me` | Beneficios del colaborador autenticado | Query: employeeId | 200 |
| Benefits | POST | `/benefits/{assignmentId}/deliveries` | Registra la entrega de un beneficio | Path: assignmentId<br>Body: deliveredOn, registeredById, notes | 201 |
| Benefits | PATCH | `/benefits/{assignmentId}/cancel` | Cancela una asignación | Path: assignmentId | 200 |
| Benefits | GET | `/vacation-balances` | Lista los saldos de vacaciones | Query: areaId | 200 |
| Benefits | GET | `/vacation-balances/me` | Saldo de vacaciones del colaborador autenticado | Query: employeeId | 200 |
| Benefits | GET | `/vacation-balances/me/movements` | Movimientos del saldo propio | Query: employeeId, fromDate, toDate | 200 |
| Benefits | GET | `/vacation-balances/{employeeId}` | Saldo de vacaciones de un colaborador | Path: employeeId | 200 |
| Benefits | GET | `/vacation-balances/{employeeId}/movements` | Movimientos del saldo de un colaborador | Path: employeeId<br>Query: fromDate, toDate | 200 |
| Benefits | POST | `/vacation-balances/{employeeId}/adjustments` | Ajusta manualmente el saldo de vacaciones | Path: employeeId<br>Body: operation, days, reason, authorId | 201 |
| Payroll | POST | `/payroll-periods` | Crea un periodo de pago | Body: year, month, scheduledPaymentDate | 201 |
| Payroll | GET | `/payroll-periods` | Lista los periodos de pago | — | 200 |
| Payroll | GET | `/payroll-periods/{payrollPeriodId}` | Obtiene un periodo de pago | Path: payrollPeriodId | 200 |
| Payroll | PATCH | `/payroll-periods/{payrollPeriodId}/publish-payslips` | Publica las boletas de un periodo | Path: payrollPeriodId | 200 |
| Payroll | GET | `/payslips/me` | Boletas del colaborador autenticado | Query: year | 200 |
| Payroll | GET | `/payslips/me/{payslipId}` | Detalle de una boleta propia | Path: payslipId | 200 |
| Payroll | GET | `/payslips/me/{payslipId}/download-url` | URL de descarga de una boleta propia | Path: payslipId | 200 |
| Payroll | GET | `/payslips` | Lista las boletas de un periodo | Query: payrollPeriodId | 200 |
| Payroll | GET | `/payslips/{payslipId}` | Obtiene una boleta | Path: payslipId | 200 |
| Payroll | POST | `/payslips` | Registra una boleta | Body: employeeId, payrollPeriodId, fileName, contentType, sizeInBytes, storageUrl, issueDate, netAmount, currency | 201 |
| Payroll | PUT | `/payslips/{payslipId}/file` | Adjunta el archivo de una boleta | Path: payslipId<br>Body: fileName, contentType, sizeInBytes, storageUrl, issueDate, netAmount, currency | 200 |
| Payroll | PATCH | `/payslips/{payslipId}/publish` | Publica una boleta | Path: payslipId | 200 |
| Payroll | PATCH | `/payslips/{payslipId}/mark-as-paid` | Marca una boleta como pagada | Path: payslipId<br>Body: paidOn | 200 |
| Payroll | PATCH | `/payslips/{payslipId}/mark-as-observed` | Marca una boleta como observada | Path: payslipId<br>Body: reason | 200 |
| Request | POST | `/request-types` | Crea un tipo de solicitud | Body: name, description, requiresAttachment, balanceDeduction, fields | 201 |
| Request | GET | `/request-types` | Lista los tipos de solicitud | Query: activeOnly | 200 |
| Request | GET | `/request-types/{requestTypeId}` | Obtiene un tipo de solicitud | Path: requestTypeId | 200 |
| Request | PUT | `/request-types/{requestTypeId}` | Actualiza un tipo de solicitud | Path: requestTypeId<br>Body: name, description, requiresAttachment, balanceDeduction | 200 |
| Request | DELETE | `/request-types/{requestTypeId}` | Elimina un tipo de solicitud | Path: requestTypeId | 200 |
| Request | POST | `/request-types/{requestTypeId}/fields` | Agrega un campo al formulario del tipo | Path: requestTypeId<br>Body: key, label, dataType, required, displayOrder | 201 |
| Request | DELETE | `/request-types/{requestTypeId}/fields/{fieldId}` | Quita un campo del formulario | Path: requestTypeId, fieldId | 200 |
| Request | PATCH | `/request-types/{requestTypeId}/activate` | Activa un tipo de solicitud | Path: requestTypeId | 200 |
| Request | PATCH | `/request-types/{requestTypeId}/deactivate` | Desactiva un tipo de solicitud | Path: requestTypeId | 200 |
| Request | POST | `/requests` | Envía una solicitud | Body: requesterId, requestTypeId, startDate, endDate, startTime, endTime, fieldValues, attachments | 201 |
| Request | GET | `/requests/me` | Solicitudes del colaborador | Query: requesterId, status | 200 |
| Request | GET | `/requests/pending-approval` | Solicitudes pendientes del aprobador | Query: approverId, requestTypeId | 200 |
| Request | GET | `/requests/pending-approval/hr-staff` | Solicitudes pendientes para Recursos Humanos | Query: requestTypeId | 200 |
| Request | GET | `/requests/{requestId}` | Detalle de una solicitud | Path: requestId | 200 |
| Request | POST | `/requests/{requestId}/approve` | Aprueba una solicitud | Path: requestId<br>Body: actorId, comment | 200 |
| Request | POST | `/requests/{requestId}/reject` | Rechaza una solicitud con motivo | Path: requestId<br>Body: actorId, comment | 200 |
| Request | POST | `/requests/{requestId}/return-for-review` | Devuelve una solicitud para corrección | Path: requestId<br>Body: actorId, comment | 200 |
| Request | POST | `/requests/{requestId}/resubmit` | Reenvía una solicitud corregida | Path: requestId<br>Body: actorId, fieldValues, attachments, comment | 200 |
| Request | POST | `/requests/{requestId}/cancel` | Cancela una solicitud | Path: requestId<br>Body: actorId, comment | 200 |
| Wellbeing | GET | `/devices` | Lista los dispositivos IoT | Query: status | 200 |
| Wellbeing | POST | `/devices` | Registra un dispositivo IoT | Body: code, supportedMetrics | 201 |
| Wellbeing | POST | `/offices` | Registra un espacio de trabajo | Body: name, area, address, floor, reference | 201 |
| Wellbeing | GET | `/offices` | Lista los espacios de trabajo | — | 200 |
| Wellbeing | GET | `/offices/{officeId}/status` | Estado ambiental actual del espacio | Path: officeId | 200 |
| Wellbeing | POST | `/offices/{officeId}/devices` | Vincula un dispositivo al espacio | Path: officeId<br>Body: deviceCode | 200 |
| Wellbeing | DELETE | `/offices/{officeId}/devices/{deviceCode}` | Desvincula un dispositivo | Path: officeId, deviceCode | 200 |
| Wellbeing | GET | `/offices/{officeId}/thresholds` | Umbrales configurados del espacio | Path: officeId | 200 |
| Wellbeing | PUT | `/offices/{officeId}/thresholds/{metricType}` | Configura los umbrales de una métrica | Path: officeId, metricType<br>Body: ranges | 200 |
| Wellbeing | GET | `/offices/{officeId}/readings` | Histórico de lecturas de una métrica | Path: officeId<br>Query: metricType, from, to | 200 |
| Wellbeing | POST | `/readings` | Recibe una lectura enviada por un dispositivo | Body: deviceCode, metricType, value, recordedAt | 201 |
| Workspace | POST | `/areas` | Crea un área | Body: name, description | 201 |
| Workspace | GET | `/areas` | Lista las áreas | — | 200 |
| Workspace | GET | `/areas/{areaId}` | Obtiene un área | Path: areaId | 200 |
| Workspace | PUT | `/areas/{areaId}` | Actualiza un área | Path: areaId<br>Body: name | 200 |
| Workspace | PATCH | `/areas/{areaId}/activate` | Activa un área | Path: areaId | 200 |
| Workspace | PATCH | `/areas/{areaId}/deactivate` | Desactiva un área | Path: areaId | 200 |
| Workspace | POST | `/positions` | Crea una posición | Body: title, areaId, referenceSalaryAmount, referenceSalaryCurrency | 201 |
| Workspace | GET | `/positions` | Lista las posiciones | Query: areaId | 200 |
| Workspace | GET | `/positions/{positionId}` | Obtiene una posición | Path: positionId | 200 |
| Workspace | PATCH | `/positions/{positionId}/reference-salary` | Actualiza el sueldo referencial | Path: positionId<br>Body: referenceSalaryAmount, referenceSalaryCurrency | 200 |
| Workspace | PATCH | `/positions/{positionId}/deactivate` | Desactiva una posición | Path: positionId | 200 |
| Workspace | POST | `/employees` | Registra un colaborador | Body: firstName, lastName, identityDocumentType, identityDocumentNumber, birthDate, email, phoneNumber, street, district, province, department, contractType, hireDate, contractEndDate, areaId, positionId, directManagerId | 201 |
| Workspace | GET | `/employees` | Lista y busca colaboradores | Query: search, areaId, status, positionId | 200 |
| Workspace | GET | `/employees/organization-chart` | Organigrama de la organización | Query: areaId | 200 |
| Workspace | GET | `/employees/{employeeId}` | Ficha de un colaborador | Path: employeeId | 200 |
| Workspace | PUT | `/employees/{employeeId}` | Actualiza los datos de un colaborador | Path: employeeId<br>Body: firstName, lastName, birthDate, email, phoneNumber, street, district, province, department | 200 |
| Workspace | PUT | `/employees/{employeeId}/direct-manager` | Asigna el jefe directo | Path: employeeId<br>Body: managerId | 200 |
| Workspace | DELETE | `/employees/{employeeId}/direct-manager` | Quita el jefe directo | Path: employeeId | 200 |
| Workspace | GET | `/employees/{employeeId}/subordinates` | Subordinados directos | Path: employeeId | 200 |
| Workspace | PATCH | `/employees/{employeeId}/suspend` | Suspende a un colaborador | Path: employeeId | 200 |
| Workspace | PATCH | `/employees/{employeeId}/terminate` | Da de baja a un colaborador | Path: employeeId<br>Body: reason, terminationDate | 200 |
| Workspace | PATCH | `/employees/{employeeId}/reinstate` | Reincorpora a un colaborador | Path: employeeId<br>Body: areaId, positionId, reinstatementDate | 200 |
| Workspace | GET | `/employees/{employeeId}/job-assignments` | Historial de asignaciones de puesto | Path: employeeId | 200 |
| Workspace | POST | `/employees/{employeeId}/job-assignments` | Reasigna área y posición | Path: employeeId<br>Body: areaId, positionId, effectiveDate | 201 |
| Workspace | GET | `/employees/{employeeId}/documents` | Expediente del colaborador | Path: employeeId | 200 |
| Workspace | POST | `/employees/{employeeId}/documents` | Agrega un documento al expediente | Path: employeeId<br>Body: documentType, fileName, contentType, sizeInBytes, storageUrl | 201 |
| Shared | GET | `/` | Redirige a Swagger UI | — | 302 |
| Shared | GET | `/health` | Verificación de estado del servicio | — | 200 |

*Nota.* Elaboración propia. Todas las rutas parten de `/api/v1` salvo `/` y `/health`.

**Ejemplo de interacción: registrar un espacio de trabajo (US47)**

Llamada:

```http
POST /api/v1/offices
Content-Type: application/json

{
  "name": "Oficina Lima Centro",
  "area": "Oficina",
  "address": "Av. Arequipa 123",
  "floor": "3",
  "reference": null
}
```

Respuesta `201 Created`:

```json
{
  "id": 1,
  "name": "Oficina Lima Centro",
  "area": "Oficina",
  "address": "Av. Arequipa 123",
  "floor": "3",
  "reference": null,
  "active": true
}
```

Si ya existe un espacio con el mismo nombre, el API responde `409 Conflict` con el código `OFFICE_CONFLICT`.

**Ejemplo de interacción: saldo de vacaciones del colaborador (US41)**

Llamada: `GET /api/v1/vacation-balances/me?employeeId=7`

Respuesta `200 OK`:

```json
{
  "employeeId": 7,
  "employeeName": "Rosa Espinoza Gil",
  "areaName": "Operaciones",
  "accruedDays": 22.00,
  "usedDays": 8.00,
  "availableDays": 14.00,
  "lastAccrualDate": "2026-10-01",
  "movements": [
    {
      "id": 8,
      "type": "USAGE",
      "days": -3.00,
      "reason": null,
      "authorId": null,
      "authorName": null,
      "requestId": 142,
      "occurredAt": "2026-08-12T09:30:00"
    }
  ]
}
```

**Figura 131:** *Swagger UI del RESTful API de Flowboard*

![Swagger UI](assets/Chapter-4/swagger-general.png)

*Nota.* Grupos de endpoints por bounded context. Elaboración propia.

**Figura 132:** *Definición de POST /api/v1/offices en Swagger UI*

![POST offices en Swagger](assets/Chapter-4/swagger-post-offices.png)

*Nota.* Endpoint del grupo Wellbeing - Offices con el cuerpo de la solicitud (nombre, área, dirección, piso y referencia). Elaboración propia.

**Figura 133:** *Definición de GET /api/v1/vacation-balances en Swagger UI*

![GET vacation balance en Swagger](assets/Chapter-4/swagger-get-vacation-balance.png)

*Nota.* Parámetro opcional `areaId` y respuesta 200 del listado de saldos de vacaciones. Elaboración propia.

**Tabla 13:** *Commits relacionados con la documentación de los servicios en el Sprint 1*

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| :---- | :---- | :----: | :---- | :---- | :----: |
| Performily-Mobile/flowboard-mobile-service | workspace | 29fbd16 | build: add springdoc openapi and pluralize dependencies | — | 30/09/2026 |
| Performily-Mobile/flowboard-mobile-service | workspace | 0c1a236 | feat: add rest resources and assemblers | — | 30/09/2026 |
| Performily-Mobile/flowboard-mobile-service | workspace | 736eb5a | feat: expose rest controllers | — | 30/09/2026 |
| Performily-Mobile/flowboard-mobile-service | request | 43a45a5 | feat(request): add rest resources and assemblers | — | 02/10/2026 |
| Performily-Mobile/flowboard-mobile-service | wellbeing | b348764 | feat(wellbeing): add rest controllers, resources and assemblers | — | 03/10/2026 |
| Performily-Mobile/flowboard-mobile-service | benefits | c659c29 | feat(benefits): add rest controllers, resources and assemblers | — | 04/10/2026 |
| Performily-Mobile/flowboard-mobile-service | payroll | d672d84 | feat(payroll): expose payslip and payroll period endpoints for employees and HR | — | 06/10/2026 |
| Performily-Mobile/flowboard-mobile-service | main | 4a6ec68 | feat: add root redirect to swagger and health endpoint | — | 07/10/2026 |

*Nota.* Elaboración propia a partir del historial de GitHub.

#### 4.2.1.8. Software Deployment Evidence for Sprint Review

En el Sprint 1 el despliegue abarcó el Landing Page, el RESTful API y la base de datos. El Landing Page se publicó en GitHub Pages desde la rama `main` del repositorio `flowboard-mobile-landing-page`. Para el API se creó la instancia de MySQL en Aiven, que es la base de datos compartida por todo el equipo durante el desarrollo, se agregó al repositorio un Dockerfile de dos etapas con Eclipse Temurin 25 y se configuró el perfil `prod` con la validación del esquema y el puerto asignado por la plataforma; luego se creó el Web Service en Render a partir de la rama `main`. Durante la configuración de Aiven el equipo encontró que la plataforma exige llave primaria en todas las tablas (`sql_require_primary_key`), por lo que la tabla de rangos de umbrales, que Hibernate no podía crear, se creó con una llave primaria compuesta. La distribución de la aplicación por Firebase App Distribution queda para el Sprint 2, después de apuntar la aplicación a la URL pública del API.

**Figura 134:** *Configuración de GitHub Pages del Landing Page*

![GitHub Pages](assets/Chapter-4/deploy-github-pages.png)

*Nota.* Publicación desde la rama `main` y URL del sitio. Elaboración propia.

**Figura 135:** *Servicio MySQL en Aiven*

![Aiven](assets/Chapter-4/deploy-aiven.png)

*Nota.* Instancia MySQL 8.4 gestionada, en estado Running, con los datos de conexión (la contraseña permanece oculta). Elaboración propia.

**Figura 136:** *Web Service del API en Render*

![Render](assets/Chapter-4/deploy-render.png)

*Nota.* Web Service con runtime Docker, rama `main`, plan gratuito, último despliegue en estado Live y URL pública. Elaboración propia.

**Figura 137:** *API desplegado respondiendo en Swagger UI*

![API desplegado](assets/Chapter-4/deploy-api-swagger.png)

*Nota.* La raíz del servicio redirige a la documentación. Elaboración propia.

Landing Page desplegado: https://performily-mobile.github.io/flowboard-mobile-landing-page/

RESTful API desplegado: https://flowboard-mobile-service.onrender.com

**Tabla 14:** *Commits relacionados con el despliegue en el Sprint 1*

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| :---- | :---- | :----: | :---- | :---- | :----: |
| Performily-Mobile/flowboard-mobile-service | attendance | 5351d1c | chore: configure profiles, i18n messages and jpa auditing | — | 30/09/2026 |
| Performily-Mobile/flowboard-mobile-service | main | 76e972f | feat(): add deployment configuration | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-service | main | 4a6ec68 | feat: add root redirect to swagger and health endpoint | — | 07/10/2026 |
| Performily-Mobile/flowboard-mobile-service | develop | 110812e | fix(benefits): never stop startup when vacation balance seeding fails | — | 07/10/2026 |

*Nota.* Elaboración propia a partir del historial de GitHub.

#### 4.2.1.9. Team Collaboration Insights during Sprint

Durante el Sprint 1 el trabajo se organizó por bounded context: cada integrante lideró uno o dos contextos de punta a punta, desde el modelo de dominio del API hasta las pantallas de la aplicación, en su propia rama. Esta forma de trabajo permitió avanzar en paralelo sin bloquearse, porque los contratos entre contextos ya estaban definidos en el Context Mapping del Capítulo II y cada uno consumía los demás a través de una capa anticorrupción.

- **Distribución del trabajo:** Vasquez Llave, Oscar Lizandro construyó el Landing Page, la base del API y de la aplicación (sistema de diseño, red, navegación por rol) y el bounded context Workspace, del que dependen los demás. Ávila De La Cruz, Darío Fabián implementó Attendance; Diaz Villalba, Diego Alonso implementó Request y la configuración de despliegue; Esquicha Alcántara, Diego Alonso implementó Payroll; y Galvez Meza, Salym Pool implementó Benefits y Wellbeing.
- **Integración:** los bounded contexts se integraron en `develop` mediante merges desde sus ramas. Al final del Sprint se abrió una rama `fixes` para corregir en conjunto las validaciones y los mensajes de error detectados al probar los flujos completos.
- **Lecciones:** la base de datos compartida en Aiven obligó a coordinar los cambios de esquema entre integrantes, y la exigencia de llave primaria de Aiven se descubrió tarde. Para el Sprint 2 el equipo acordó crear el esquema con un script versionado, usar el prefijo `feature/` en las ramas y abrir pull requests en lugar de merges directos para que la revisión quede registrada.

En total, el Sprint 1 registró 11 commits en el Landing Page, 64 en el API y 96 en la aplicación nativa, sin contar los merges.

**Tabla 15:** *Commits por integrante en el Sprint 1*

| Integrante | GitHub Username | Landing Page | RESTful API | Aplicación nativa | Total |
| :---- | :---- | :---: | :---: | :---: | :---: |
| Ávila De La Cruz, Darío Fabián | Darioout7 | 0 | 16 | 26 | 42 |
| Diaz Villalba, Diego Alonso | DiazVillalbaDiego | 0 | 13 | 16 | 29 |
| Esquicha Alcántara, Diego Alonso | DiegoEsquich | 0 | 3 | 10 | 13 |
| Galvez Meza, Salym Pool | SalymGalvez21 | 0 | 13 | 8 | 21 |
| Vasquez Llave, Oscar Lizandro | oscarlizandro | 11 | 19 | 36 | 66 |
| **Total** | | **11** | **64** | **96** | **171** |

*Nota.* Elaboración propia a partir del historial de GitHub, sin contar merges.

**Figura 138:** *Analíticos de colaboración del repositorio del Landing Page*

![Insights del Landing Page](assets/Chapter-4/insights-landing.png)

*Nota.* GitHub Insights › Contributors. Elaboración propia.

**Figura 139:** *Analíticos de colaboración del repositorio del RESTful API*

![Insights del API](assets/Chapter-4/insights-service.png)

*Nota.* GitHub Insights › Contributors. Elaboración propia.

**Figura 140:** *Analíticos de colaboración del repositorio de la aplicación nativa*

![Insights de la aplicación](assets/Chapter-4/insights-app.png)

*Nota.* GitHub Insights › Contributors. Elaboración propia.

Los analíticos muestran que la mayor actividad se concentró entre el 30 de septiembre y el 7 de octubre, cuando se trabajó en paralelo sobre los seis bounded contexts. El Landing Page tiene un único autor porque se asignó completo a un integrante para liberar al resto hacia el API y la aplicación. La diferencia en número de commits entre integrantes responde también al tamaño de los commits: algunos integrantes agruparon una capa completa por commit, mientras que otros hicieron un commit por clase.

### 4.2.2. Sprint 2

#### 4.2.2.1. Sprint Planning 2

El Sprint 2 tuvo como propósito cerrar el alcance funcional del RESTful API con el bounded context IAM, que había quedado fuera del Sprint 1, y llevar la solución a la segunda plataforma del curso con la aplicación cross-platform en Flutter. En la reunión de planificación el equipo acordó tres frentes: implementar la autenticación y la autorización por token de punta a punta (API, aplicación nativa y aplicación Flutter), portar a Flutter los bounded contexts ya entregados en la aplicación nativa respetando la misma arquitectura por capas, y completar en la aplicación nativa la vista del colaborador, que en el Sprint 1 solo se había entregado para Recursos Humanos. Se dejaron para el Sprint 3 la notificación de cambio de estado de las solicitudes (US36), el bounded context Wellbeing en Flutter, la integración con Firebase Cloud Messaging y la distribución de la aplicación por Firebase App Distribution.

**Tabla 16:** *Sprint Planning 2*

| Sprint # | Sprint 2 |
| :---- | :---- |
| **Sprint Planning Background** | |
| Date | 2026-10-19 |
| Time | 07:00 PM |
| Location | Discord (virtual) |
| Prepared By | Esquicha Alcántara, Diego Alonso |
| Attendees (to planning meeting) | Ávila De La Cruz, Darío Fabián / Diaz Villalba, Diego Alonso / Esquicha Alcántara, Diego Alonso / Galvez Meza, Salym Pool / Vasquez Llave, Oscar Lizandro |
| Sprint 1 Review Summary | El Sprint 1 cerró con 168 Story Points entregados. Quedaron desplegados el Landing Page en GitHub Pages y el RESTful API en Render con MySQL en Aiven, con seis de los siete bounded contexts (Workspace, Attendance, Request, Benefits, Payroll y Wellbeing) documentados en Swagger UI. La aplicación nativa se entregó con la vista de Recursos Humanos conectada al API. Las entrevistas de validación y la evaluación heurística identificaron cuatro problemas de usabilidad, de severidad 1 a 3. El TB1 obtuvo 19 de 20 puntos y la única observación de la rúbrica fue el criterio Device-tested Native Mobile Application(s), con 2.5 de 3.5 puntos. Al revisar la entrega contra ese criterio, el equipo identificó que la aplicación solo implementaba los User Flows de Recursos Humanos (UF-05 y UF-06), que el Sprint Backlog 1 marcaba como terminadas tareas de la vista del colaborador que se entregaban recién en el Sprint 2, y que el informe no mostraba la aplicación ejecutándose en un dispositivo físico. Por ello, el Sprint 2 prioriza la vista del colaborador, que habilita los User Flows UF-01 a UF-03, y la evidencia de ejecución en dispositivo físico. |
| Sprint 1 Retrospective Summary | Trabajar por bounded context en ramas propias permitió avanzar en paralelo, pero la base de datos compartida en Aiven obligó a coordinar los cambios de esquema entre integrantes y la exigencia de llave primaria se descubrió tarde. Para el Sprint 2 se acordó versionar los cambios de esquema con una herramienta de migraciones, mantener una rama por bounded context en cada repositorio e integrar en `develop` antes de publicar en `main`. |
| **Sprint Goal & User Stories** | |
| Sprint 2 Goal | *Our focus is on* proteger el RESTful API con autenticación por token y control de acceso por rol, y entregar la aplicación en Flutter con los bounded contexts de la aplicación nativa, salvo Wellbeing, que se implementará en Flutter en el Sprint 3. *We believe it delivers* a los colaboradores y al personal de Recursos Humanos un acceso propio y seguro a su información laboral, en el que cada persona ve solo lo que le corresponde, desde la plataforma móvil que use. *This will be confirmed when* un colaborador inicie sesión con su contraseña temporal, la cambie y consulte sus solicitudes, su asistencia y sus boletas sin ver datos de otros colaboradores, y un usuario de Recursos Humanos restablezca la contraseña de una cuenta y cambie su rol, tanto en la aplicación nativa como en la aplicación Flutter contra el API desplegado. |
| Sprint 2 Velocity | 27 Story Points |
| Sum of Story Points | 27 Story Points de ítems nuevos del Product Backlog (10 ítems: US01-US07, TS02 y TS04), más la implementación en Flutter de los Epics ya entregados en la aplicación nativa, estimada en horas en el Sprint Backlog 2. |

*Nota.* Elaboración propia.

#### 4.2.2.2. Aspect Leaders and Collaborators

Los aspectos del Sprint 2 corresponden al nuevo bounded context IAM, a los bounded contexts que se portaron a Flutter o se completaron en la aplicación nativa, a la base de la aplicación Flutter y al despliegue. Igual que en el Sprint 1, cada aspecto tiene un líder que lo implementa de punta a punta y el resto del equipo colabora con la revisión y la integración en `develop`. En IAM, Ávila De La Cruz, Darío Fabián implementó el API y la aplicación nativa, y Diaz Villalba, Diego Alonso implementó la versión en Flutter.

**Tabla 17:** *Leadership-and-Collaboration Matrix del Sprint 2*

| Team Member (Last Name, First Name) | GitHub Username | IAM | Workspace | Attendance | Request | Benefits | Payroll | Dashboard | Flutter Base | Deployment |
| :---- | :---- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Ávila De La Cruz, Darío Fabián | Darioout7 | L | C | L | C | C | C | C | C | C |
| Diaz Villalba, Diego Alonso | DiazVillalbaDiego | C | C | C | L | C | C | C | C | L |
| Esquicha Alcántara, Diego Alonso | DiegoEsquich | C | C | C | C | C | L | C | C | C |
| Galvez Meza, Salym Pool | SalymGalvez21 | C | C | C | C | L | C | C | C | C |
| Vasquez Llave, Oscar Lizandro | oscarlizandro / Ixooc | C | L | C | C | C | C | L | L | C |

*Nota.* L = Leader, C = Collaborator. Vasquez Llave, Oscar Lizandro registra commits con dos cuentas de GitHub (oscarlizandro e Ixooc). Elaboración propia.

#### 4.2.2.3. Sprint Backlog 2

El objetivo del Sprint 2 fue completar el Epic de identidad y acceso (EP01) en los tres productos de software y construir la aplicación cross-platform en Flutter. Las User Stories se descompusieron en Engineering Tasks por producto (API, aplicación nativa y aplicación Flutter), estimadas entre 4 y 8 horas cada una, y se asignaron según la matriz de líderes. Las tasks de la aplicación Flutter se vinculan a las User Stories que ya se habían implementado en la aplicación nativa durante el Sprint 1, porque implementan el mismo comportamiento sobre la segunda plataforma. El tablero del Sprint se gestionó en Trello.

**Figura 141:** *Tablero del Sprint 2 en Trello*

![Tablero del Sprint 2 en Trello](assets/Chapter-4/sprint2-backlog-trello.png)

*Nota.* Tablero Sprint Backlog 2 - Moviles en Trello con las columnas To Do, In Process, To Review y Done. Elaboración propia.

Enlace del tablero: https://trello.com/b/ANDhShAa/sprint-backlog-2-moviles

**Tabla 18:** *Sprint Backlog 2*

| User Story Id | User Story Title | Task Id | Task Title | Description | Estimation (Hours) | Assigned To | Status |
| :----: | :---- | :----: | :---- | :---- | :----: | :---- | :----: |
| TS02 | Autenticación y autorización del API | T01 | Modelo de cuentas y migraciones | Crear las entidades `UserAccount` y `RevokedToken` con sus repositorios JPA y configurar Flyway sobre la base existente en Aiven. | 4 | Darío | Done |
| TS02 | Autenticación y autorización del API | T02 | Seguridad con JWT | Configurar Spring Security con filtro JWT, secreto y tiempo de vida por variables de entorno, y rutas públicas para login, Swagger y `/health`. | 5 | Darío | Done |
| US01 | Generación automática de credenciales | T03 | Cuentas a partir del ciclo de vida del colaborador | Escuchar los eventos de Workspace para crear la cuenta con contraseña temporal al registrar un colaborador y deshabilitarla al cesarlo, con un seeder opcional de cuentas. | 4 | Darío | Done |
| US02, US04 | Inicio y cierre de sesión | T04 | Endpoints de inicio y cierre de sesión | Implementar `POST /auth/login`, que devuelve el token, el rol, el colaborador y si debe cambiar la contraseña, y `POST /auth/logout`, que revoca el token. | 4 | Darío | Done |
| US03 | Cambio obligatorio de contraseña temporal | T05 | Endpoint de cambio de contraseña | Validar la contraseña actual y la política (8 caracteres, mayúscula, minúscula, dígito y símbolo), emitir un token nuevo y revocar el anterior. | 4 | Darío | Done |
| US05, US06 | Cambio de rol / Restablecimiento de contraseña | T06 | Endpoints de administración de cuentas | Implementar el cambio de rol, que impide dejar a la organización sin una cuenta de Recursos Humanos activa, y el restablecimiento con contraseña temporal que invalida las sesiones abiertas. | 4 | Darío | Done |
| US07 | Restricción de acceso por rol | T07 | Protección de los endpoints de Attendance | Exigir el rol de Recursos Humanos en las consultas generales y tomar la identidad del token en las marcaciones propias. | 4 | Darío | Done |
| US02, US03 | Inicio de sesión / Cambio de contraseña | T08 | Dominio y casos de uso de IAM en la aplicación nativa | Implementar las entidades, el repositorio, los DTOs remotos y los casos de uso de inicio de sesión, cambio de contraseña y cierre de sesión. | 6 | Darío | Done |
| US02, US03 | Inicio de sesión / Cambio de contraseña | T09 | Pantallas de IAM en la aplicación nativa | Pantallas de login, cambio de contraseña, seguridad de la cuenta y términos legales con su ViewModel y NavGraph. | 6 | Darío | Done |
| US04, TS02 | Cierre de sesión / Autenticación | T10 | Sesión cifrada y red en la aplicación nativa | Guardar la sesión en almacenamiento cifrado, enviar el token con un interceptor, cerrar la sesión ante un 401 y configurar la URL base del API con `BuildConfig`. | 5 | Darío | Done |
| US05, US06 | Cambio de rol / Restablecimiento de contraseña | T11 | Administración de cuentas en la aplicación nativa | Pantalla de cuentas para Recursos Humanos con cambio de rol y restablecimiento de contraseña. | 4 | Darío | Done |
| US02-US06 | IAM en Flutter | T12 | Dominio y casos de uso de IAM en Flutter | Implementar las entidades, los value objects, los casos de uso, el gestor de sesión, el servicio remoto, los DTOs y los mappers. | 6 | Diego Díaz | Done |
| US02-US06 | IAM en Flutter | T13 | Pantallas de IAM en Flutter | Pantallas de login con recuperación de acceso y términos legales, cambio de contraseña, cuenta y seguridad, y cuentas de colaboradores para Recursos Humanos. | 6 | Diego Díaz | Done |
| TS02 | Autenticación y autorización del API | T14 | Sesión segura en Flutter | Guardar la sesión con `flutter_secure_storage`, exigir el inicio de sesión antes de la aplicación, enviar el token desde el cliente HTTP y reportar las sesiones expiradas. | 4 | Diego Díaz | Done |
| TS04 | Paginación, filtrado y ordenamiento | T15 | Paginación de solicitudes en el API | Agregar los value objects de paginación, las consultas paginadas con filtros y orden, e índices por solicitante y aprobador. | 5 | Diego Díaz | Done |
| TS04 | Paginación, filtrado y ordenamiento | T16 | Paginación de asistencia en el API | Exponer `GET /attendance/records` paginado, optimizar las consultas por área y documentar los endpoints de Attendance. | 4 | Darío | Done |
| US29, US33 | Ruteo / Aprobación de solicitudes | T17 | Reglas de aprobación | Impedir que un colaborador resuelva su propia solicitud, admitir un comentario al aprobar, permitir corregir el periodo al reenviar y trasladar a Recursos Humanos las pendientes de un aprobador cesado. | 5 | Diego Díaz | Done |
| TS04 | Paginación, filtrado y ordenamiento | T18 | Solicitudes paginadas en la aplicación nativa | Leer las respuestas paginadas, filtrar y contar en el servidor, cargar más al desplazarse y agregar Mis solicitudes para Recursos Humanos. | 5 | Diego Díaz | Done |
| TS04 | Paginación, filtrado y ordenamiento | T19 | Asistencia paginada en la aplicación nativa | Agregar la paginación al repositorio de asistencia, el ViewModel de registros y la navegación a la asistencia personal. | 5 | Darío | Done |
| US19, US22, US30, US40 | Vista del colaborador | T20 | Panel del colaborador en la aplicación nativa | Panel de inicio con asistencia propia, saldo de vacaciones, solicitudes y beneficios. | 5 | Oscar | Done |
| US44 | Consulta de boletas propias | T21 | Boletas del colaborador en la aplicación nativa | Pestaña de boletas con selector de año y visor de la boleta. | 4 | Oscar | Done |
| — | Sistema de diseño | T22 | Componentes compartidos en la aplicación nativa | Pestañas, buscador, encabezado colapsable, barra de acciones y barra superior comunes a todas las pantallas. | 6 | Oscar | Done |
| — | Base de la aplicación Flutter | T23 | Shell y navegación por rol en Flutter | Cliente HTTP, inyección de dependencias, proveedor de sesión, barra inferior por rol y navegación independiente por pestaña. | 6 | Oscar | Done |
| — | Base de la aplicación Flutter | T24 | Sistema de diseño en Flutter | Tokens, tema, superficies, tarjetas, hojas, diálogos y placeholders de carga. | 6 | Oscar | Done |
| US08-US20 | Workspace en Flutter | T25 | Dominio e infraestructura de Workspace en Flutter | Entidades, value objects, casos de uso, servicios remotos, mappers y almacenamiento local de documentos. | 6 | Oscar | Done |
| US08-US20 | Workspace en Flutter | T26 | Pantallas de Workspace en Flutter | Pantallas de colaboradores, detalle, perfil propio y organigrama con estados de carga. | 6 | Oscar | Done |
| — | Dashboard en Flutter | T27 | Panel de Recursos Humanos en Flutter | Panel con saludo e indicadores, rutas del dashboard, acceso a notificaciones y cambio de pestaña desde las pantallas. | 4 | Oscar | Done |
| US21-US25 | Attendance en Flutter | T28 | Dominio e infraestructura de Attendance en Flutter | Entidades, value objects, casos de uso de marcación, justificación y consultas, servicio remoto y repositorio. | 6 | Darío | Done |
| US21-US25 | Attendance en Flutter | T29 | Pantallas de Attendance en Flutter | Pantallas de gestión de asistencia por área y por colaborador, horas trabajadas, justificación y asistencia propia. | 6 | Darío | Done |
| US26-US35 | Request en Flutter | T30 | Dominio e infraestructura de Request en Flutter | Entidades, casos de uso, servicios remotos, mappers, adaptadores anticorrupción y almacenamiento local de adjuntos. | 7 | Diego Díaz | Done |
| US26-US35 | Request en Flutter | T31 | Pantallas de Request en Flutter | Asistente de nueva solicitud con validación de saldo, detalle con historial, cancelación y reenvío, bandeja del aprobador y catálogo de tipos. | 8 | Diego Díaz | Done |
| US37-US42 | Benefits en Flutter | T32 | Dominio e infraestructura de Benefits en Flutter | Entidades, value objects, casos de uso de catálogo, asignaciones y saldo, servicios remotos, mappers y caché local del saldo de vacaciones. | 6 | Salym | Done |
| US37-US42 | Benefits en Flutter | T33 | Pantallas de Benefits en Flutter | Pantallas de Recursos Humanos, beneficios del colaborador y saldo de vacaciones. | 6 | Salym | Done |
| US43-US46 | Payroll en Flutter | T34 | Dominio e infraestructura de Payroll en Flutter | Entidades, value objects, casos de uso de periodos y boletas, servicios remotos, mapper y almacenamiento local de archivos. | 6 | Diego Esquicha | Done |
| US43, US45, US46 | Payroll en Flutter | T35 | Pantallas de Payroll para Recursos Humanos en Flutter | Carga y validación de boletas, publicación del periodo y control del estado de pago por área. | 6 | Diego Esquicha | Done |
| US44 | Consulta de boletas propias | T36 | Boletas propias con verificación de identidad en Flutter | Pantallas de boletas propias y visor, desbloqueadas con huella, rostro o el bloqueo del dispositivo mediante `local_auth`. | 5 | Diego Esquicha | Done |
| TS06 | Despliegue de los productos digitales | T37 | Endpoint de salud del servicio | Exponer `GET` y `HEAD /health` con verificación de la base de datos para monitorear la disponibilidad del API desplegado. | 4 | Salym | Done |

*Nota.* Elaboración propia.

#### 4.2.2.4. Development Evidence for Sprint Review

Durante el Sprint 2 el equipo trabajó sobre los tres repositorios de software. El Landing Page no tuvo cambios en este Sprint y se mantiene publicado en GitHub Pages con la versión del Sprint 1.

En el **RESTful API** se implementó el bounded context IAM: las cuentas de usuario y los tokens revocados, la seguridad con JWT sobre Spring Security, el servicio de cuentas y sesiones, la fachada para consultar colaboradores de Workspace, la creación de cuentas a partir de los eventos del ciclo de vida del colaborador y un seeder opcional de cuentas. Se configuró Flyway para versionar el esquema. En Request se paginaron todos los listados con filtros y orden, se agregaron índices y se incorporaron nuevas reglas de aprobación. En Attendance se protegieron los endpoints según el rol y se agregaron consultas paginadas. En la infraestructura compartida se expuso un endpoint público de salud con verificación de la base de datos.

En la **aplicación nativa** se integró IAM con la sesión cifrada, el interceptor que envía el token, el cierre de sesión ante un 401 y las pantallas de login, cambio de contraseña, seguridad de la cuenta y administración de cuentas. Se completó la vista del colaborador con su panel de inicio y la pestaña de boletas, se unificaron los componentes del sistema de diseño y se adaptaron las listas de solicitudes y asistencia a las respuestas paginadas del API.

En la **aplicación Flutter** se construyó la base del proyecto (inyección de dependencias, sesión, barra inferior por rol, navegación por pestaña y sistema de diseño) y se implementaron los bounded contexts IAM, Workspace, Attendance, Request, Benefits y Payroll, además del panel de Recursos Humanos. Cada bounded context conserva las capas domain, application, infrastructure y presentation de la aplicación nativa y consume el mismo API desplegado.

A continuación se presentan los commits de cada repositorio, sin contar los merges. El cuerpo de los mensajes se omite cuando el commit no lo tiene.

**Tabla 19:** *Commits del repositorio del RESTful API en el Sprint 2*

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| :---- | :---- | :----: | :---- | :---- | :----: |
| Performily-Mobile/flowboard-mobile-service | attendance | e3a1ce4 | feat(attendance): add recalculation and queries | — | 23/10/2026 |
| Performily-Mobile/flowboard-mobile-service | attendance | 7b487e2 | feat(attendance): optimize attendance lookups and closing | — | 23/10/2026 |
| Performily-Mobile/flowboard-mobile-service | attendance | f978ce6 | feat(attendance): add reads and protect writes | — | 23/10/2026 |
| Performily-Mobile/flowboard-mobile-service | request | 4fbaadb | perf(request): fetch request type in list queries and load collections in batches | — | 29/10/2026 |
| Performily-Mobile/flowboard-mobile-service | request | 69e8bbf | perf(request): add indexes for requester and approver queries | — | 29/10/2026 |
| Performily-Mobile/flowboard-mobile-service | request | e3b3e7c | perf(request): update the stored request instead of rebuilding it on save | — | 29/10/2026 |
| Performily-Mobile/flowboard-mobile-service | develop | 1e5b8f9 | feat(shared): add pagination value objects | — | 29/10/2026 |
| Performily-Mobile/flowboard-mobile-service | request | 8e59c91 | feat(request): add paged request queries to the repository | — | 29/10/2026 |
| Performily-Mobile/flowboard-mobile-service | request | e2b5829 | feat(request): paginate request list endpoints | — | 29/10/2026 |
| Performily-Mobile/flowboard-mobile-service | request | a27c961 | feat(request): add paginated endpoint to get all requests | — | 29/10/2026 |
| Performily-Mobile/flowboard-mobile-service | request | 4da9270 | fix(request): move pending requests of a terminated approver to HR staff | — | 02/11/2026 |
| Performily-Mobile/flowboard-mobile-service | request | efc6855 | feat(request): allow correcting the period when resubmitting | — | 02/11/2026 |
| Performily-Mobile/flowboard-mobile-service | request | afdd303 | feat(request): add an optional comment when approving | — | 02/11/2026 |
| Performily-Mobile/flowboard-mobile-service | request | a85af39 | feat(request): replace the fields of a request type on update | — | 02/11/2026 |
| Performily-Mobile/flowboard-mobile-service | request | a05cbf2 | feat(request): replace the fields of a request type on update | — | 02/11/2026 |
| Performily-Mobile/flowboard-mobile-service | request | 5006586 | fix(request): prevent an employee from resolving their own request | — | 02/11/2026 |
| Performily-Mobile/flowboard-mobile-service | request | 4b57979 | feat(request): filter all requests by approver and several statuses and sort pending requests | — | 02/11/2026 |
| Performily-Mobile/flowboard-mobile-service | iam | 3981ab5 | feat(iam): add revoked token entity | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-service | iam | 71d031b | feat(iam): add user account entity | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-service | iam | cedf40f | feat(iam): add IAM JPA repositories | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-service | iam | ad4e0ff | feat(iam): add optional IAM account seeder | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-service | iam | bf72d08 | feat(iam): add JWT-based IAM security configuration | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-service | iam | 9d9c8bd | feat(iam): add IAM account and session service | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-service | iam | 41d3300 | feat(iam): handle employee lifecycle events | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-service | iam | 9b82faf | feat(iam): add IAM employee lookup facade | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-service | iam | 282c83c | feat(iam): add IAM REST controller | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-service | iam | 2da8ab7 | feat(iam): configure IAM JWT and seed settings | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-service | iam | 6eacc28 | feat(iam): add Spring Security dependency | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-service | iam | e6fc324 | fix(iam): default credential version to 1 | — | 05/11/2026 |
| Performily-Mobile/flowboard-mobile-service | iam | 554fbb1 | feat(iam): configure Flyway database migrations | — | 05/11/2026 |
| Performily-Mobile/flowboard-mobile-service | iam | 3cd0d65 | feat(iam): verify credential version default | — | 05/11/2026 |
| Performily-Mobile/flowboard-mobile-service | develop | 1be8544 | fix(shared): point swagger requests to the server that serves it | — | 07/11/2026 |
| Performily-Mobile/flowboard-mobile-service | attendance | 1438eda | fix(attendance): remove unused event imports | — | 07/11/2026 |
| Performily-Mobile/flowboard-mobile-service | attendance | b27745c | refactor(attendance): secure attendance APIs, add record queries | — | 07/11/2026 |
| Performily-Mobile/flowboard-mobile-service | attendance | 3002ac7 | feat(attendance): document APIs | — | 08/11/2026 |
| Performily-Mobile/flowboard-mobile-service | develop | fac34f7 | feat(shared): expose public /health endpoint with database check | — | 09/11/2026 |
| Performily-Mobile/flowboard-mobile-service | develop | c2f0f14 | fix(iam): allow HEAD requests on /health for uptime monitoring | — | 09/11/2026 |

*Nota.* Elaboración propia a partir del historial de GitHub.

**Tabla 20:** *Commits del repositorio de la aplicación nativa en el Sprint 2*

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| :---- | :---- | :----: | :---- | :---- | :----: |
| Performily-Mobile/flowboard-mobile-native-application | develop | 8788f3b | feat(designsystem): add shared tabs, search, collapsing header and bottom action bar | — | 18/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | 8821104 | style(ui): unify tabs, spacing and bottom actions; fix tab navigation restoring inner screens | — | 18/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | ed8688a | feat(designsystem): add shared top bar and sheet header and apply them to every screen | — | 22/10/2026 |
| Performily-Mobile/flowboard-mobile-native-application | request | 665a4c1 | feat(request): read paginated responses from the request list endpoints | — | 03/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | request | 7c33a20 | perf(request): load all and resolved requests with a single call | — | 03/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | request | 3e6d1cd | feat(request): filter, sort and count requests on the server | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | request | 3f16f2c | feat(request): load more requests while scrolling | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | request | 9c01838 | feat(request): add my requests for HR staff and hide decisions on own requests | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | iam | b8e1e48 | feat(iam): add AuthSession entity | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | iam | e5df304 | feat(iam): add IamRepository interface and Account domain model | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | iam | a307a0c | feat(iam): add IamModule for dependency injection | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | iam | f548a91 | feat(iam): implement IamRepositoryImpl for authentication and account management | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | iam | 32e4247 | feat(iam): implement IamRepositoryImpl for authentication and account management | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | iam | 7dc7410 | feat(iam): add SecureSessionStore for encrypted session storage | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | iam | 36086c4 | feat(iam): add login, password change, account security, and admin account screens with ViewModel and NavGraph | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | iam | a4507d8 | feat(iam): add sign in, change password and sign out use cases | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | iam | 10e954d | refactor(iam): add compose material icons extended dependency and disable cleartext traffic | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | aff6dcc | feat(navigation): integrate iamNavGraph and authentication state in app shell | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | aad278b | fix(backup): exclude flowboard_iam_secure shared preferences from backup and data extraction | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | e51707f | feat(core): integrate IAM session into CurrentEmployeeProvider and add Auth interceptor | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | 22dd446 | feat: enable buildConfig and add BASE_URL | — | 06/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | 0d926a9 | feat(core): dynamically set Retrofit base URL | — | 06/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | 7c7b547 | refactor(di): simplify Retrofit base URL configuration in NetworkModule | — | 06/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | 5292890 | refactor(Network): use BuildConfig.BASE_URL for Retrofit configuration | — | 06/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | iam | 623884b | feat(iam): add Account domain entity | — | 06/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | iam | 6736793 | refactor(iam): update resetPassword return type to String and extract Account entity | — | 06/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | iam | 87c9315 | refactor(IAM): extract remote DTOs into separate files and update reset password response | — | 06/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | iam | a88b773 | fix(iam): handle temporary password return in password reset and fix Account import | — | 06/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | iam | d1c9230 | refactor(iam): split IamUseCases into individual use case files | — | 06/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | iam | 5a1107e | refactor(iam): handle temporary password in IamViewModel and update package imports | — | 06/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | iam | c8b28e0 | refactor(IAM): split IamScreens into separate composable screen files | — | 06/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | iam | 68e2f17 | fix(iam): remove unused imports in AccountSecurityScreen | — | 06/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | 144e7ba | fix(designsystem): move the collapsing header only when the list really scrolls | — | 07/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | 15e263f | feat(Auth): handle 401 session expiration and configure dynamic API base URL | — | 07/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | bd1c9cb | fix(build): point debug builds to Render and allow a local backend | — | 07/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | iam | 2ccfd29 | fix(iam): sign out when the server rejects the token | — | 07/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | iam | 4cf1656 | refactor(IAM): update login screen | — | 07/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | iam | dad40f8 | feat(iam): redesign LegalScreen | — | 07/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | iam | b62206f | feat(iam): redesign AccountSecurityScreen | — | 07/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | iam | af51f1d | refactor(IAM): update UI for admin accounts and password change screens | — | 07/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | attendance | e9ccfdd | feat(attendance): add UI state, ViewModel for attendance records | — | 07/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | attendance | 9c63c7d | feat(Attendance): add employee counts, handle empty employee records, and implement pagination in records screen | — | 07/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | attendance | 63e6d18 | feat(attendance): add paginated getRecords support to AttendanceRepository and update summary model | — | 07/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | attendance | 2a7fb81 | feat(attendance): implement paginated records and optimize area attendance fetching | — | 07/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | attendance | 3dc83b2 | refactor(attendance): replace FlowboardTabs with FilterChip in AttendanceSectionTabs | — | 07/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | dashboard | edb5b96 | feat(dashboard): add employee home dashboard with own attendance, vacation, requests and benefits | — | 07/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | attendance | 33dbc18 | feat(Attendance): add navigation to personal attendance | — | 08/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | ba0d464 | feat(payroll): add employee payslips tab with year selector and payslip viewer | — | 09/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | e93bf12 | style(ui): fill tab track, standardize account screens, button heights and text styles | — | 09/11/2026 |

*Nota.* Elaboración propia a partir del historial de GitHub.

**Tabla 21:** *Commits del repositorio de la aplicación Flutter en el Sprint 2*

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| :---- | :---- | :----: | :---- | :---- | :----: |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 21c36b2 | Initial commit | — | 28/10/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | ece1dad | chore(features): add DDD folder structure for the seven bounded contexts | — | 29/10/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 62b9bcb | feat(core): add design system theme with colors, typography, shapes and spacing | — | 29/10/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | d61b438 | feat(core): add design system icons and shared components | — | 29/10/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 3f7c925 | feat(core): add shared kernel value objects | — | 29/10/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 00063ec | feat(core): add api client and api exception | — | 29/10/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | c8ebceb | chore(features): add dependency registration stubs for each bounded context | — | 29/10/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 58088d4 | feat(core): add session provider and dependency injection | — | 29/10/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 8a3f4ec | feat(core): add app shell with role based bottom bar and per tab navigation | — | 29/10/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 752c31e | docs: describe architecture and branching | — | 29/10/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 8cb87c1 | chore(deps): add intl, flutter_localizations, file_picker, url_launcher and path_provider | — | 01/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 5b66531 | feat(core): add liquid glass tokens and glass-aware theme | — | 01/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 3987999 | feat(core): add glass surface, card, sheet and dialog components | — | 01/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | d6d2b6c | feat(core): add pulsing skeleton placeholders | — | 01/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | a491057 | style(core): restyle shared components with flat surfaces and glass navigation | — | 01/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 93dd8d7 | feat(core): add base change notifier view model | — | 01/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 13346a7 | feat(core): add feature route registry, modal sync and per-tab navigators | — | 01/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 5b07438 | feat(core): add glass app shell with floating bottom bar | — | 01/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | workspace | be8748b | feat(workspace): add domain entities, value objects and repository contracts | — | 01/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | workspace | 6040097 | feat(workspace): add application use cases | — | 01/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | workspace | 39fe24f | feat(workspace): add remote services and DTOs | — | 01/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | workspace | e5e22fb | feat(workspace): add DTO to domain mappers | — | 01/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | workspace | f181112 | feat(workspace): add repository implementations and local document storage | — | 01/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | workspace | 66c96fa | feat(workspace): register dependencies and routes | — | 01/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | workspace | 1016d36 | feat(workspace): add ui states and view models | — | 01/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | workspace | 05e8131 | feat(workspace): add ui components | — | 01/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | workspace | acb9491 | feat(workspace): add screens with skeleton loading and navigation | — | 01/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | fcad97e | fix(designsystem): add AppScrollBehavior with damped android stretch | — | 02/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 4c2a2a3 | feat(navigation): add tab switcher to change bottom bar tabs from screens | — | 02/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 35be8f5 | feat(navigation): add dashboard routes and notifications icon | — | 02/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | dashboard | 0998490 | feat(dashboard): port HR dashboard with greeting header and glass design | — | 02/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | attendance | 52fca33 | feat(attendance): add attendance domain entities | — | 03/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | attendance | 1f8fc72 | feat(attendance): add attendance domain valueobjects | — | 03/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | attendance | 75894fa | feat(attendance): add attendance domain repository | — | 03/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | attendance | d4449fd | feat(attendance): add attendance JSON mapper | — | 03/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | attendance | 17ecd11 | feat(attendance): add attendance feature dependencies | — | 03/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | attendance | 230b054 | feat(attendance): add attendance remote DTOs | — | 03/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | attendance | 1c76e10 | feat(attendance): add remote attendance service | — | 03/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | attendance | 44204a2 | feat(attendance): implement attendance repository | — | 03/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | attendance | 283711e | feat(attendance): add attendance use case exports | — | 03/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | attendance | 333d66d | feat(attendance): add attendance query use cases | — | 03/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | attendance | 9c179b9 | feat(attendance): add attendance justification use case | — | 03/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | attendance | b4744db | feat(attendance): add punch registration use case | — | 03/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | attendance | 1821d00 | feat(attendance): add attendance view model | — | 03/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | attendance | 538bfc4 | feat(attendance): add attendance view models | — | 03/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | attendance | 8c430e3 | feat(attendance): add attendance view models | — | 03/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | attendance | 6bff19c | feat(attendance): add attendance UI state classes | — | 03/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | attendance | b549cc8 | feat(attendance): add presentation components | — | 03/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | attendance | 5b1163e | feat(attendance): add management screen | — | 03/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | attendance | 4694027 | feat(attendance): add screen entry points | — | 03/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | attendance | bbbedfc | feat(attendance): add route mapping | — | 03/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | attendance | 03a5e93 | fix(attendance): fix use case typing | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | attendance | f82d566 | fix(attendance): fix method return types | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | attendance | ff2f295 | fix(attendance): update attendance area dropdown value | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | attendance | 947a2df | fix(attendance): change lookup declarations | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | attendance | 3726eda | fix(attendance): type attendance repository results | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | attendance | d6787f1 | fix(attendance): fix API return types | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | attendance | 29eca4d | fix(attendance): fix screen compilation | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | attendance | ac2d720 | fix(attendance): fix hours return type | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | benefits | 2cfa8a1 | feat(benefits): add domain value objects | — | 06/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | benefits | 7e2c5cb | feat(benefits): add domain entities | — | 06/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | benefits | 1984d9b | feat(benefits): add repository contracts | — | 06/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | benefits | 7ea6cd2 | feat(benefits): add catalog and assignment use cases | — | 06/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | benefits | d6659b9 | feat(benefits): add vacation balance use cases | — | 06/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | benefits | efc1af6 | feat(benefits): add remote DTOs and services | — | 06/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | benefits | d9d7f06 | feat(benefits): add API mappers | — | 06/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | benefits | 8914a92 | feat(benefits): add offline vacation balance cache | — | 06/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | benefits | 884560b | feat(benefits): add workspace directory adapter | — | 06/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | benefits | 3f5207a | feat(benefits): implement benefits repositories | — | 06/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | benefits | 7725cac | feat(benefits): add UI state classes | — | 06/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | benefits | 3513971 | feat(benefits): add presentation components | — | 06/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | benefits | 286611f | feat(benefits): add view models | — | 06/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | benefits | a23cba7 | feat(benefits): add route names | — | 06/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | benefits | 77b4f18 | feat(benefits): add HR benefits screens | — | 06/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | benefits | 843ba1c | feat(benefits): add vacation balance screens | — | 06/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | benefits | c9d589e | feat(benefits): add employee benefits screens | — | 06/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | benefits | 1c59ebd | feat(benefits): add route mapping | — | 06/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | benefits | ca23db5 | feat(benefits): register benefits dependencies | — | 06/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | payroll | 29e11eb | feat(payroll): add get payslips | — | 08/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | payroll | ee53139 | feat(payroll): add viewer ui state | — | 08/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | payroll | 95cc1a8 | feat(payroll): add error messages | — | 08/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | payroll | 5c982ce | feat(payroll): add payslips view model dart | — | 08/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | payroll | 33a52f0 | feat(payroll): add payroll period and colors | — | 08/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | payroll | 86f0a67 | feat(payroll): add screen payslips | — | 08/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | payroll | 6104194 | feat(payroll): add payslips period v2 | — | 08/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | payroll | facdb30 | feat(payroll): add payment and areas | — | 08/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | payroll | 6285f7e | feat(payroll): add validate payslips detail | — | 08/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | payroll | a083efc | feat(payroll): add unlock payslips | — | 08/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | payroll | 5915880 | feat(payroll): add payroll mapper | — | 08/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | payroll | d7d06ea | feat(payroll): add payment period | — | 08/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | payroll | 7c1643e | feat(payroll): add payroll period service and glass | — | 08/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | payroll | 676052d | feat(payroll): add payslips upload storage | — | 08/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | payroll | 32f3cea | feat(payroll): add payroll fields and opener | — | 08/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | payroll | 16cb9d6 | feat(payroll): add payroll routes employee | — | 08/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | payroll | 8486c94 | feat(payroll): add payslips file storage v2 | — | 08/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | payroll | a75f43a | feat(payroll): add payslips download link use case | — | 08/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | payroll | 4baa53a | feat(payroll): add publication status | — | 08/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | payroll | 70ac643 | feat(payroll): add multiple choice in flutter | — | 08/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | request | 4a42be9 | feat(request): add domain entities, value objects and repository contracts | — | 11/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | request | 6cd6cda | feat(request): add application use cases | — | 11/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | request | abf738e | feat(request): add remote services and DTOs | — | 11/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | request | da261b3 | feat(request): add DTO to domain mappers | — | 11/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | request | 982fcc1 | feat(request): add repository implementations, ACL adapters and local attachment storage | — | 11/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | request | faca7eb | feat(request): add ui states and view models | — | 11/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | request | e4737c2 | feat(request): add ui components | — | 11/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | request | 9a65c70 | feat(request): add requests screen with my requests, approval inbox and HR views | — | 11/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | request | 6a645f8 | feat(request): add new request wizard with vacation balance check | — | 11/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | request | 6dd7bb3 | feat(request): add request detail with history, cancel and resubmit, and approver review | — | 11/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | request | addb8a6 | feat(request): add resolved requests and request type catalog with new type form | — | 11/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | request | 3acb74a | feat(request): add my requests for HR staff and link it from More | — | 11/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | iam | 51331e5 | refactor(dashboard): read pending requests from the request context | — | 11/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | iam | 9254320 | feat(iam): add domain entities, value objects and repository contracts | — | 11/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | iam | c32774b | feat(iam): add application use cases and session manager | — | 11/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | iam | 283c6df | feat(iam): add remote service, DTOs and mappers | — | 11/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | iam | 899ddab | chore(deps): add flutter_secure_storage | — | 11/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | request | cf8eece | fix(request): type the approver preview as nullable and use a null-aware element | — | 11/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | iam | 9c9982f | refactor(dashboard): remove unused request service and dto | — | 11/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | iam | 15a8f68 | feat(core): send the session token and report expired sessions in the api client | — | 11/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | iam | b283c6e | feat(iam): add secure session store, repository implementation and dependencies | — | 11/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | iam | 61172e2 | feat(iam): add ui states and view models | — | 11/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | iam | 676ce2b | feat(iam): add ui components | — | 11/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | iam | f1b4df9 | feat(iam): add login screen with access recovery and legal terms | — | 11/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | iam | 86506d1 | feat(iam): add password change screen | — | 11/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | iam | 8f70ea0 | feat(iam): add account and security screen and employee accounts for HR | — | 11/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | iam | 8f0e799 | feat(iam): require sign in before the app and use the session identity | — | 11/11/2026 |

*Nota.* Elaboración propia a partir del historial de GitHub.

#### 4.2.2.5. Testing Suite Evidence for Sprint Review

En el Sprint 2 las pruebas se concentraron en el bounded context IAM, porque de él depende que cada colaborador acceda únicamente a su propia información, como exige la Ley N.° 29733, y en la paginación de los listados, que cambió el contrato de los endpoints que ya consumían ambas aplicaciones. Las pruebas de aceptación de los Web Services se escriben en Gherkin bajo el enfoque BDD, a partir de los criterios de aceptación de las User Stories del Capítulo II, y los códigos de respuesta esperados corresponden a los que devuelve el API desplegado.

**Acceptance Tests de los Web Services (BDD)**

**US02 y US03: Inicio de sesión y cambio de la contraseña temporal** (`sign-in.feature`)

```gherkin
Feature: Sign in and temporary password change
  As an employee who signs in for the first time
  I want to authenticate and define my own password
  So that only I know my access key

  Background:
    Given an active account "ana.torres@acme.pe" with a temporary password

  Scenario: Sign in with a temporary password
    When the user signs in with "ana.torres@acme.pe" and the temporary password
    Then the response status is 200
    And the response contains a token, the role and the employee id
    And "mustChangePassword" is true

  Scenario Outline: Reject invalid sign in attempts
    When the user signs in with "<username>" and "<password>"
    Then the response status is <status>

    Examples:
      | username           | password      | status |
      | ana.torres@acme.pe | WrongPass1!   | 401    |
      |                    |               | 400    |

  Scenario Outline: Change the temporary password
    Given the user is signed in with the temporary password
    When the user changes the password to "<newPassword>"
    Then the response status is <status>

    Examples:
      | newPassword | status |
      | Flowboard#2026 | 200 |
      | flowboard      | 400 |
      | Short1!        | 400 |

  Scenario: The previous token stops working after the change
    Given the user changed the temporary password
    When the user calls a protected endpoint with the previous token
    Then the response status is 401
```

**US04: Cierre de sesión** (`sign-out.feature`)

```gherkin
Feature: Sign out
  As a user of the system
  I want to close my session
  So that nobody else can access my information from the same device

  Scenario: The token is revoked on sign out
    Given the user is signed in
    When the user signs out
    Then the response status is 204
    And a request with the same token returns 401
```

**US05, US06 y US07: Administración de cuentas y restricción por rol** (`account-management.feature`)

```gherkin
Feature: Account management restricted by role
  As HR staff
  I want to change roles and reset passwords
  So that I grant or remove privileges and give access back to employees

  Scenario: An employee cannot list the accounts
    Given the user is signed in with the role "EMPLOYEE"
    When the user requests the list of accounts
    Then the response status is 403

  Scenario: Reset the password of an employee
    Given the user is signed in with the role "HR_STAFF"
    And the account 8 is active
    When HR resets the password of the account 8
    Then the response status is 200
    And the response contains a temporary password
    And the next sign in of the account 8 has "mustChangePassword" true

  Scenario: Keep at least one active HR account
    Given the user is signed in with the role "HR_STAFF"
    And the account 1 is the only active HR account
    When HR changes the role of the account 1 to "EMPLOYEE"
    Then the response status is 422
```

**TS04: Paginación de las solicitudes** (`request-pagination.feature`)

```gherkin
Feature: Paginated request lists
  As a Developer
  I want list endpoints to support pagination, filters and sorting
  So that responses stay small and the apps load more items on demand

  Scenario: Get the first page of the requests of an employee
    Given the employee 3 has 25 requests
    When the client requests "/requests/me?requesterId=3&page=0&size=20"
    Then the response status is 200
    And the page contains 20 requests ordered from newest to oldest
    And the total of elements is 25

  Scenario: Filter all requests by several statuses
    When HR requests "/requests?status=APPROVED&status=REJECTED"
    Then the response status is 200
    And every request in the page is "APPROVED" or "REJECTED"

  Scenario: Reject an invalid page size
    When the client requests "/requests/me?requesterId=3&page=0&size=101"
    Then the response status is 400
```

**Tabla 22:** *Commits relacionados con Testing en el Sprint 2*

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| :---- | :---- | :----: | :---- | :---- | :----: |
| Performily-Mobile/flowboard-mobile-service | iam | 3981ab5 | feat(iam): add revoked token entity | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-service | iam | bf72d08 | feat(iam): add JWT-based IAM security configuration | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-service | iam | 9d9c8bd | feat(iam): add IAM account and session service | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-service | iam | 41d3300 | feat(iam): handle employee lifecycle events | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-service | develop | 1e5b8f9 | feat(shared): add pagination value objects | — | 29/10/2026 |
| Performily-Mobile/flowboard-mobile-service | request | e2b5829 | feat(request): paginate request list endpoints | — | 29/10/2026 |
| Performily-Mobile/flowboard-mobile-service | request | 5006586 | fix(request): prevent an employee from resolving their own request | — | 02/11/2026 |

*Nota.* Elaboración propia a partir del historial de GitHub.

#### 4.2.2.6. Execution Evidence for Sprint Review

Las figuras de esta sección documentan la ejecución funcional de los módulos implementados durante el Sprint 2 y sirven como evidencia del comportamiento observado en las aplicaciones.

Como resultado del Sprint 2 ambas aplicaciones exigen iniciar sesión antes de mostrar cualquier información, y la barra inferior se arma con el rol que devuelve el token. La aplicación nativa ya ofrece la vista del colaborador además de la de Recursos Humanos, y la aplicación Flutter reproduce los bounded contexts de la aplicación nativa conectada al mismo API desplegado.

**Aplicación nativa**

**Figura 142:** *Inicio de sesión en la aplicación nativa*

![Inicio de sesión en la aplicación nativa](assets/Chapter-4/sprint2-native-login.png)

*Nota.* Ingreso con usuario y contraseña y acceso a los términos legales. Elaboración propia.

**Figura 143:** *Cambio obligatorio de la contraseña temporal en la aplicación nativa*

![Cambio de contraseña en la aplicación nativa](assets/Chapter-4/sprint2-native-change-password.png)

*Nota.* Pantalla mostrada en el primer ingreso, con la política de contraseña. Elaboración propia.

**Figura 144:** *Administración de cuentas para Recursos Humanos en la aplicación nativa*

![Cuentas en la aplicación nativa](assets/Chapter-4/sprint2-native-accounts.png)

*Nota.* Listado de cuentas con cambio de rol y restablecimiento de contraseña. Elaboración propia.

**Figura 145:** *Panel de inicio del colaborador en la aplicación nativa*

![Panel del colaborador](assets/Chapter-4/sprint2-native-employee-dashboard.png)

*Nota.* Asistencia propia, saldo de vacaciones, solicitudes y beneficios del colaborador autenticado. Elaboración propia.

**Figura 146:** *Boletas del colaborador en la aplicación nativa*

![Boletas del colaborador](assets/Chapter-4/sprint2-native-payslips.png)

*Nota.* Pestaña de boletas con selector de año y visor. Elaboración propia.

**Aplicación Flutter**

**Figura 147:** *Inicio de sesión en la aplicación Flutter*

![Inicio de sesión en Flutter](assets/Chapter-4/sprint2-flutter-login.png)

*Nota.* Pantalla de ingreso con recuperación de acceso y términos legales. Elaboración propia.

**Figura 148:** *Panel de Recursos Humanos en la aplicación Flutter*

![Panel de Recursos Humanos en Flutter](assets/Chapter-4/sprint2-flutter-hr-dashboard.png)

*Nota.* Saludo, indicadores y barra inferior por rol. Elaboración propia.

**Figura 149:** *Personal y organigrama en la aplicación Flutter*

![Workspace en Flutter](assets/Chapter-4/sprint2-flutter-workspace.png)

*Nota.* Listado de colaboradores del bounded context Workspace. Elaboración propia.

**Figura 150:** *Gestión de asistencia en la aplicación Flutter*

![Attendance en Flutter](assets/Chapter-4/sprint2-flutter-attendance.png)

*Nota.* Registros de asistencia por área y por colaborador. Elaboración propia.

**Figura 151:** *Beneficios y saldo de vacaciones en la aplicación Flutter*

![Benefits en Flutter](assets/Chapter-4/sprint2-flutter-benefits.png)

*Nota.* Saldo de vacaciones con su fecha de sincronización y beneficios asignados. Elaboración propia.

**Figura 152:** *Solicitudes y bandeja de aprobación en la aplicación Flutter*

![Request en Flutter](assets/Chapter-4/sprint2-flutter-requests.png)

*Nota.* Mis solicitudes, bandeja del aprobador y vistas de Recursos Humanos. Elaboración propia.

**Figura 153:** *Verificación de identidad para ver las boletas en la aplicación Flutter*

![Verificación biométrica en Flutter](assets/Chapter-4/sprint2-flutter-payroll-biometric.png)

*Nota.* Solicitud de huella, rostro o bloqueo del dispositivo antes de mostrar la remuneración. Elaboración propia.

**Figura 154:** *Carga de boletas y estado de pagos en la aplicación Flutter*

![Payroll de Recursos Humanos en Flutter](assets/Chapter-4/sprint2-flutter-payroll-hr.png)

*Nota.* Carga de boletas del periodo y control del estado de pago por área. Elaboración propia.

**Concordancia con los User Flows**

La Tabla 23 relaciona los User Flows definidos en el Capítulo III con las pantallas que los implementan al cierre del Sprint 2. En el Sprint 1 solo estaban implementados los flujos de Recursos Humanos (UF-05 y UF-06); con la vista del colaborador y la aplicación Flutter, el Sprint 2 implementa también los flujos del colaborador.

**Tabla 23:** *Concordancia de los User Flows con la implementación del Sprint 2*

| User Flow | Aplicación nativa | Aplicación Flutter | Evidencia | Estado |
| :---- | :---- | :---- | :---- | :----: |
| UF-01 Consultar saldo de vacaciones y beneficios | Panel del colaborador, Mi saldo de vacaciones y Mis beneficios | Mi saldo de vacaciones (con caché local para consultarlo sin conexión) y Mis beneficios | Figuras 145 y 151 | Implementado |
| UF-02 Solicitar vacaciones y seguir el estado | Nueva solicitud, Mis solicitudes y detalle de la solicitud | Asistente de nueva solicitud con validación de saldo, Mis solicitudes y detalle con historial | Figura 152 | Implementado |
| UF-03 Consultar y descargar una boleta | Pestaña de boletas con selector de año y visor | Mis boletas con verificación de identidad (`local_auth`), visor y descarga | Figuras 146 y 153 | Implementado (verificación biométrica solo en Flutter) |
| UF-04 Resolver una solicitud desde la notificación | Bandeja de solicitudes pendientes y revisión de la solicitud | Bandeja de solicitudes pendientes y revisión de la solicitud | Figura 152 | Parcial: la resolución se hace desde la bandeja; la notificación (US36) pasa al Sprint 3 |
| UF-05 Registrar un nuevo colaborador | Registro de colaborador (Sprint 1) | Registro de colaborador | Figura 149 | Implementado |
| UF-06 Revisar la asistencia de un área | Asistencia por área (Sprint 1) | Reporte de asistencia por área | Figura 150 | Implementado |

*Nota.* Elaboración propia.

Enlace del video: https://upcedupe-my.sharepoint.com/:v:/g/personal/u202410478_upc_edu_pe/IQDItdpqES2xQa4Stw2TN8AHAe9j-pTWPL_j3oDnILj7Jvs?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=L9ceKA

#### 4.2.2.7. Services Documentation Evidence for Sprint Review

En el Sprint 2 se documentaron con OpenAPI Specification los endpoints nuevos y los que cambiaron de contrato. La documentación se sigue generando con springdoc-openapi y se publica con Swagger UI en el mismo servicio; además, se corrigió la configuración para que Swagger UI envíe las peticiones al mismo servidor que la sirve, lo que permite probar los endpoints directamente desde la versión desplegada. Desde este Sprint todos los endpoints, salvo el inicio de sesión, la documentación y /health, exigen el encabezado Authorization: Bearer <token>, que Swagger UI permite registrar con su botón *Authorize*. Los endpoints usan el prefijo /api/v1, salvo /health.

- Swagger UI desplegado: https://flowboard-mobile-service.onrender.com/swagger-ui/index.html
- Especificación OpenAPI: /v3/api-docs
- Repositorio: https://github.com/Performily-Mobile/flowboard-mobile-service

**Tabla 24:** *Endpoints documentados con OpenAPI en el Sprint 2*

| Bounded Context | Verbo HTTP | Endpoint | Acción | Parámetros | Respuesta |
| :---- | :----: | :---- | :---- | :---- | :----: |
| IAM | POST | `/auth/login` | Inicia sesión y devuelve el token, el rol, el colaborador y si debe cambiar la contraseña | Body: username, password | 200 |
| IAM | POST | `/auth/change-password` | Cambia la contraseña, emite un token nuevo y revoca el anterior | Header: Authorization<br>Body: currentPassword, newPassword | 200 |
| IAM | POST | `/auth/logout` | Cierra la sesión revocando el token | Header: Authorization | 204 |
| IAM | GET | `/accounts` | Lista las cuentas de usuario (solo Recursos Humanos) | Header: Authorization | 200 |
| IAM | PATCH | `/accounts/{id}/role` | Cambia el rol de una cuenta (solo Recursos Humanos) | Path: id<br>Body: role | 200 |
| IAM | POST | `/accounts/{id}/reset-password` | Restablece la contraseña y devuelve una temporal (solo Recursos Humanos) | Path: id | 200 |
| Request | GET | `/requests` | Página de solicitudes de todos los colaboradores, de la más reciente a la más antigua | Query: requesterId, status (repetible), requestTypeId, approverId, page, size | 200 |
| Request | GET | `/requests/me` | Página de solicitudes de un colaborador | Query: requesterId, status, page, size | 200 |
| Request | GET | `/requests/pending-approval` | Página de solicitudes pendientes de un aprobador | Query: approverId, requestTypeId, sort, page, size | 200 |
| Request | GET | `/requests/pending-approval/hr-staff` | Página de solicitudes pendientes de Recursos Humanos | Query: requestTypeId, sort, page, size | 200 |
| Attendance | GET | `/attendance/records` | Página de registros de asistencia (solo Recursos Humanos) | Query: from, to, status, page, size | 200 |
| Attendance | GET | `/attendance/areas/{areaId}/records` | Registros de asistencia de un área en un periodo (solo Recursos Humanos) | Path: areaId<br>Query: from, to | 200 |
| Shared | GET / HEAD | `/health` | Estado del servicio y de la conexión a la base de datos | — | 200 |

*Nota.* Elaboración propia.

**Figura 155:** *Endpoints de IAM en Swagger UI*

![Endpoints de IAM en Swagger](assets/Chapter-4/sprint2-swagger-iam.png)

*Nota.* Endpoints de autenticación y de cuentas, con el botón *Authorize* para registrar el token. Elaboración propia.

**Figura 156:** *Listado paginado de solicitudes en Swagger UI*

![GET requests paginado en Swagger](assets/Chapter-4/sprint2-swagger-requests-paged.png)

*Nota.* Parámetros de filtro y paginación de `GET /requests` y respuesta 200 con la página. Elaboración propia.

**Tabla 25:** *Commits relacionados con la documentación de los servicios en el Sprint 2*

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| :---- | :---- | :----: | :---- | :---- | :----: |
| Performily-Mobile/flowboard-mobile-service | iam | 282c83c | feat(iam): add IAM REST controller | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-service | request | a27c961 | feat(request): add paginated endpoint to get all requests | — | 29/10/2026 |
| Performily-Mobile/flowboard-mobile-service | request | e2b5829 | feat(request): paginate request list endpoints | — | 29/10/2026 |
| Performily-Mobile/flowboard-mobile-service | develop | 1be8544 | fix(shared): point swagger requests to the server that serves it | — | 07/11/2026 |
| Performily-Mobile/flowboard-mobile-service | attendance | 3002ac7 | feat(attendance): document APIs | — | 08/11/2026 |

*Nota.* Elaboración propia a partir del historial de GitHub.

#### 4.2.2.8. Software Deployment Evidence for Sprint Review

En el Sprint 2 se mantuvo la arquitectura de despliegue del Sprint 1: el Landing Page en GitHub Pages, el RESTful API como Web Service de Render con runtime Docker desde la rama main, y la base de datos MySQL en Aiven. Los cambios de este Sprint fueron cuatro. Primero, el secreto y el tiempo de vida de los tokens JWT se configuran con las variables de entorno IAM_JWT_SECRET e IAM_JWT_TTL_SECONDS del servicio en Render, de modo que no quedan en el repositorio. Segundo, Flyway se ejecuta al iniciar el servicio con baseline-on-migrate, lo que permite versionar el esquema sobre la base que ya existía en Aiven. Tercero, el endpoint público /health responde a GET y HEAD con el estado de la conexión a la base de datos, lo que permite monitorear la disponibilidad del servicio. Cuarto, las compilaciones de la aplicación nativa apuntan al API en Render mediante BuildConfig, con la opción de usar un backend local durante el desarrollo, y el cliente HTTP de la aplicación Flutter usa por defecto la misma URL (https://flowboard-mobile-service.onrender.com/api/v1/).

La distribución de las aplicaciones por Firebase App Distribution se realizará en el Sprint 3.

**Figura 157:** *API del Sprint 2 desplegado en Render*

![Render Sprint 2](assets/Chapter-4/sprint2-deploy-render.png)

*Nota.* Documentación Swagger UI del API RESTful desplegado en Render, accesible desde su URL pública. Elaboración propia.

**Figura 158:** *Respuesta del endpoint de salud del API desplegado*

![Endpoint /health](assets/Chapter-4/sprint2-deploy-health.png)

*Nota.* `GET /health` del API desplegado en Render, que responde con el estado UP del servicio. Elaboración propia.

Landing Page desplegado: https://performily-mobile.github.io/flowboard-mobile-landing-page/

RESTful API desplegado: https://flowboard-mobile-service.onrender.com

**Tabla 26:** *Commits relacionados con el despliegue en el Sprint 2*

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| :---- | :---- | :----: | :---- | :---- | :----: |
| Performily-Mobile/flowboard-mobile-service | iam | 2da8ab7 | feat(iam): configure IAM JWT and seed settings | — | 04/11/2026 |
| Performily-Mobile/flowboard-mobile-service | iam | 554fbb1 | feat(iam): configure Flyway database migrations | — | 05/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | 22dd446 | feat: enable buildConfig and add BASE_URL | — | 06/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | bd1c9cb | fix(build): point debug builds to Render and allow a local backend | — | 07/11/2026 |
| Performily-Mobile/flowboard-mobile-service | develop | fac34f7 | feat(shared): expose public /health endpoint with database check | — | 09/11/2026 |
| Performily-Mobile/flowboard-mobile-service | develop | c2f0f14 | fix(iam): allow HEAD requests on /health for uptime monitoring | — | 09/11/2026 |

*Nota.* Elaboración propia a partir del historial de GitHub.

#### 4.2.2.9. Team Collaboration Insights during Sprint

Durante el Sprint 2 se mantuvo la organización por bounded context, pero el trabajo se repartió entre dos frentes que avanzaron en paralelo: IAM, que atravesaba los tres productos de software, y la aplicación Flutter, en la que cada integrante portó el bounded context que había liderado en la aplicación nativa durante el Sprint 1.

- **Distribución del trabajo:** Ávila De La Cruz, Darío Fabián implementó IAM en el API y en la aplicación nativa, protegió y paginó Attendance y portó Attendance a Flutter. Diaz Villalba, Diego Alonso paginó Request en el API y en la aplicación nativa, incorporó las nuevas reglas de aprobación y portó Request e IAM a Flutter. Vasquez Llave, Oscar Lizandro construyó la base y el sistema de diseño de la aplicación Flutter, portó Workspace y el panel de Recursos Humanos, y completó en la aplicación nativa la vista del colaborador. Galvez Meza, Salym Pool portó Benefits a Flutter y expuso el endpoint de salud del API. Esquicha Alcántara, Diego Alonso portó Payroll a Flutter e incorporó la verificación de identidad con local_auth antes de mostrar las boletas.
- **Integración:** la base de la aplicación Flutter se construyó primero para que los demás integrantes partieran de la misma estructura de capas, el mismo cliente HTTP y el mismo registro de dependencias por bounded context. Cada bounded context se trabajó en su propia rama y se integró en develop. IAM se construyó sobre la rama de Request en Flutter porque ambos necesitan la identidad del colaborador autenticado.
- **Lecciones:** la incorporación de IAM cambió el contrato de todos los endpoints, porque ahora exigen el token, y obligó a ajustar ambas aplicaciones para enviar la sesión y reaccionar ante una sesión expirada. La paginación tuvo el mismo efecto sobre los listados de solicitudes y asistencia. El equipo concluye que los cambios transversales del API deben planificarse al inicio del Sprint, antes de que las aplicaciones consuman los endpoints.

En total, el Sprint 2 registró 37 commits en el API, 49 en la aplicación nativa y 125 en la aplicación Flutter, sin contar los merges. El Landing Page no registró commits en este Sprint.

**Tabla 27:** *Commits por integrante en el Sprint 2*

| Integrante | GitHub Username | RESTful API | Aplicación nativa | Aplicación Flutter | Total |
| :---- | :---- | :---: | :---: | :---: | :---: |
| Ávila De La Cruz, Darío Fabián | Darioout7 | 20 | 37 | 28 | 85 |
| Diaz Villalba, Diego Alonso | DiazVillalbaDiego | 15 | 6 | 27 | 48 |
| Esquicha Alcántara, Diego Alonso | DiegoEsquich | 0 | 0 | 20 | 20 |
| Galvez Meza, Salym Pool | SalymGalvez21 | 2 | 0 | 19 | 21 |
| Vasquez Llave, Oscar Lizandro | oscarlizandro / Ixooc | 0 | 6 | 31 | 37 |
| **Total** | | **37** | **49** | **125** | **211** |

*Nota.* Elaboración propia a partir del historial de GitHub, sin contar merges. Los commits de las cuentas oscarlizandro e Ixooc se suman para Vasquez Llave, Oscar Lizandro.

**Figura 159:** *Analíticos de colaboración del repositorio del RESTful API en el Sprint 2*

![Insights del API Sprint 2](assets/Chapter-4/sprint2-insights-service.png)

*Nota.* GitHub Insights › Contributors. Elaboración propia.

**Figura 160:** *Analíticos de colaboración del repositorio de la aplicación nativa en el Sprint 2*

![Insights de la aplicación nativa Sprint 2](assets/Chapter-4/sprint2-insights-native.png)

*Nota.* GitHub Insights › Contributors. Elaboración propia.

**Figura 161:** *Analíticos de colaboración del repositorio de la aplicación Flutter*

![Insights de la aplicación Flutter](assets/Chapter-4/sprint2-insights-flutter.png)

*Nota.* GitHub Insights › Contributors. Elaboración propia.

Los analíticos muestran que la actividad del API se concentró en tres momentos: la optimización de Attendance (23 de octubre), la paginación de Request (29 de octubre y 2 de noviembre) y la implementación de IAM (4 y 5 de noviembre). En la aplicación nativa la mayor actividad ocurrió entre el 3 y el 9 de noviembre, cuando se integró IAM y se completó la vista del colaborador. La aplicación Flutter registra actividad de los cinco integrantes desde el 29 de octubre, cuando se publicó su base, y cada bounded context se concentra en pocos días porque partió de la implementación ya validada en la aplicación nativa. La diferencia en el número de commits responde también al tamaño de cada commit: algunos integrantes registraron una capa completa por commit y otros un archivo por commit.

### 4.2.3. Sprint 3

#### 4.2.3.1. Sprint Planning 3

El Sprint 3 fue el último Sprint del proyecto y tuvo como propósito cerrar la experiencia de las dos aplicaciones antes de la entrega final. En la reunión de planificación el equipo acordó tres frentes: primero, completar en la aplicación Flutter las secciones que en el Sprint 2 todavía mostraban una pantalla de "todavía no integrada" (el inicio del colaborador, Bienestar y las notificaciones); segundo, aplicar mejoras menores de interfaz y de consistencia en ambas aplicaciones a partir de la evaluación heurística del Sprint 2; y tercero, agregar pruebas automatizadas a la aplicación Flutter y distribuirla por Firebase App Distribution para la validación final con usuarios. Como no se agregaron User Stories nuevas al Product Backlog, salvo la notificación de cambio de estado (US36), que venía del Sprint 2, el Sprint se planificó principalmente por horas.

**Tabla 28:** *Sprint Planning 3*

| Sprint # | Sprint 3 |
| :---- | :---- |
| **Sprint Planning Background** | |
| Date | 2026-11-15 |
| Time | 05:00 PM |
| Location | Discord (virtual) |
| Prepared By | Diaz Villalba, Diego Alonso |
| Attendees (to planning meeting) | Ávila De La Cruz, Darío Fabián / Diaz Villalba, Diego Alonso / Esquicha Alcántara, Diego Alonso / Galvez Meza, Salym Pool / Vasquez Llave, Oscar Lizandro |
| Sprint 2 Review Summary | El Sprint 2 cerró el alcance funcional del RESTful API con IAM (inicio y cierre de sesión con JWT, cambio de contraseña, restablecimiento, cambio de rol y restricción por rol) y la paginación de solicitudes y asistencia. La aplicación nativa completó la vista del colaborador y la aplicación Flutter implementó IAM, Workspace, Attendance, Request, Benefits y Payroll sobre el mismo API, con 211 commits en los tres repositorios. El AV2 obtuvo 18 de 20 puntos y el docente pidió revisar el encabezado de la tabla del Student Outcome, homologar el tamaño de las fotos de los integrantes, evitar imágenes cortadas entre páginas y depurar un texto de plantilla de la sección del Video About-the-Product. La evaluación heurística de la versión del Sprint 2 encontró seis problemas, entre ellos secciones de Flutter sin integrar y una barra inferior distinta en cada aplicación. |
| Sprint 2 Retrospective Summary | Construir primero la base de la aplicación Flutter permitió que cada integrante portara su bounded context con la misma estructura. En cambio, los cambios transversales del API (el token y la paginación) obligaron a ajustar ambas aplicaciones a mitad del Sprint. Además, un merge del repositorio del informe dejó un conflicto sin resolver en el Student Outcome. Para el Sprint 3 se acordó revisar los merges del informe antes de publicar en `main`, priorizar las correcciones de la evaluación heurística y dejar evidencia automatizada de las reglas de negocio con pruebas. |
| **Sprint Goal & User Stories** | |
| Sprint 3 Goal | *Our focus is on* completar en la aplicación Flutter el inicio del colaborador, Bienestar y las notificaciones, aplicar mejoras menores de consistencia en ambas aplicaciones y asegurar con pruebas automatizadas las reglas de Request y Workspace. *We believe it delivers* a los colaboradores y al personal de Recursos Humanos una aplicación sin secciones vacías, igual en las dos plataformas y lista para probarse en sus propios celulares. *This will be confirmed when* un colaborador instale la aplicación desde Firebase App Distribution, revise su inicio, vea el aviso del cambio de estado de su solicitud y abra sus boletas con su huella, un usuario de Recursos Humanos revise Bienestar y atienda una solicitud pendiente desde la campana del panel, y `flutter test` termine sin errores. |
| Sprint 3 Velocity | 3 Story Points |
| Sum of Story Points | 3 Story Points de ítems nuevos del Product Backlog (US36), más 150 horas de Engineering Tasks de mejora, pruebas, despliegue y validación estimadas en el Sprint Backlog 3. |

*Nota.* Elaboración propia.

#### 4.2.3.2. Aspect Leaders and Collaborators

Los aspectos del Sprint 3 corresponden a las secciones que faltaban en la aplicación Flutter (Wellbeing, la vista del colaborador y las notificaciones), al sistema de diseño y la apariencia de ambas aplicaciones, a las pruebas automatizadas, al despliegue en Firebase App Distribution y a la validación final. Igual que en los Sprints anteriores, cada aspecto tiene un líder que lo implementa y el resto del equipo colabora con la revisión y la integración en `develop`.

**Tabla 29:** *Leadership-and-Collaboration Matrix del Sprint 3*

| Team Member (Last Name, First Name) | GitHub Username | Wellbeing | Vista del colaborador | Notificaciones | Diseño y apariencia | Testing | Deployment | Validación |
| :---- | :---- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Ávila De La Cruz, Darío Fabián | Darioout7 | C | C | C | C | C | C | L |
| Diaz Villalba, Diego Alonso | DiazVillalbaDiego | C | C | C | C | L | L | C |
| Esquicha Alcántara, Diego Alonso | DiegoEsquich | C | C | C | C | C | C | C |
| Galvez Meza, Salym Pool | SalymGalvez21 | C | C | C | C | C | C | C |
| Vasquez Llave, Oscar Lizandro | oscarlizandro / Ixooc | L | L | L | L | C | C | C |

*Nota.* L = Leader, C = Collaborator. Galvez Meza, Salym Pool colaboró en Testing con las pruebas de Benefits, y Ávila De La Cruz, Darío Fabián y Esquicha Alcántara, Diego Alonso colaboraron en la definición de las propuestas de mejora del Sprint. Elaboración propia.

#### 4.2.3.3. Sprint Backlog 3

El objetivo del Sprint 3 fue cerrar la experiencia de las dos aplicaciones: completar las secciones pendientes de Flutter, aplicar las mejoras de la evaluación heurística, agregar pruebas y distribuir la aplicación para la validación final. Las tareas se vinculan a la User Story que mejoran; las que no dependen de una User Story en particular, como el sistema de diseño o el rendimiento del cliente HTTP, se registran como Tarea transversal. Todas las tareas se estimaron entre 4 y 8 horas. El tablero del Sprint se gestionó en Trello.

**Figura 162:** *Tablero del Sprint 3 en Trello*

![Tablero del Sprint 3 en Trello](assets/Chapter-4/sprint3-backlog-trello.png)

*Nota.* Tablero Sprint Backlog 3 - Moviles en Trello con las columnas To Do, In Process, To Review y Done. Elaboración propia.

Enlace del tablero: https://trello.com/b/efn2Lvab/sprint-backlog-3-moviles

**Tabla 30:** *Sprint Backlog 3*

| User Story Id | User Story Title | Task Id | Task Title | Description | Estimation (Hours) | Assigned To | Status |
| :----: | :---- | :----: | :---- | :---- | :----: | :---- | :----: |
| US47-US51 | Wellbeing | T01 | Dominio e infraestructura de Wellbeing en Flutter | Entidades, value objects y casos de uso de oficinas, dispositivos, umbrales y lecturas, con su servicio remoto, mappers y repositorio. | 6 | Oscar | Done |
| US47-US51 | Wellbeing | T02 | Pantallas de Wellbeing para Recursos Humanos en Flutter | Pantallas de oficinas, dispositivos, umbrales por métrica e historial de lecturas, accesibles desde Más. | 6 | Oscar | Done |
| US19, US22, US30, US44 | Vista del colaborador | T03 | Inicio del colaborador en Flutter | Pantalla de inicio con la jornada del día, alertas, indicadores, solicitudes recientes y última boleta, con el reloj de días hábiles de Lima. | 7 | Oscar | Done |
| US36 | Notificación de cambio de estado | T04 | Centro de notificaciones del colaborador en Flutter | Bandeja de avisos del colaborador con contador de no leídos sobre los cambios de estado de sus solicitudes. | 5 | Oscar | Done |
| US36, US32 | Notificaciones / Bandeja del aprobador | T05 | Avisos de solicitudes pendientes para Recursos Humanos en Flutter | Un aviso por cada solicitud pendiente, apertura directa de la revisión desde el aviso y campana del panel conectada a la bandeja. | 5 | Oscar | Done |
| US44 | Consulta de boletas propias | T06 | Protección de boletas con contraseña y biometría en Flutter | Interruptor de protección de boletas que pide la contraseña para desactivarse, desbloqueo biométrico corregido, permisos de Android y boletas en tarjetas. | 6 | Oscar | Done |
| US22, US24 | Asistencia propia / Reporte por área | T07 | Rediseño de Asistencia y resumen de puntualidad en Flutter | Resumen de puntualidad, lista de días agrupada, rediseño de la pantalla y tarjeta de asistencia del día en el panel de Recursos Humanos. | 5 | Oscar | Done |
| US30, US35 | Seguimiento de solicitudes propias | T08 | Mejoras de Mis solicitudes en Flutter | Íconos por tipo de solicitud, comentario del aprobador visible y acción para responder una solicitud devuelta. | 4 | Oscar | Done |
| — | Tarea transversal | T09 | Configuración de apariencia en Flutter | Pantalla Apariencia con fondos, paletas, estilo de tarjetas y movimiento, aplicada al iniciar la aplicación. | 8 | Oscar | Done |
| US02 | Inicio de sesión | T10 | Rediseño del inicio de sesión en Flutter | Login con la marca de Flowboard, campos y botones tipo píldora, intro animada del logo y botón de cierre de sesión alineado. | 5 | Oscar | Done |
| — | Tarea transversal | T11 | Correcciones de interfaz en Flutter | Pestañas a todo el ancho, selector de área del organigrama, alertas del inicio más sobrias, textos de listas que no se cortan y encabezado colapsable. | 4 | Oscar | Done |
| TS06 | Despliegue de los productos digitales | T12 | Workflow de compilación del IPA de iOS | Workflow manual de GitHub Actions que compila un IPA sin firmar de la aplicación Flutter. | 4 | Oscar | Done |
| — | Tarea transversal | T13 | Sistema de diseño compartido en la aplicación nativa | Esquemas de color completos, colores de estado, escala tipográfica y componentes compartidos (tarjetas, filas, badges, chips, estados vacíos y números animados). | 7 | Oscar | Done |
| US08-US46 | Pantallas de los bounded contexts | T14 | Rediseño de pantallas de la aplicación nativa | Aplicar los componentes compartidos en Workspace, Attendance, Request, Benefits, Payroll, Wellbeing e IAM, con fechas en español y pull to refresh. | 8 | Oscar | Done |
| US02 | Inicio de sesión | T15 | Ingreso con huella en la aplicación nativa | Inicio de sesión con huella usando credenciales cifradas con una llave ligada a la biometría del dispositivo. | 5 | Oscar | Done |
| US33, US34 | Aprobación / Rechazo | T16 | Deslizar para aprobar o rechazar en la aplicación nativa | Gestos para aprobar o rechazar desde la bandeja, con opción de deshacer y colores según el tema. | 4 | Oscar | Done |
| US36 | Notificación de cambio de estado | T17 | Panel y notificaciones en la aplicación nativa | Encabezado con saludo, asistencia del día, campana con no leídos en toda la app y transiciones entre pantallas. | 5 | Oscar | Done |
| — | Tarea transversal | T18 | Rendimiento del cliente HTTP en la aplicación nativa | Peticiones en paralelo, reutilización de conexiones y caché breve de datos de referencia. | 4 | Oscar | Done |
| US26-US36 | Request | T19 | Unit Tests del dominio de Request | Pruebas de RequestPeriod, RequestTime, RequestStatus, AttachmentUpload, la entidad Request y RequestEnumMapper. | 4 | Diego Díaz | Done |
| US27, US31, US33-US35 | Request | T20 | Pruebas de los flujos de Request | Fakes del repositorio y de la sesión, y pruebas de enviar, cancelar, aprobar, rechazar, devolver y reenviar solicitudes. | 6 | Diego Díaz | Done |
| US08-US20 | Workspace | T21 | Unit Tests del dominio de Workspace | Pruebas de los value objects del colaborador (nombre, documento, contacto, periodo de contrato, cese) y de las entidades. | 4 | Diego Díaz | Done |
| US08-US20 | Workspace | T22 | Pruebas de los flujos de Workspace | Fakes de los repositorios y pruebas de áreas, posiciones, jefe directo, ciclo de vida, búsqueda y expediente. | 5 | Diego Díaz | Done |
| US26-US36 | Request | T23 | Criterios de aceptación en Gherkin de Request | Un archivo .feature por User Story de Request con escenarios etiquetados @app o @api. | 4 | Diego Díaz | Done |
| US08-US20 | Workspace | T24 | Criterios de aceptación en Gherkin de Workspace | Un archivo .feature por User Story de Workspace con escenarios etiquetados @app o @api. | 4 | Diego Díaz | Done |
| US37-US42 | Benefits | T25 | Mejoras de Benefits en Flutter | Modo sin conexión solo cuando el servidor no responde, fechas con el reloj de días hábiles de Lima, pull to refresh y avisos accesibles para lectores de pantalla. | 5 | Salym Galvez | Done |
| US37-US42 | Benefits | T26 | Pruebas de los casos de uso de Benefits | Fakes de Benefits y pruebas del catálogo, la asignación, la entrega, el ajuste del saldo, las consultas del colaborador y el repositorio sin conexión. | 6 | Salym Galvez | Done |
| US37-US42 | Benefits | T27 | Criterios de aceptación en Gherkin de Benefits | Un archivo .feature por User Story de Benefits con escenarios etiquetados @app o @api. | 4 | Salym Galvez | Done |
| TS06 | Despliegue de los productos digitales | T28 | Distribución en Firebase App Distribution | Compilar el APK de release de la aplicación Flutter, subirlo a Firebase App Distribution e invitar a los testers. | 4 | Diego Díaz | Done |
| — | Tarea transversal | T29 | Validación de la versión final con usuarios | Sesiones de validación con una analista de Recursos Humanos y dos colaboradores sobre la versión del Sprint 3. | 6 | Darío Ávila | Done |

*Nota.* La estimación de las tareas terminadas se registró a partir de los commits de cada una. Las 29 tareas quedaron en Done, con un total de 150 horas. Elaboración propia.

#### 4.2.3.4. Development Evidence for Sprint Review

Durante el Sprint 3 el trabajo se concentró en las dos aplicaciones. El RESTful API y el Landing Page no tuvieron cambios en este Sprint y se mantienen desplegados con la versión del Sprint 2.

En la aplicación Flutter se implementó Wellbeing para Recursos Humanos, el inicio del colaborador con su jornada, alertas, indicadores, solicitudes y última boleta, y un centro de notificaciones para el colaborador y para Recursos Humanos, con la campana del panel conectada a la bandeja. También se agregó la protección de boletas con contraseña y biometría, el rediseño de Asistencia y del inicio de sesión, la pantalla Apariencia con paletas y fondos, y un workflow de GitHub Actions que compila la versión de iOS. Además, se mejoró Benefits, cuyo modo sin conexión ahora solo se activa cuando el servidor no responde, y se agregó la primera suite de pruebas automatizadas de la aplicación, con Unit Tests de Request, Workspace y Benefits y sus criterios de aceptación en Gherkin.

En la aplicación nativa se completó el sistema de diseño compartido (colores, tipografía, tarjetas, filas, badges, chips y estados vacíos) y se aplicó en las pantallas de todos los bounded contexts. Se agregó el ingreso con huella, la opción de deslizar para aprobar o rechazar solicitudes, el contador de notificaciones no leídas en toda la aplicación y mejoras de rendimiento del cliente HTTP.

A continuación se presentan los commits de cada repositorio, sin contar los merges. El cuerpo de los mensajes se omite cuando el commit no lo tiene.

**Tabla 31:** *Commits del repositorio de la aplicación Flutter en el Sprint 3*

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| :---- | :---- | :----: | :---- | :---- | :----: |
| Performily-Mobile/flowboard-mobile-multiplatform-application | feature/tests-workspace-request | c9635a7 | docs(workspace): add gherkin acceptance criteria for US08 to US20 | Add one feature file per Workspace user story under test/acceptance and explain the combined @app @api tag in the README. | 29/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | feature/tests-workspace-request | 688f858 | docs(request): add gherkin acceptance criteria for US26 to US36 | Add one feature file per Request user story under test/acceptance, tagged @app when a unit test covers the scenario and @api when the RESTful API validates it. | 29/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | feature/tests-workspace-request | 6dddf45 | test(workspace): add use case tests for areas, direct manager and employee search | Add fake employee, area, position and file storage repositories under test/support and cover the catalog, hierarchy, life cycle, search and record flows. | 29/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | feature/tests-workspace-request | f9bd202 | test(workspace): add unit tests for workspace domain value objects and entities | Cover PersonName, PhoneNumber, EmailAddress, Address, IdentityDocument, BirthDate, EmploymentPeriod, TerminationDetails, DocumentUpload and the Employee, Area, Position and organization chart entities. | 29/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | feature/tests-workspace-request | 04ee390 | test(request): add use case tests for submit, cancel, reject and review flows | Add fake repository, employee directory and in-memory session store under test/support to check each request flow without calling the API. | 29/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | feature/tests-workspace-request | 3118210 | test(request): add unit tests for request domain value objects and entity | Cover RequestPeriod, RequestTime, RequestStatus, AttachmentUpload, the Request entity and RequestEnumMapper with flutter_test. | 29/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | refactor/benefits | 21d5393 | docs(benefits): add gherkin acceptance criteria for US37 to US42 | — | 29/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | refactor/benefits | a861037 | test(benefits): add use case and offline repository tests | — | 29/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | refactor/benefits | e3e656a | fix(benefits): announce banners and read the balance card as one item | — | 29/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | refactor/benefits | 3ce110d | feat(benefits): add pull to refresh and hide tab counts until data loads | — | 29/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | refactor/benefits | 42e8e9f | fix(benefits): use the Lima business clock for delivery and sync dates | — | 29/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | refactor/benefits | bf1ab59 | fix(benefits): detect offline only when the server cannot be reached | — | 29/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | b7e56e3 | style(iam): align sign out button with secondary buttons | — | 29/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 1eae64c | style(designsystem): fade collapsing header into glass on scroll and tint tab track | — | 29/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | fa22184 | fix(ui): let list texts wrap instead of cutting information | — | 29/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | a3616cb | feat(dashboard): add today's attendance card to the HR dashboard | — | 29/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 4cff8bb | feat(wellbeing): add offices, devices, thresholds and reading history for HR | — | 29/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | fc4a9b6 | feat(iam): add animated logo intro to the login screen | — | 28/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | e26f386 | feat(designsystem): let FlowboardLogo draw its bars progressively | — | 28/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 95e6a10 | ci: add a manual workflow that builds an unsigned iOS IPA | — | 28/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | a6346cf | feat(dashboard): connect the HR panel bell to the notifications inbox | — | 28/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | ceba1d2 | feat(notifications): open the review screen from HR notices and adapt the inbox texts | — | 28/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 76efbff | feat(notifications): request-focused HR feed with one notice per pending request | — | 28/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 6337869 | feat(app): apply the saved appearance at startup | — | 28/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 1ff8a3a | feat(settings): add Apariencia screen with background, palette, card style and motion options | — | 28/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | b7c7f85 | feat(navigation): liquid glass lens for the bottom bar and tab selectors | — | 28/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | b25a6d8 | feat(designsystem): add optional frosted glass cards | — | 28/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 7e2da69 | feat(designsystem): paint living backgrounds tinted by the palette and fix the header band | — | 28/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 4b5bfaa | feat(theme): add selectable palettes, motion page transitions and glass controls | — | 28/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 9ff8e5c | feat(designsystem): add appearance settings with backgrounds, palettes and glass cards | — | 28/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | fe4fcc3 | fix(android): add biometric permission and AppCompat themes required by local_auth | — | 28/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 870cf84 | feat(notifications): add employee notification center with unread badge | — | 28/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 6b0f123 | feat(workspace): add account section with sign out to the profile | — | 28/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 16c58f4 | feat(iam): add payslip protection toggle that asks for the Flowboard password to disable | — | 28/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 253cd61 | style(attendance): redesign the attendance screen with a more professional layout | — | 28/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | ff0351d | style(dashboard): simplify home alerts with a calmer, less colorful look | — | 28/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | f95ac68 | style(iam): redesign login with brand mark, pill fields and primary pill button | — | 28/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 018edd5 | feat(workspace): add account section with payslip protection and sign out to employee profile | — | 28/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 1f78eb5 | feat(payroll): fix biometric unlock, read payslip protection from IAM and show payslips as cards | — | 28/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 24b47c4 | feat(iam): let employees turn payslip protection on and off with password confirmation | — | 28/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 3e3fcee | feat(attendance): add punctuality summary, grouped day list and Lima business day | — | 28/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 410176f | feat(request): add type icons, approver comment and respond action to own requests | — | 28/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 7135308 | fix(designsystem): make tabs fill width and replace org chart area field with menu chip | — | 28/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 9e9c389 | feat(dashboard): add employee home with workday, alerts, indicators, requests and latest payslip | — | 28/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 9b141b3 | refactor(navigation): expose new request, request detail and my record routes in AppRoutes | — | 28/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 90b34f1 | refactor(dashboard): extract shared section widgets and extend metric card and skeleton | — | 28/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 5c0fd5d | feat(core): add Lima business clock to match backend workdays | — | 28/11/2026 |

*Nota.* Elaboración propia a partir del historial de GitHub.

**Tabla 32:** *Commits del repositorio de la aplicación nativa en el Sprint 3*

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| :---- | :---- | :----: | :---- | :---- | :----: |
| Performily-Mobile/flowboard-mobile-native-application | develop | 8eb4ad0 | feat(iam): sign in with fingerprint using credentials encrypted by a biometric-bound key | — | 19/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | fe337b6 | style(benefits,wellbeing): use illustrated empty states and theme-aware banners | — | 19/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | 7d603fc | style(workspace): add pull to refresh and illustrated empty state to employees | — | 19/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | a1b2204 | feat(request): swipe to approve or reject with undo and theme-aware colors | — | 19/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | 2a15d82 | style(payroll): use shared chips, tonal upload row and illustrated empty states | — | 19/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | 23b7fef | style(attendance): add report summary card, team section, Spanish dates and pull to refresh | — | 19/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | 2d75087 | feat(dashboard): add greeting header, today attendance hero, unread bell and theme-aware indicators | — | 19/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | 9934048 | fix(notifications): track unread notices app-wide and use tonal cards with theme colors | — | 19/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | 7b97f8a | feat(navigation): add shared axis transitions between screens | — | 19/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | 3b5654c | perf(core): allow parallel requests, reuse connections and cache reference data briefly | — | 19/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | 1f85e77 | feat(designsystem): add period presets, refresh box, animated numbers, illustrated empty states and readable type scale | — | 19/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | e78ddbd | style(workspace): show position and area on separate lines and use shared menu chips | — | 19/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | 3909795 | style(attendance): replace date and area fields with filter chips | — | 19/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | f0487f3 | feat(designsystem): add shared filter, menu and date range chips | — | 19/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | 895e3a2 | style(payroll,iam): use shared status badges and taller login buttons | — | 19/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | 9c8342b | style(dashboard): use tonal cards and stack area attendance bars | — | 19/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | 849cdd5 | style(request): use tonal cards and status badges, hide pending count while loading | — | 19/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | 3891ef7 | style(attendance): use shared tabs and rows, format dates in Spanish | — | 19/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | 332941e | style(workspace): use shared list rows, show status badges only for exceptions | — | 19/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | aa4334b | fix(core): sort names alphabetically following Spanish collation | — | 19/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | ee62485 | feat(designsystem): add shared card, list row, status badge and empty state | — | 19/11/2026 |
| Performily-Mobile/flowboard-mobile-native-application | develop | e331221 | feat(designsystem): complete color schemes, add status colors and full type scale | — | 19/11/2026 |

*Nota.* Elaboración propia a partir del historial de GitHub.

#### 4.2.3.5. Testing Suite Evidence for Sprint Review

En el Sprint 3 se agregó la primera suite de pruebas automatizadas de la aplicación Flutter, centrada en los bounded contexts Request, Workspace y Benefits, porque concentran los flujos principales del colaborador (enviar y seguir una solicitud, y consultar sus beneficios y su saldo de vacaciones) y de Recursos Humanos (registrar y organizar al personal, y asignar y entregar beneficios). Las pruebas se escribieron con flutter_test, el paquete de pruebas que ya trae Flutter (Flutter, s. f.), por lo que no fue necesario agregar dependencias al proyecto. Se organizaron en dos niveles. El primero son los Unit Tests del dominio, que comprueban las reglas de los value objects y las entidades, por ejemplo que un DNI tenga 8 dígitos o que una solicitud por horas empiece y termine el mismo día. El segundo son las pruebas de la capa de aplicación, que comprueban un flujo completo de cada caso de uso usando fakes, es decir, repositorios de práctica escritos a mano que guardan lo que reciben en lugar de llamar al API; así se verifica, por ejemplo, que una solicitud sin el adjunto obligatorio se bloquee antes de llegar al repositorio. En total se escribieron 192 pruebas en 25 archivos, y todas pasan con `flutter test`.

**Tabla 33:** *Unit Tests de la aplicación Flutter en el Sprint 3*

| Bounded Context | Capa | Archivo | Clases o casos de uso probados | Comportamientos verificados | N.° de tests | User Stories |
| :---- | :---- | :---- | :---- | :---- | :----: | :---- |
| Request | Domain | `request_period_test.dart` | `RequestPeriod` | Fechas invertidas, horas incompletas, permiso por horas en dos días y cálculo de días y horas | 9 | US27, US28 |
| Request | Domain | `request_time_test.dart` | `RequestTime` | Rangos de hora y minuto, lectura de "HH:mm" y formato | 7 | US27 |
| Request | Domain | `request_status_test.dart` | `RequestStatus` | Estados finales (aprobada, rechazada y cancelada) | 2 | US30, US31 |
| Request | Domain | `attachment_upload_test.dart` | `AttachmentUpload` | Tipos permitidos, archivo vacío y límite de 5 MB | 7 | US27 |
| Request | Domain | `request_test.dart` | `Request` | Estados, nombres del solicitante y del aprobador, historial y campos dinámicos | 11 | US30, US35 |
| Request | Infrastructure | `request_enum_mapper_test.dart` | `RequestEnumMapper` | Conversión de los enums al formato del API y valor por defecto | 3 | US30 |
| Request | Application | `submit_request_use_case_test.dart` | `SubmitRequestUseCase` | Envío válido, campos obligatorios, formato, límite de caracteres, saldo por días, adjunto obligatorio y sesión | 9 | US27, US28 |
| Request | Application | `resolve_request_use_cases_test.dart` | `ApproveRequestUseCase`, `RejectRequestUseCase`, `ReturnRequestForReviewUseCase` | Aprobar, rechazar con motivo obligatorio y devolver con comentario | 8 | US33, US34, US35 |
| Request | Application | `requester_use_cases_test.dart` | `CancelRequestUseCase`, `ResubmitRequestUseCase` | Cancelar solo lo no resuelto y reenviar solo lo devuelto, validando de nuevo el tipo | 8 | US31, US35 |
| Request | Application | `request_people_resolver_test.dart` | `RequestPeopleResolver` | Nombres desde Workspace, nombres por defecto si falla y una sola consulta por página | 4 | US30 |
| Workspace | Domain | `person_name_test.dart` | `PersonName` | Tildes, ñ, apóstrofos y guiones, límites de caracteres e iniciales | 5 | US08, US14 |
| Workspace | Domain | `contact_values_test.dart` | `PhoneNumber`, `EmailAddress`, `Address` | Formato del teléfono y del correo, y dirección parcial | 9 | US08, US14 |
| Workspace | Domain | `identity_document_test.dart` | `IdentityDocument` | Formato del DNI, carné de extranjería y pasaporte | 6 | US08 |
| Workspace | Domain | `employment_values_test.dart` | `BirthDate`, `EmploymentPeriod`, `TerminationDetails` | Fecha de nacimiento futura, contrato a plazo fijo y motivo de cese | 11 | US08, US14, US15 |
| Workspace | Domain | `document_upload_test.dart` | `DocumentUpload`, `DocumentType` | Tipos y tamaño de los documentos del expediente | 4 | US17 |
| Workspace | Domain | `workspace_entities_test.dart` | `Employee`, `Area`, `Position`, `OrganizationChart` | Estado del colaborador, jefe directo, desactivación del área y organigrama | 11 | US09, US11, US12, US19 |
| Workspace | Application | `areas_and_positions_use_cases_test.dart` | Casos de uso de áreas y posiciones | Crear y desactivar áreas, crear posiciones y listados ordenados | 11 | US09, US10 |
| Workspace | Application | `employee_lifecycle_use_cases_test.dart` | Casos de uso del ciclo de vida | Registro, jefe directo, equipo a cargo, cese, reincorporación y perfil propio | 10 | US08, US11, US15, US16, US19 |
| Workspace | Application | `employee_search_and_record_use_cases_test.dart` | `GetEmployeesUseCase`, `AttachEmployeeDocumentUseCase` | Búsqueda ordenada y filtros, y registro del documento solo si el archivo se guardó | 6 | US17, US20 |
| Benefits | Application | `benefit_catalog_use_cases_test.dart` | `CreateBenefitTypeUseCase`, `ChangeBenefitTypeStatusUseCase`, `GetBenefitTypesUseCase` | Nombre obligatorio y límite de 80 caracteres, activar y desactivar tipos y catálogo ordenado | 8 | US37 |
| Benefits | Application | `assign_benefit_use_cases_test.dart` | `AssignBenefitUseCase`, `PreviewAreaAssignmentUseCase` | Asignación a un colaborador o a un área, tipo inactivo, cantidad, decimales y vigencia | 12 | US38 |
| Benefits | Application | `register_delivery_use_case_test.dart` | `RegisterDeliveryUseCase` | Fecha de entrega válida, beneficio ya entregado o cancelado y sesión | 9 | US39 |
| Benefits | Application | `employee_benefits_use_cases_test.dart` | `GetMyBenefitsUseCase`, `GetMyVacationBalanceUseCase` | Solo los beneficios y el saldo del colaborador de la sesión | 4 | US40, US41 |
| Benefits | Application | `adjust_vacation_balance_use_case_test.dart` | `AdjustVacationBalanceUseCase` | Motivo obligatorio, cantidad válida y saldo que no queda negativo | 9 | US42 |
| Benefits | Infrastructure | `vacation_balance_repository_test.dart` | Repositorio del saldo de vacaciones | Copia guardada sin conexión y errores del servidor que no se confunden con falta de conexión | 9 | US41 |
| **Total** | | | | | **192** | |

*Nota.* Los archivos están en `test/features/<bounded context>/<capa>/`. Los fakes compartidos están en `test/support/`. Elaboración propia.

**Figura 163:** *Ejecución de la suite de pruebas de la aplicación Flutter*

![Ejecución de la suite de pruebas de la aplicación Flutter](assets/Chapter-4/testing-s3-flutter-test.png)

*Nota.* Resultado de `flutter test` con las 192 pruebas aprobadas. Elaboración propia.

**Figura 164:** *Organización de la carpeta de pruebas de la aplicación Flutter*

![Organización de la carpeta de pruebas de la aplicación Flutter](assets/Chapter-4/testing-s3-test-tree.png)

*Nota.* Carpetas `features`, `support` y `acceptance` dentro de `test/`. Elaboración propia.

**Acceptance Tests en Gherkin**

Los criterios de aceptación de las User Stories de Request (US26 a US36), Workspace (US08 a US20) y Benefits (US37 a US42) se escribieron en Gherkin, con un archivo `.feature` por User Story en la carpeta `test/acceptance/` (Cucumber, s. f.). Son 30 archivos con 108 escenarios: 31 de Request, 46 de Workspace y 31 de Benefits. Cada escenario lleva una etiqueta que indica quién lo comprueba: `@app` cuando la regla la valida la aplicación y un Unit Test la cubre, con un comentario que indica el archivo de ese test, y `@api` cuando la regla solo la puede validar el RESTful API, por ejemplo un documento de identidad duplicado o un aprobador que no es el asignado. Los archivos sirven como especificación de los Acceptance Tests y no se ejecutan con un runner de Gherkin; los escenarios `@app` se comprueban con las pruebas de la Tabla 33. A continuación se presentan dos de los archivos.

**US27: Creación de una solicitud** (`us27_submit_request.feature`)

```gherkin
Feature: Submit a request
  As an employee
  I want to send a request choosing its type
  So that I can process vacations, leaves or permissions without informal channels

  # Covered by: test/features/request/application/submit_request_use_case_test.dart
  @app
  Scenario: Submit a request with every required field
    Given a request type is selected
    And every required field of the type is filled
    When the employee sends the request
    Then the request is registered in progress
    And it is assigned to the corresponding approver

  # Covered by: test/features/request/application/submit_request_use_case_test.dart
  @app
  Scenario: Reject a request with missing required fields
    Given a request type with required fields
    And one of those fields is left blank
    When the employee tries to send the request
    Then the operation is rejected
    And the missing field is reported

  # Covered by: test/features/request/application/submit_request_use_case_test.dart
  @app
  Scenario: Reject a request without the required attachment
    Given a request type that needs a supporting document
    When the employee sends the request without an attachment
    Then the operation is rejected
```

**US11: Asignación del jefe directo** (`us11_assign_direct_manager.feature`)

```gherkin
Feature: Assign the direct manager
  As HR staff
  I want to assign a direct manager to each employee
  So that the reporting lines and the approval routing are defined

  # Covered by: test/features/workspace/application/employee_lifecycle_use_cases_test.dart
  @app
  Scenario: Assign a direct manager
    Given two different active employees
    When the HR staff sets the reporting line
    Then the profile of the employee refers to its direct manager

  # Covered by: test/features/workspace/application/employee_lifecycle_use_cases_test.dart
  @app
  Scenario: Reject an employee as its own manager
    Given an active employee
    When the HR staff tries to assign the employee as its own manager
    Then the operation is rejected

  @api
  Scenario: Reject a cycle in the hierarchy
    Given an employee who is already the direct or indirect manager of the chosen person
    When the HR staff tries to set the inverse relation
    Then the operation is rejected
    And it is reported that it would create a cycle

  # Covered by: test/features/workspace/application/employee_lifecycle_use_cases_test.dart
  @app
  Scenario: Remove the direct manager
    Given an employee with a direct manager
    When the HR staff removes the reporting line
    Then the employee has no direct manager
```

**Tabla 34:** *Archivos Gherkin de la aplicación Flutter en el Sprint 3*

| Bounded Context | User Stories | Archivos | Escenarios | Ruta |
| :---- | :---- | :----: | :----: | :---- |
| Request | US26 a US36 | 11 | 31 | `test/acceptance/request/` |
| Workspace | US08 a US20 | 13 | 46 | `test/acceptance/workspace/` |
| Benefits | US37 a US42 | 6 | 31 | `test/acceptance/benefits/` |
| **Total** | | **30** | **108** | |

*Nota.* Elaboración propia.

Repositorio de las pruebas: https://github.com/Performily-Mobile/flowboard-mobile-multiplatform-application/tree/develop/test

**Tabla 35:** *Commits relacionados con Testing en el Sprint 3*

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| :---- | :---- | :----: | :---- | :---- | :----: |
| Performily-Mobile/flowboard-mobile-multiplatform-application | refactor/benefits | 21d5393 | docs(benefits): add gherkin acceptance criteria for US37 to US42 | — | 29/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | refactor/benefits | a861037 | test(benefits): add use case and offline repository tests | — | 29/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | feature/tests-workspace-request | c9635a7 | docs(workspace): add gherkin acceptance criteria for US08 to US20 | Add one feature file per Workspace user story under test/acceptance and explain the combined @app @api tag in the README. | 29/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | feature/tests-workspace-request | 688f858 | docs(request): add gherkin acceptance criteria for US26 to US36 | Add one feature file per Request user story under test/acceptance, tagged @app when a unit test covers the scenario and @api when the RESTful API validates it. | 29/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | feature/tests-workspace-request | 6dddf45 | test(workspace): add use case tests for areas, direct manager and employee search | Add fake employee, area, position and file storage repositories under test/support and cover the catalog, hierarchy, life cycle, search and record flows. | 29/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | feature/tests-workspace-request | f9bd202 | test(workspace): add unit tests for workspace domain value objects and entities | Cover PersonName, PhoneNumber, EmailAddress, Address, IdentityDocument, BirthDate, EmploymentPeriod, TerminationDetails, DocumentUpload and the Employee, Area, Position and organization chart entities. | 29/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | feature/tests-workspace-request | 04ee390 | test(request): add use case tests for submit, cancel, reject and review flows | Add fake repository, employee directory and in-memory session store under test/support to check each request flow without calling the API. | 29/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | feature/tests-workspace-request | 3118210 | test(request): add unit tests for request domain value objects and entity | Cover RequestPeriod, RequestTime, RequestStatus, AttachmentUpload, the Request entity and RequestEnumMapper with flutter_test. | 29/11/2026 |

*Nota.* Elaboración propia a partir del historial de GitHub.

#### 4.2.3.6. Execution Evidence for Sprint Review

Como resultado del Sprint 3, la aplicación Flutter ya no tiene secciones que lleven a una pantalla vacía: el colaborador tiene su inicio y su centro de notificaciones, y Recursos Humanos tiene Bienestar y avisos de las solicitudes pendientes. Ambas aplicaciones usan ahora la misma barra inferior para el colaborador y permiten ingresar con huella. Las figuras de esta sección muestran las vistas mejoradas en este Sprint.

**Aplicación Flutter**

**Figura 165:** *Inicio del colaborador en la aplicación Flutter*

![Inicio del colaborador en la aplicación Flutter](assets/Chapter-4/sprint3-flutter-employee-home.png)

*Nota.* Jornada del día con marcación, alertas, indicadores, solicitudes recientes y última boleta. Elaboración propia.

**Figura 166:** *Centro de notificaciones del colaborador en la aplicación Flutter*

![Centro de notificaciones del colaborador en la aplicación Flutter](assets/Chapter-4/sprint3-flutter-notifications.png)

*Nota.* Avisos de los cambios de estado de las solicitudes con el contador de no leídos. Elaboración propia.

**Figura 167:** *Avisos de solicitudes pendientes para Recursos Humanos en la aplicación Flutter*

![Avisos de solicitudes pendientes para Recursos Humanos en la aplicación Flutter](assets/Chapter-4/sprint3-flutter-hr-notifications.png)

*Nota.* Campana del panel de Recursos Humanos con un aviso por cada solicitud pendiente. Elaboración propia.

**Figura 168:** *Bienestar para Recursos Humanos en la aplicación Flutter*

![Bienestar para Recursos Humanos en la aplicación Flutter](assets/Chapter-4/sprint3-flutter-wellbeing.png)

*Nota.* Oficinas con su indicador ambiental, dispositivos, umbrales e historial de lecturas. Elaboración propia.

**Figura 169:** *Protección de boletas en la aplicación Flutter*

![Protección de boletas en la aplicación Flutter](assets/Chapter-4/sprint3-flutter-payslip-protection.png)

*Nota.* Interruptor de protección de boletas en el perfil y desbloqueo con huella. Elaboración propia.

**Figura 170:** *Asistencia con resumen de puntualidad en la aplicación Flutter*

![Asistencia con resumen de puntualidad en la aplicación Flutter](assets/Chapter-4/sprint3-flutter-attendance.png)

*Nota.* Resumen de puntualidad y lista de días agrupada. Elaboración propia.

**Figura 171:** *Pantalla Apariencia en la aplicación Flutter*

![Pantalla Apariencia en la aplicación Flutter](assets/Chapter-4/sprint3-flutter-appearance.png)

*Nota.* Opciones de fondo, paleta, estilo de tarjetas y movimiento. Elaboración propia.

**Aplicación nativa**

**Figura 172:** *Panel rediseñado en la aplicación nativa*

![Panel rediseñado en la aplicación nativa](assets/Chapter-4/sprint3-native-dashboard.png)

*Nota.* Encabezado con saludo, asistencia del día y campana con notificaciones no leídas. Elaboración propia.

**Figura 173:** *Deslizar para aprobar o rechazar en la aplicación nativa*

![Deslizar para aprobar o rechazar en la aplicación nativa](assets/Chapter-4/sprint3-native-swipe-approve.png)

*Nota.* Bandeja de solicitudes con el gesto de aprobar y la opción de deshacer. Elaboración propia.

**Figura 174:** *Panel de notificaciones en la aplicación nativa*

![Ingreso con huella en la aplicación nativa](assets/Chapter-4/sprint3-native-fingerprint.png)

*Nota.* Panel de notificaciones. Elaboración propia.

**Aplicación en dispositivo físico**

**Figura 175:** *Aplicación Flutter instalada en un dispositivo físico*

![Aplicación Flutter instalada en un dispositivo físico](assets/Chapter-4/sprint3-physical-device.png)

*Nota.* Aplicación instalada desde Firebase App Distribution en un celular Android. Elaboración propia.

**Concordancia con los User Flows**

**Tabla 36:** *Concordancia de los User Flows con la implementación del Sprint 3*

| User Flow | Aplicación nativa | Aplicación Flutter | Evidencia | Estado |
| :---- | :---- | :---- | :---- | :----: |
| UF-01 Consultar saldo de vacaciones y beneficios | Panel del colaborador, Mi saldo de vacaciones y Mis beneficios | Inicio del colaborador con indicadores, Mi saldo de vacaciones y Mis beneficios | Figura 165 | Implementado |
| UF-02 Solicitar vacaciones y seguir el estado | Nueva solicitud, Mis solicitudes y detalle | Nueva solicitud, Mis solicitudes con comentario del aprobador y aviso del cambio de estado | Figuras 165 y 166 | Implementado |
| UF-03 Consultar y descargar una boleta | Pestaña de boletas con selector de año y visor | Mis boletas protegidas con contraseña y huella | Figura 169 | Implementado |
| UF-04 Resolver una solicitud desde la notificación | Bandeja con gesto de aprobar o rechazar y campana de no leídos | Aviso de solicitud pendiente que abre directamente la revisión | Figuras 167 y 173 | Implementado (avisos dentro de la aplicación; las notificaciones push quedan para el roadmap) |
| UF-05 Registrar un nuevo colaborador | Registro de colaborador | Registro de colaborador | Sprint 2 | Implementado |
| UF-06 Revisar la asistencia de un área | Asistencia por área | Reporte por área y asistencia del día en el panel | Figura 170 | Implementado |

*Nota.* Elaboración propia.

#### 4.2.3.7. Services Documentation Evidence for Sprint Review

En el Sprint 3 el RESTful API no tuvo cambios, por lo que su documentación con OpenAPI y Swagger UI se mantiene igual que en el Sprint 2. Las vistas mejoradas en este Sprint consumen endpoints que ya existían: Bienestar usa los endpoints de oficinas, dispositivos, umbrales y lecturas de Wellbeing, y el inicio del colaborador y los avisos se construyen con los endpoints de Request, Attendance, Benefits y Payroll documentados en los Sprints anteriores. La protección de boletas y los avisos leídos se guardan en el dispositivo con almacenamiento seguro, sin endpoints nuevos. La Tabla 37 resume los endpoints de Wellbeing que consume la aplicación Flutter desde este Sprint; los ejemplos de respuesta se tomaron de los DTOs de la aplicación.

- Swagger UI desplegado: https://flowboard-mobile-service.onrender.com/swagger-ui/index.html
- Repositorio: https://github.com/Performily-Mobile/flowboard-mobile-service

**Tabla 37:** *Endpoints de Wellbeing consumidos por la aplicación Flutter en el Sprint 3*

| Verbo HTTP | Endpoint | Acción | Parámetros | Ejemplo de respuesta |
| :----: | :---- | :---- | :---- | :---- |
| GET | `/offices` | Lista las oficinas con su estado ambiental | Header: Authorization | `[{"id": 1, "name": "Oficina central", "area": "Finanzas", "overallIndicator": "OPTIMAL", "upToDate": true, "metrics": [...]}]` |
| POST | `/offices` | Registra una oficina | Body: name, area, floor, address, reference | `{"id": 2, "name": "Sala 2", "area": "Ventas", "floor": "3", "active": true}` |
| GET | `/offices/{officeId}/status` | Estado ambiental de una oficina por métrica | Path: officeId | `{"id": 1, "overallIndicator": "ACCEPTABLE", "metrics": [{"metricType": "CO2", "lastValue": 820, "unit": "ppm", "indicator": "ACCEPTABLE"}]}` |
| POST | `/offices/{officeId}/devices` | Asocia un dispositivo a la oficina | Path: officeId<br>Body: deviceCode | `{"id": 5, "code": "SNS-001", "officeId": 1, "status": "ACTIVE", "supportedMetrics": ["CO2", "TEMPERATURE"]}` |
| DELETE | `/offices/{officeId}/devices/{deviceCode}` | Desasocia un dispositivo | Path: officeId, deviceCode | `{"id": 5, "code": "SNS-001", "officeId": null, "status": "UNASSIGNED"}` |
| GET | `/devices` | Lista los dispositivos | Query: status | `[{"id": 5, "code": "SNS-001", "status": "ACTIVE", "lastReadingAt": "2026-11-28T10:15:00"}]` |
| GET | `/offices/{officeId}/thresholds` | Umbrales definidos por métrica | Path: officeId | `[{"metricType": "CO2", "unit": "ppm", "ranges": [{"minValue": 0, "maxValue": 800, "indicator": "OPTIMAL"}]}]` |
| PUT | `/offices/{officeId}/thresholds/{metricType}` | Define los rangos de una métrica | Path: officeId, metricType<br>Body: ranges (minValue, maxValue, indicator) | `{"id": 3, "officeId": 1, "metricType": "CO2", "ranges": [...]}` |
| GET | `/offices/{officeId}/readings` | Historial de una métrica en un periodo | Path: officeId<br>Query: metricType, from, to | `{"metricType": "CO2", "average": 760, "maximum": 1100, "daysAboveAcceptable": 2, "dailyAverages": [...]}` |

*Nota.* Todos los endpoints usan el prefijo `/api/v1` y exigen el token de un usuario de Recursos Humanos. Los valores de los ejemplos son ilustrativos y los nombres de los campos corresponden a los DTOs de la aplicación. Elaboración propia.

**Figura 176:** *Endpoints de Wellbeing en Swagger UI*

![Endpoints de Wellbeing en Swagger UI](assets/Chapter-4/sprint3-swagger-wellbeing.png)

*Nota.* Endpoints de oficinas, dispositivos, umbrales y lecturas en la documentación desplegada. Elaboración propia.

En este Sprint no se registraron commits de documentación de los servicios, porque el API no cambió.

#### 4.2.3.8. Software Deployment Evidence for Sprint Review

En el Sprint 3 se mantuvo el despliegue del Landing Page en GitHub Pages y del RESTful API en Render con la base de datos MySQL en Aiven, sin cambios en su configuración. El cambio de este Sprint fue la distribución de la aplicación Flutter a los usuarios de prueba mediante Firebase App Distribution, un servicio gratuito de Firebase que entrega el instalable a los testers por correo sin publicarlo en una tienda (Google, s. f.). Para ello se registró la aplicación Android con el paquete `com.performily.flowboard` en un proyecto de Firebase, se generó el APK de release con `flutter build apk --release`, se subió el archivo en la sección App Distribution de la consola y se invitó a los testers de la validación final. Los pasos completos están en la sección 4.1.4. Además, se agregó un workflow manual de GitHub Actions que compila un IPA sin firmar de la versión de iOS, como base para una distribución futura en ese sistema.

**Figura 177:** *Versión de la aplicación en Firebase App Distribution*

![Versión de la aplicación en Firebase App Distribution](assets/Chapter-4/sprint3-firebase-release.png)

*Nota.* Release del APK de Flowboard con sus notas de versión en la consola de Firebase. Elaboración propia.

**Figura 178:** *Testers invitados en Firebase App Distribution*

![Testers invitados en Firebase App Distribution](assets/Chapter-4/sprint3-firebase-testers.png)

*Nota.* Grupo de testers de la validación final con el estado de su invitación. Elaboración propia.

Landing Page desplegado: https://performily-mobile.github.io/flowboard-mobile-landing-page/

RESTful API desplegado: https://flowboard-mobile-service.onrender.com

**Tabla 38:** *Commits relacionados con el despliegue en el Sprint 3*

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| :---- | :---- | :----: | :---- | :---- | :----: |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | 95e6a10 | ci: add a manual workflow that builds an unsigned iOS IPA | — | 28/11/2026 |
| Performily-Mobile/flowboard-mobile-multiplatform-application | develop | fe4fcc3 | fix(android): add biometric permission and AppCompat themes required by local_auth | — | 28/11/2026 |

*Nota.* Elaboración propia a partir del historial de GitHub. La subida a Firebase App Distribution se hace desde la consola y no genera commits.

#### 4.2.3.9. Team Collaboration Insights during Sprint

Durante el Sprint 3 el trabajo de implementación se concentró en dos frentes: las mejoras de ambas aplicaciones y las pruebas automatizadas.

- **Distribución del trabajo:** Vasquez Llave, Oscar Lizandro completó en Flutter Wellbeing, el inicio del colaborador y las notificaciones, agregó la protección de boletas, la pantalla Apariencia y el workflow de iOS, y rediseñó la aplicación nativa con el sistema de diseño compartido y el ingreso con huella. Diaz Villalba, Diego Alonso escribió la suite de pruebas de Request y Workspace con sus criterios de aceptación en Gherkin, preparó la distribución en Firebase App Distribution y elaboró la sección del Sprint 3 del informe. Galvez Meza, Salym Pool mejoró Benefits en la aplicación Flutter y agregó sus pruebas y criterios de aceptación en Gherkin. Ávila De La Cruz, Darío Fabián condujo y registró las entrevistas de validación de la versión final, y junto con Esquicha Alcántara, Diego Alonso colaboró en la definición de las propuestas de mejora del Sprint.
- **Integración:** las mejoras de Flutter se integraron en `develop` y se publicaron en `main` el 29 de noviembre. Las pruebas se trabajaron en la rama `feature/tests-workspace-request`, que solo agrega archivos dentro de `test/`, por lo que no generó conflictos con el código de la aplicación.
- **Lecciones:** escribir las pruebas después del código obligó a leer con cuidado cada caso de uso y mostró qué reglas valida la aplicación y cuáles solo valida el API. El equipo concluye que las pruebas deben escribirse junto con cada funcionalidad y correr de forma automática en cada Pull Request, para que nadie integre en `develop` un cambio que rompa una regla.

En total, el Sprint 3 registró 47 commits en la aplicación Flutter y 22 en la aplicación nativa, sin contar los merges. El RESTful API y el Landing Page no registraron commits en este Sprint.

**Tabla 39:** *Commits por integrante en el Sprint 3*

| Integrante | GitHub Username | RESTful API | Aplicación nativa | Aplicación Flutter | Total |
| :---- | :---- | :---: | :---: | :---: | :---: |
| Ávila De La Cruz, Darío Fabián | Darioout7 | 0 | 0 | 0 | 0 |
| Diaz Villalba, Diego Alonso | DiazVillalbaDiego | 0 | 0 | 6 | 6 |
| Esquicha Alcántara, Diego Alonso | DiegoEsquich | 0 | 0 | 0 | 0 |
| Galvez Meza, Salym Pool | SalymGalvez21 | 0 | 0 | 6 | 6 |
| Vasquez Llave, Oscar Lizandro | oscarlizandro / Ixooc | 0 | 22 | 35 | 57 |
| **Total** | | **0** | **22** | **47** | **69** |

*Nota.* Elaboración propia a partir del historial de GitHub al 29 de noviembre de 2026, sin contar merges. Los commits de las cuentas oscarlizandro e Ixooc se suman para Vasquez Llave, Oscar Lizandro.

**Figura 179:** *Analíticos de colaboración del repositorio de la aplicación Flutter en el Sprint 3*

![Analíticos de colaboración del repositorio de la aplicación Flutter en el Sprint 3](assets/Chapter-4/sprint3-insights-flutter.png)

*Nota.* GitHub Insights › Contributors. Elaboración propia.

**Figura 180:** *Analíticos de colaboración del repositorio de la aplicación nativa en el Sprint 3*

![Analíticos de colaboración del repositorio de la aplicación nativa en el Sprint 3](assets/Chapter-4/sprint3-insights-native.png)

*Nota.* GitHub Insights › Contributors. Elaboración propia.

Los analíticos muestran que la actividad del Sprint 3 se concentró en dos momentos: el 19 de noviembre, cuando se rediseñó la aplicación nativa, y entre el 28 y el 29 de noviembre, cuando se completaron las secciones de Flutter y se agregaron las pruebas. Los commits de implementación se concentraron en tres integrantes, mientras que los otros dos aportaron en la validación y en las propuestas de mejora, lo que el equipo reconoce como una oportunidad de mejora en la distribución del trabajo de implementación del último Sprint.

<div style="page-break-after: always;"></div>

## 4.3. Validation Interviews

### 4.3.1. Diseño de Entrevistas

Las sesiones de validación se realizan utilizando la aplicación móvil nativa de Flowboard, desarrollada para Android. Durante cada entrevista, el participante interactúa con la aplicación mediante un emulador de Android Studio, cuya pantalla se comparte y controla de forma remota. Se programan dos entrevistas por segmento objetivo, Recursos Humanos y Colaboradores, para un total de cuatro sesiones. Cada entrevista tiene una duración aproximada de 16 minutos y se graba en video con el consentimiento del participante.

Las entrevistas se organizan en cuatro etapas: introducción, integración, interacción con la aplicación móvil y cierre. Se priorizan las tareas prácticas que permiten evaluar las funcionalidades principales de cada segmento, mientras que las preguntas complementarias se realizan según el tiempo disponible.

**Preguntas de introducción**

- ¿Cómo te llamas, cuántos años tienes y en qué distrito vives?
- ¿Cuál es tu ocupación actual y en qué empresa trabajas?
- ¿Con qué frecuencia usas páginas web o plataformas de trabajo en tu día a día?
- ¿Qué dispositivo utilizas más durante el trabajo, laptop o celular, y qué sistema operativo tiene tu celular?

**Preguntas de integración**

*Segmento Recursos Humanos:*

- ¿Cómo gestionan actualmente las solicitudes de permisos y vacaciones?
- ¿Qué proceso sigues para revisar la asistencia de los colaboradores?
- ¿Cómo registran a un colaborador nuevo y dónde guardan sus documentos?
- ¿Qué es lo que más te frustra o te quita tiempo en esos procesos actuales?
- ¿Qué características te harían confiar en una plataforma para gestionar los datos laborales de otras personas?

*Segmento Colaboradores:*

- ¿Cómo solicitas actualmente tus permisos o vacaciones en tu trabajo?
- ¿Qué proceso sigues para revisar tu asistencia?
- ¿Cómo consultas los datos de tu contrato, tu puesto y tu jefe directo? Si algún dato personal está incorrecto, ¿cómo solicitas su corrección?
- ¿Qué es lo que más te frustra o te quita tiempo en esos procesos actuales?
- ¿Qué características te harían confiar en una plataforma para gestionar tus datos laborales?

**Validación de la aplicación móvil**

*Segmento Recursos Humanos:*

- Revisa una solicitud pendiente de un colaborador y apruébala o recházala. ¿La información presentada fue suficiente para tomar una decisión sin resultar abrumadora?
- Busca un colaborador y revisa sus datos personales y laborales. ¿La información mostrada es relevante para Recursos Humanos? ¿Consideras que falta o sobra algún dato?
- Si tuvieras que registrar un nuevo colaborador desde el celular, ¿dónde iniciarías este proceso?
- Revisa los registros de asistencia de los colaboradores de un área. ¿La información se comprende correctamente en una pantalla pequeña?
- ¿Qué tareas administrativas realizarías desde el celular y cuáles preferirías realizar desde una laptop?

*Segmento Colaboradores:*

- Realiza una solicitud de vacaciones seleccionando las fechas indicadas. ¿El proceso fue cómodo de realizar desde un dispositivo móvil?
- Consulta tu saldo de vacaciones y revisa el estado de tus solicitudes. ¿Pudiste encontrar esta información sin dificultad?
- Busca la información correspondiente a tu puesto, jefe directo y documentos laborales. ¿Fue rápido encontrar estos datos?
- Si ocurre un problema o algún dato no se guarda correctamente, ¿consideras que la aplicación explica el error con claridad?
- ¿Te resultaría útil recibir una notificación cuando una solicitud sea aprobada o rechazada?

**Usabilidad, arquitectura de información y diseño inclusivo**

- ¿La navegación entre las diferentes pantallas fue intuitiva? ¿Hubo alguna sección en la que te sintieras perdido?
- ¿Los botones y textos tienen un tamaño adecuado para interactuar cómodamente desde un celular?
- ¿Los íconos, botones y elementos gráficos son fáciles de comprender sin explicaciones adicionales?
- ¿Consideras que una persona con poca experiencia tecnológica o con dificultades visuales o motoras podría utilizar la aplicación?
- ¿Fue fácil encontrar y utilizar la opción para cambiar el idioma? ¿Los textos se comprenden correctamente?

**Preguntas de cierre**

- Si pudieras agregar, eliminar o modificar una sola característica de la aplicación, ¿cuál sería?
- ¿Qué fue lo que más te gustó de la experiencia utilizando Flowboard?
- ¿Te sentiste seguro al interactuar con información sensible, como registros de asistencia o datos personales?
- ¿Recomendarías esta aplicación móvil en tu lugar de trabajo? ¿Por qué?

**Validación de la versión final (TB2)**

Para la entrega final se programa una nueva ronda de entrevistas de validación sobre la versión del Sprint 3 de la aplicación Flutter, instalada desde Firebase App Distribution en el celular de cada participante, de modo que la prueba se haga en un dispositivo físico y no en un emulador. Se mantienen los dos segmentos objetivo y la estructura de las sesiones anteriores, y las tareas de validación se centran en los flujos que se completaron o mejoraron en el Sprint 3:

- *Segmento Colaboradores:* revisar el inicio y marcar la entrada, enviar una solicitud de vacaciones y ver el aviso cuando cambia su estado, y abrir una boleta con la huella.
- *Segmento Recursos Humanos:* atender una solicitud pendiente desde la campana del panel, revisar el estado ambiental de una oficina en Bienestar y buscar a un colaborador.

Al final de cada sesión se aplican las mismas preguntas de usabilidad, arquitectura de información y diseño inclusivo, y las preguntas de cierre de esta sección. La ronda final se realizó con tres participantes: una analista del segmento de Recursos Humanos y dos colaboradores.


### 4.3.2. Registro de Entrevistas

Las Figuras 181 a 185 presentan el registro visual de las entrevistas de validación realizadas a los segmentos de Recursos Humanos y colaboradores.

Para recursos humanos se realizaron tres entrevistas, para los colaboradores se realizaron dos entrevistas, cinco en total. Por cada una se registra el nombre, la edad, el distrito, una captura del video, el enlace al video en el OneDrive del curso con el minuto de inicio y la duración, y un resumen de las apreciaciones del entrevistado sobre el Landing Page y la aplicación móvil en Android.

**Segmento 1: Personal de Recursos Humanos**

**Entrevista 1:**

Nombre: Jean Paul Iberabarja

Edad: 27 años 

Distrito: Cercado de Lima

Link de la entrevista: 
https://upcedupe-my.sharepoint.com/:v:/g/personal/u202412270_upc_edu_pe/IQDPcnM8nRyoRoK1Wm8upqf-AWqoJEBb4hrBLkkAjoxgOSI?e=qtz6nT&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifSwicGxheWJhY2tPcHRpb25zIjp7InN0YXJ0VGltZUluU2Vjb25kcyI6MC40OX19

Timing donde inicia la entrevista: 0:00

Duración completa de la entrevista: 4 minutos 50 segundos

**Figura 181:** *Captura de la entrevista de validación al segmento de Recursos Humanos, entrevista 1*

![Entrevista de validación 1 - de Recursos Humanos](assets/Chapter-4/validacion-s1-01.png)

*Nota.* Cuadro del video de la sesión de validación. Elaboración propia.

**Resumen de la entrevista:**

El entrevistado, Jean Paul Iberabarja, de 27 años y residente del Cercado de Lima, trabaja en el área de Recursos Humanos de la Academia de Ingeniería y utiliza diariamente plataformas digitales para gestionar remuneraciones, descuentos, horarios, vacaciones y horas adicionales de los trabajadores. Durante la evaluación del Landing Page de Flowboard, identificó que la solución está dirigida a colaboradores y empresas interesadas en gestionar y consultar información laboral. Consideró que la organización de las secciones es lógica, intuitiva y fácil de comprender, ya que cada apartado complementa al anterior. Asimismo, destacó que los diagramas, los recuadros con esquinas redondeadas y las secciones de seguridad y preguntas frecuentes transmiten una imagen amigable y confiable.
Respecto a la aplicación móvil, consideró que la información presentada está correctamente organizada y resulta suficiente para comprender las funcionalidades sin generar una sobrecarga visual. Valoró la simplificación de las pantallas y la posibilidad de consultar información laboral desde cualquier lugar. Indicó que utilizaría el celular principalmente para tareas de consulta, como revisar saldos de vacaciones, notificaciones y estados de solicitudes. Por otro lado, preferiría realizar tareas administrativas más delicadas, como cargar boletas o asignar beneficios, desde una computadora para reducir posibles errores. Finalmente, sugirió que determinadas acciones administrativas desde el celular estén disponibles únicamente para usuarios con los permisos correspondientes. En general, manifestó una percepción positiva de Flowboard y consideró que tanto la aplicación web como la móvil son herramientas adecuadas para la gestión empresarial.

**Entrevista 2:**

Nombre: Carmen Julia Kichizabala

Edad: 23 años 

Distrito: Santiago de Surco

Link de la entrevista: 
https://upcedupe-my.sharepoint.com/:v:/g/personal/u202412270_upc_edu_pe/IQDPcnM8nRyoRoK1Wm8upqf-AWqoJEBb4hrBLkkAjoxgOSI?e=E8X7fB&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifSwicGxheWJhY2tPcHRpb25zIjp7InN0YXJ0VGltZUluU2Vjb25kcyI6MjkwLjg2fX0%3D

Timing donde inicia la entrevista: 4:50

Duración completa de la entrevista: 5 minutos

**Figura 182:** *Captura de la entrevista de validación al segmento de Recursos Humanos, entrevista 2*

![Entrevista de validación 1 - de Recursos Humanos](assets/Chapter-4/validacion-s1-02.png)

*Nota.* Cuadro del video de la sesión de validación. Elaboración propia.

**Resumen de la entrevista:**

La entrevistada, Carmen Julia Kichizabala, de 23 años y residente del distrito de Surco, trabaja como psicóloga organizacional en el equipo de atracción de talento de Grupo CARSA, donde utiliza diariamente plataformas digitales para gestionar información laboral. Durante la entrevista, explicó que las solicitudes de vacaciones se realizan mediante correo electrónico y requieren la aprobación del área de Bienestar, mientras que la revisión de asistencia y la actualización de datos dependen de diferentes responsables. Señaló que una de sus principales dificultades es el tiempo de espera para obtener respuestas o realizar modificaciones, por lo que considera importante contar con una plataforma rápida y que garantice la protección de la información personal de los colaboradores.
Durante la evaluación del Landing Page de Flowboard, destacó las funcionalidades relacionadas con la seguridad de los datos, la consulta de información laboral y la gestión de vacaciones. Consideró que la plataforma permite centralizar la información de Recursos Humanos y otorgar a los colaboradores acceso a determinadas funcionalidades. Asimismo, sugirió colocar en una posición más visible la sección relacionada con la trazabilidad de las solicitudes, ya que considera importante que los trabajadores puedan conocer el estado de sus trámites. Respecto al diseño, señaló que la página transmite una imagen corporativa y seria, con textos y botones comprensibles.
Respecto a la aplicación móvil, pudo revisar y aprobar solicitudes, acceder al registro de colaboradores y consultar la asistencia por área. Consideró que la navegación es generalmente intuitiva y que la información de asistencia se comprende correctamente. No obstante, señaló que el botón para registrar un nuevo colaborador resultaba poco visible debido a su similitud de color con otros elementos de la interfaz. También observó que algunos textos se mostraban pequeños en el emulador y recomendó utilizar colores más llamativos para destacar botones e indicadores de estado. Adicionalmente, propuso mostrar la fecha de ingreso o antigüedad laboral del colaborador al evaluar solicitudes de vacaciones. Finalmente, destacó la funcionalidad de aprobación y rechazo de solicitudes como una de las más útiles, debido al ahorro de tiempo que podría representar para Recursos Humanos. Manifestó que recomendaría implementar Flowboard en su lugar de trabajo, considerando las mejoras señaladas, especialmente por su potencial para agilizar los procesos y mejorar la atención de las solicitudes de los colaboradores.

**Entrevista 3:**

Nombre: Jimena Vázquez

Edad: 22 años

Distrito: Chorrillos

Link de la entrevista:
https://upcedupe-my.sharepoint.com/:v:/g/personal/u202412270_upc_edu_pe/IQDPcnM8nRyoRoK1Wm8upqf-AWqoJEBb4hrBLkkAjoxgOSI?e=YMLAFp&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifSwicGxheWJhY2tPcHRpb25zIjp7InN0YXJ0VGltZUluU2Vjb25kcyI6NTg1LjM0fX0%3D

Timing donde inicia la entrevista: 9:45

Duración completa de la entrevista: 4 minutos 41 segundos

**Figura 183:** *Captura de la entrevista de validación al segmento de Recursos Humanos, entrevista 3*

![Entrevista de validación 2 - de Recursos Humanos](assets/Chapter-4/validacion-s1-03.png)

*Nota.* Cuadro del video de la sesión de validación. Elaboración propia.

**Resumen de la entrevista:**

La entrevistada, Jimena Vázquez, de 22 años y residente del distrito de Chorrillos, trabaja como asistente de reclutamiento y selección en la consultora multinacional Manpower, donde utiliza constantemente plataformas digitales como Pandapé y otros portales de empleo para realizar sus actividades laborales. Durante la entrevista, explicó que las solicitudes de vacaciones, permisos y descansos médicos se gestionan mediante correos electrónicos y una plataforma interna que considera compleja de utilizar. Asimismo, indicó que el registro de colaboradores requiere procedimientos adicionales para acceder al sistema. Señaló que una de sus principales dificultades es depender de una computadora para realizar estas gestiones, por lo que considera que disponer de estas funcionalidades desde un celular permitiría trabajar de manera más práctica.
Durante la evaluación del Landing Page de Flowboard, destacó la organización de las secciones y la claridad de los títulos, especialmente aquellos relacionados con vacaciones, planillas, registros y los diferentes perfiles de usuario. Consideró que la página comunica correctamente las funcionalidades de la plataforma y que la sección de preguntas frecuentes permite resolver dudas de manera rápida. Asimismo, señaló que el orden del contenido es lógico y adecuado para los procesos de Recursos Humanos. Respecto al diseño visual, manifestó que la página presenta una apariencia moderna y corporativa, apropiada para empresas que necesitan mantener organizada su información laboral.
En la validación de la aplicación móvil, consideró que la información de las solicitudes está correctamente distribuida y que las acciones de aprobación o rechazo de vacaciones y descansos médicos resultan prácticas al contar con los datos necesarios en pantalla. También destacó la utilidad del módulo de personal, especialmente la posibilidad de acceder a los expedientes de los colaboradores y consultar documentos como certificados de estudios, documentos de identidad y contratos de trabajo. Respecto al módulo de asistencia, valoró la posibilidad de consultar los registros de los trabajadores mediante filtros y seleccionar fechas específicas desde un calendario, facilitando el seguimiento de la puntualidad y las tardanzas.

**Segmento 2: Colaboradores**

**Entrevista 1:**

Nombre: María del Carmen Espichán

Edad: 25

Distrito: Lima

Link de la entrevista:
https://upcedupe-my.sharepoint.com/:v:/g/personal/u202412270_upc_edu_pe/IQDPcnM8nRyoRoK1Wm8upqf-AWqoJEBb4hrBLkkAjoxgOSI?e=CRv1jT&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifSwicGxheWJhY2tPcHRpb25zIjp7InN0YXJ0VGltZUluU2Vjb25kcyI6ODY2LjcxfX0%3D

Timing donde inicia la entrevista: 14:26

Duración completa de la entrevista: 5 minutos 16 segundos

**Figura 184:** *Captura de la entrevista de validación al segmento de colaboradores, entrevista 1*

![Entrevista de validación 1 - de colaboradores](assets/Chapter-4/validacion-s1-04.png)

*Nota.* Cuadro del video de la sesión de validación. Elaboración propia.

**Resumen de la entrevista:**

La entrevistada, María Espichán, de 25 años y residente de Salamanca, trabaja en el área legal de una empresa del sector comercial, donde utiliza diariamente plataformas digitales, principalmente desde una laptop. Durante la entrevista, explicó que actualmente las solicitudes de vacaciones se realizan mediante una plataforma externa y requieren la aprobación del jefe responsable. Asimismo, señaló que los registros de asistencia no están disponibles directamente para todos los colaboradores, mientras que los contratos y documentos laborales deben consultarse en un repositorio digital de terceros. Identificó como principal dificultad la falta de integración de estas herramientas con los procesos internos de la empresa, lo que dificulta encontrar documentos y acceder rápidamente a la información. Por ello, destacó la importancia de contar con accesos directos y una plataforma que reduzca los procedimientos innecesarios.
Durante la evaluación del Landing Page de Flowboard, comprendió que la solución busca centralizar y digitalizar la información laboral, facilitando la gestión de documentos y solicitudes. Destacó especialmente la visualización del seguimiento de las solicitudes mediante sus diferentes estados, ya que considera que uno de los principales problemas actuales es la falta de respuesta oportuna a los trámites de los colaboradores. Respecto a la organización visual, señaló que la página presenta una estructura ordenada y corporativa, con botones y textos comprensibles. Sin embargo, recomendó reducir la cantidad de texto en algunas secciones y utilizar más elementos visuales para comunicar las funcionalidades de manera rápida. Asimismo, consideró que la explicación sobre la integración con herramientas existentes podría presentarse con mayor claridad.
Durante la evaluación de la aplicación móvil, pudo explorar las funcionalidades de solicitudes, boletas de pago y perfil del colaborador. Consideró que la versión móvil mantiene una organización similar a la aplicación web y que la información relacionada con el estado de las solicitudes resulta fácil de comprender. Destacó que realizar solicitudes desde el celular podría ser incluso más cómodo que desde una laptop, debido a la disponibilidad y cercanía del dispositivo durante el día. En el módulo de boletas, reiteró la importancia de incorporar un mecanismo para reportar observaciones o disconformidades relacionadas con los pagos. Respecto al perfil, valoró la posibilidad de consultar la información laboral y el organigrama, aunque señaló que una representación jerárquica en forma de árbol podría facilitar la identificación de los superiores. También observó inicialmente que la versión móvil parecía mostrar menos información que la web, por lo que revisó las secciones del expediente y los documentos disponibles.

**Entrevista 2:**

Nombre: Gustavo Adolfo Arreglasebo Mozongo

Edad: 26 años

Distrito: Chorrillos

Link de la entrevista:
https://upcedupe-my.sharepoint.com/:v:/g/personal/u202412270_upc_edu_pe/IQDPcnM8nRyoRoK1Wm8upqf-AWqoJEBb4hrBLkkAjoxgOSI?e=nme3RZ&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifSwicGxheWJhY2tPcHRpb25zIjp7InN0YXJ0VGltZUluU2Vjb25kcyI6MTE1OS41Mn19

Timing donde inicia la entrevista: 15:08

Duración completa de la entrevista: 4 minutos 51 segundos

**Figura 185:** *Captura de la entrevista de validación al segmento de colaboradores, entrevista 2*

![Entrevista de validación 2 - de colaboradores](assets/Chapter-4/validacion-s1-05.png)

*Nota.* Cuadro del video de la sesión de validación. Elaboración propia.

**Resumen de la entrevista:**

El entrevistado, Gustavo Adolfo Arreglasebo Mozongo, de 26 años y residente del distrito de Chorrillos, trabaja como cajero en un establecimiento de Tottus, donde se encarga de atender a los clientes y apoyarlos durante sus compras. Durante la entrevista, mencionó que utiliza frecuentemente plataformas digitales y que prefiere el celular como dispositivo de trabajo debido a su comodidad y facilidad de uso. Explicó que actualmente solicita permisos y vacaciones comunicándose directamente con su supervisor, mientras que el registro de asistencia se realiza mediante un sistema de marcación presencial que posteriormente es revisado por su superior. Asimismo, señaló que las correcciones de datos personales deben solicitarse directamente al supervisor. Consideró que una plataforma de gestión laboral debe garantizar la privacidad de la información, ofrecer respuestas rápidas y presentar una interfaz clara y fácil de utilizar.
Durante la validación de la aplicación móvil de Flowboard, exploró las funcionalidades relacionadas con vacaciones, boletas de pago y perfil del colaborador. En el módulo de vacaciones, destacó la organización de la información, la visualización de fechas y movimientos, así como la posibilidad de consultar el saldo disponible. Consideró especialmente útil el botón para solicitar vacaciones, ya que permitiría realizar este procedimiento sin necesidad de acudir presencialmente al supervisor. Respecto al módulo de boletas, valoró la organización por años y meses, además de los indicadores visuales que permiten identificar los diferentes estados. Sin embargo, inicialmente interpretó las boletas como recibos de servicios, por lo que fue necesario aclarar que correspondían a documentos de pago laboral.
En la sección de perfil, destacó positivamente la presentación de los datos personales y laborales, especialmente las medidas visuales de protección de información sensible, como el ocultamiento parcial del documento de identidad y la restricción de visualización del sueldo. Consideró que estas características generan mayor confianza en la aplicación. No obstante, señaló que la ubicación del perfil dentro del apartado "Más" podría resultar confusa para algunos usuarios, quienes podrían esperar encontrar un acceso directo en la barra de navegación inferior. Asimismo, sugirió que las tarjetas informativas de la pantalla de inicio incluyan indicadores más visibles para reconocer que pueden presionarse y acceder a otras secciones.


**Entrevistas de validación de la versión final (TB2)**

**Segmento 1: Personal de Recursos Humanos**

**Entrevista:**

Nombre: Jimena Vázquez

Edad: 22 años 

Distrito: Chorrillos

Link de la entrevista: 
https://upcedupe-my.sharepoint.com/:v:/g/personal/u202412270_upc_edu_pe/IQBlLyMvEozCSb5_mWjv9cAuAYWaEGxth7Yek9zcckl4iF0?e=sazY5s&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifSwicGxheWJhY2tPcHRpb25zIjp7fX0%3D

Timing donde inicia la entrevista: 0:00

Duración completa de la entrevista: 3 minutos 43 segundos

**Figura 186:** *Captura de la entrevista de validación al segmento de Recursos Humanos, entrevista*

![Entrevista de validación - de Recursos Humanos](assets/Chapter-4/validacion-s2-01.png)

*Nota.* Cuadro del video de la sesión de validación. Elaboración propia.

**Resumen de la entrevista:**

La entrevistada, Jimena Vázquez, trabaja como analista del área de Recursos Humanos en la empresa multinacional Manpower. Durante la evaluación de la aplicación web Flowboard, consideró que la información presentada en el apartado de colaboradores es relevante y suficiente para las actividades de Recursos Humanos, destacando la organización de los datos personales, puestos, áreas y jefes directos. Señaló que esta información permite identificar rápidamente a los responsables y facilita la gestión de los colaboradores.
Respecto al módulo de solicitudes, valoró positivamente la posibilidad de aprobar solicitudes de manera rápida, especialmente aquellas relacionadas con vacaciones, ya que considera que permite agilizar los procesos administrativos. En el apartado de asistencia, destacó la correcta organización de la información sobre faltas y tardanzas; sin embargo, sugirió incorporar una opción para registrar justificaciones médicas.
En cuanto a la navegación, manifestó que la aplicación es intuitiva y visualmente atractiva, incluso para usuarios que la utilizan por primera vez. Indicó que las pestañas permiten acceder fácilmente a información sobre colaboradores, áreas, responsables, vacaciones y nóminas. Finalmente, consideró que los íconos, emojis y botones son comprensibles y contribuyen a identificar las funcionalidades. También destacó que los títulos complementan adecuadamente los elementos visuales cuando algún ícono podría generar dudas. En general, tuvo una percepción positiva de Flowboard y consideró que su organización facilita las tareas habituales del área de Recursos Humanos.

**Segmento 2: Colaboradores**

**Entrevista 1:**

Nombre: Gustavo Adolfo Arlozapo Mazonco

Edad: 25 años

Distrito: Chorrillos

Link de la entrevista:
https://upcedupe-my.sharepoint.com/:v:/g/personal/u202412270_upc_edu_pe/IQBlLyMvEozCSb5_mWjv9cAuAYWaEGxth7Yek9zcckl4iF0?e=XBpate&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifSwicGxheWJhY2tPcHRpb25zIjp7InN0YXJ0VGltZUluU2Vjb25kcyI6MjI0LjE3fX0%3D


Timing donde inicia la entrevista: 3:44

Duración completa de la entrevista: 4 minutos 58 segundos

**Figura 187:** *Captura de la entrevista de validación al segmento de colaboradores, entrevista 1*

![Entrevista de validación 1 - de colaboradores](assets/Chapter-4/validacion-s2-02.png)

*Nota.* Cuadro del video de la sesión de validación. Elaboración propia.

**Resumen de la entrevista:**
El entrevistado, Gustavo Adolfo Arlozapo Mazonco, de 25 años y residente del distrito de Chorrillos, trabaja en el área de atención al cliente en cajeros de Tottus. Durante la entrevista, comentó que utiliza plataformas digitales constantemente y que prefiere el celular como dispositivo principal por su comodidad. Actualmente, solicita permisos y vacaciones de manera presencial a su jefe directo, mientras que el control de asistencia se realiza mediante una tarjeta física con sellos. Asimismo, indicó que la información de su contrato, puesto y jefe directo se le proporciona al momento de su contratación. Entre las principales dificultades de sus procesos laborales, mencionó que los sistemas utilizados ocasionalmente se bloquean, lo que genera retrasos y estrés durante la atención a los clientes. Por ello, considera que la privacidad de los datos personales y la velocidad de respuesta son características fundamentales para confiar en una plataforma laboral.
Durante la evaluación de la aplicación móvil de Flowboard, valoró positivamente la facilidad para crear solicitudes de vacaciones, destacando que el proceso es directo y permite llegar rápidamente a la función deseada. También consideró que la pantalla principal presenta información relevante, como los días disponibles de vacaciones, las solicitudes pendientes y los registros de asistencia, de manera clara y organizada. Asimismo, manifestó que recibir notificaciones sobre la aprobación o rechazo de solicitudes sería muy útil para mantenerse informado y tomar decisiones oportunas.
Respecto a la usabilidad y accesibilidad, destacó el tamaño adecuado de los textos y botones, la claridad de los íconos y el uso de colores para diferenciar estados. Consideró que la navegación es intuitiva y que las funcionalidades están bien distribuidas; sin embargo, señaló que un usuario nuevo podría tener algunas dificultades iniciales para identificar dónde realizar determinadas acciones. Por ello, sugirió incorporar un tutorial introductorio que explique paso a paso las secciones y funcionalidades de la aplicación.


**Entrevista 2:**

Nombre: Camila Alcántara

Edad: 20 años

Distrito: Chorrillos

Link de la entrevista:
https://upcedupe-my.sharepoint.com/:v:/g/personal/u202412270_upc_edu_pe/IQBlLyMvEozCSb5_mWjv9cAuAYWaEGxth7Yek9zcckl4iF0?e=NqLxKg&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifSwicGxheWJhY2tPcHRpb25zIjp7InN0YXJ0VGltZUluU2Vjb25kcyI6NTIyLjA0fX0%3D

Timing donde inicia la entrevista: 8:42

Duración completa de la entrevista: 4 minutos 43 segundos

**Figura 188:** *Captura de la entrevista de validación al segmento de colaboradores, entrevista 2*

![Entrevista de validación 2 - de colaboradores](assets/Chapter-4/validacion-s2-03.png)

*Nota.* Cuadro del video de la sesión de validación. Elaboración propia.

**Resumen de la entrevista:**
La entrevistada, Camila Alcántara, de 20 años y residente del distrito de Chorrillos, trabaja como reponedora de almacén en Metro. Durante la entrevista, comentó que no utiliza frecuentemente plataformas digitales en su trabajo, debido a que sus actividades son principalmente prácticas, y que su dispositivo de uso habitual es el celular con sistema operativo Android. Actualmente, solicita permisos y vacaciones acercándose presencialmente a Recursos Humanos o buscando al supervisor de turno para completar formularios físicos. Indicó que estos procedimientos suelen retrasarse debido a sus horarios de trabajo y a la dificultad para coincidir con los responsables. Asimismo, registra su asistencia mediante un reloj biométrico, pero no tiene acceso directo a sus registros, por lo que debe solicitar reportes impresos para consultar sus horas acumuladas o tardanzas. Respecto a sus datos laborales, mencionó que generalmente solo puede consultarlos en la copia física de su contrato y que cualquier corrección debe solicitarse presencialmente. Considera que los procesos en papel generan pérdida de tiempo, especialmente durante sus minutos de refrigerio. Por ello, considera importante que una plataforma sea oficial, permita identificarse mediante un código personal y proporcione comprobantes de las solicitudes realizadas, además de mostrar correctamente los horarios y descuentos.
Durante la evaluación de la aplicación móvil de Flowboard, pudo interactuar con el módulo de solicitudes y completar el proceso de registro de una solicitud de vacaciones, incluyendo fechas y motivo. Consideró que realizar este procedimiento desde una pantalla pequeña fue cómodo y sencillo. También manifestó que recibir notificaciones cuando una solicitud sea aprobada o rechazada sería bastante necesario para mantenerse informada sobre su estado.
En cuanto a la usabilidad y arquitectura de información, destacó que la navegación entre pantallas es clara e intuitiva, y que los botones, textos e íconos tienen un tamaño adecuado para utilizarse desde un celular. Sin embargo, señaló que para personas con dificultades visuales sería conveniente permitir aumentar el tamaño de las letras. Asimismo, sugirió evitar que la pantalla presente demasiada información para no saturar visualmente al usuario.


### 4.3.3. Evaluaciones según heurísticas

Las Figuras 189 a 192 presentan las evidencias visuales utilizadas para evaluar la solución según las heurísticas de usabilidad seleccionadas.

**UX Heuristics & Principles Evaluation**
**Usability - Inclusive Design - Information Architecture**

| | |
| :---- | :---- |
| **CARRERA** | Ingeniería de Software |
| **CURSO** | 1ACC0238 Aplicaciones para Dispositivos Móviles |
| **NRC** | 4951 |
| **PROFESORES** | Mayta Guillermo, Jorge Luis |
| **AUDITOR** | Performily |
| **CLIENTE(S)** | Performily |

**SITE o APP A EVALUAR:** Flowboard (Landing Page y aplicación nativa para Android, versión del Sprint 1)

**TAREAS A EVALUAR:**

El alcance de esta evaluación incluye la revisión de la usabilidad de las siguientes tareas:

1. Comprender la propuesta de valor y llegar al llamado a la acción en el Landing Page.
2. Registrar a un nuevo colaborador.
3. Revisar la asistencia de un área.
4. Revisar y resolver una solicitud.
5. Asignar un beneficio a un área y registrar su entrega.
6. Revisar los indicadores y el histórico de un espacio de trabajo.
7. Ajustar el saldo de vacaciones de un colaborador.

No están incluidas en esta versión de la evaluación las siguientes tareas:

1. Iniciar sesión, cerrar sesión y cambiar la contraseña temporal (IAM, Sprint 2).
2. Consultar y descargar boletas como colaborador con verificación biométrica (UF-03, Sprint 2).
3. Recibir la notificación de cambio de estado de una solicitud (US36, Sprint 2).
4. Usar la vista del colaborador (perfil, solicitudes, asistencia, beneficios y saldo propios), que se entrega en el Sprint 2.
5. Usar la aplicación cross-platform en Flutter (Sprint 2).

**ESCALA DE SEVERIDAD:**

Los errores serán puntuados tomando en cuenta la siguiente escala de severidad:

| Nivel | Descripción |
| :----: | :---- |
| 1 | Problema superficial: puede ser fácilmente superado por el usuario y ocurre con muy poca frecuencia. No necesita ser arreglado a no ser que exista disponibilidad de tiempo. |
| 2 | Problema menor: puede ocurrir un poco más frecuentemente o es un poco más difícil de superar para el usuario. Se le debería asignar una prioridad baja resolverlo de cara al siguiente release. |
| 3 | Problema mayor: ocurre frecuentemente o los usuarios no son capaces de resolverlos. Es importante que sean corregidos y se les debe asignar una prioridad alta. |
| 4 | Problema muy grave: un error de gran impacto que impide al usuario continuar con el uso de la herramienta. Es imperativo que sea corregido antes del lanzamiento. |

**TABLA RESUMEN:**

| # | Problema | Escala de severidad | Heurística/Principio violada(o) |
| :----: | :---- | :----: | :---- |
| 1 | No existe inicio de sesión: el rol se fija en la aplicación y no se puede cambiar de usuario | 3 | Usability: Libertad y control del usuario |
| 2 | Beneficios y Bienestar solo se encuentran dentro de “Más”, sin acceso desde la vista principal de Recursos Humanos | 2 | Information Architecture: Is it findable? |
| 3 | El error de conexión dice “No se pudo conectar con el servidor” sin indicar qué hacer, salvo en el saldo de vacaciones, que sí muestra datos guardados | 2 | Usability: Ayudar a reconocer, diagnosticar y recuperarse de errores |
| 4 | En el gráfico del histórico ambiental los niveles se distinguen por color; las barras no tienen etiqueta propia | 1 | Inclusive Design: Proporciona experiencias comparables |

**DESCRIPCIÓN DE PROBLEMAS:**

**PROBLEMA #1:** No existe inicio de sesión: el rol se fija en la aplicación y no se puede cambiar de usuario

**Severidad:** 3
**Heurística violada:** Usability - Libertad y control del usuario

**Problema:** La aplicación toma el usuario y el rol de valores fijos, porque el bounded context IAM se implementa en el Sprint 2. El dispositivo siempre abre con el mismo usuario de Recursos Humanos, no es posible cambiar de usuario y ninguna información está protegida por credenciales.

**Figura 189:** *Aplicación abierta directamente en la vista de Recursos Humanos*

![Problema 1](assets/Chapter-4/heuristica-p3.png)

*Nota.* Elaboración propia.

**Recomendación:** Priorizar en el Sprint 2 las User Stories US02 a US04 y TS02 (inicio de sesión, cambio de contraseña temporal, cierre de sesión y autorización por token), para que el rol se obtenga de la sesión.

**PROBLEMA #2:** Beneficios y Bienestar solo se encuentran dentro de “Más”, sin acceso desde la vista principal de Recursos Humanos

**Severidad:** 2
**Heurística violada:** Information Architecture - Is it findable?

**Problema:** Para asignar un beneficio o revisar un espacio de trabajo, el usuario de Recursos Humanos debe abrir “Más” y luego la opción correspondiente. Es una tarea recurrente que queda a dos niveles de profundidad y que el usuario no descubre si no explora el menú.

**Figura 190:** *Menú Más de Recursos Humanos*

![Problema 2](assets/Chapter-4/heuristica-p4.png)

*Nota.* Elaboración propia.

**Recomendación:** Incluir en el Panel de Recursos Humanos accesos directos a los pendientes de Beneficios (por entregar) y de Bienestar (espacios en nivel peligroso).

**PROBLEMA #3:** El error de conexión no indica qué hacer

**Severidad:** 2
**Heurística violada:** Usability - Ayudar a reconocer, diagnosticar y recuperarse de errores

**Problema:** Cuando el API no responde, la mayoría de pantallas muestra “No se pudo conectar con el servidor” con un botón Reintentar, sin explicar si el problema es la conexión del celular o el servicio. Solo el saldo de vacaciones conserva los últimos datos sincronizados; el resto de pantallas queda vacío.

**Figura 191:** *Mensaje de error de conexión*

![Problema 3](assets/Chapter-4/heuristica-p5.png)

*Nota.* Elaboración propia.

**Recomendación:** Distinguir la falta de conexión del dispositivo de un error del servicio, sugerir revisar la conexión en el primer caso y extender la caché local de Room a las consultas más frecuentes de Recursos Humanos (asistencia, solicitudes y beneficios).

**PROBLEMA #4:** Los niveles del histórico ambiental se distinguen por color

**Severidad:** 1
**Heurística violada:** Inclusive Design - Proporciona experiencias comparables

**Problema:** En el gráfico del histórico, los días con nivel deficiente o peligroso se pintan de otro color. La leyenda indica el significado, pero una persona con dificultad para distinguir colores no puede saber qué barra corresponde a cada nivel.

**Figura 192:** *Gráfico del histórico ambiental*

![Problema 4](assets/Chapter-4/heuristica-p7.png)

*Nota.* Elaboración propia.

**Recomendación:** Agregar una marca adicional a las barras fuera de rango (por ejemplo un patrón o un ícono de advertencia sobre la barra) y una descripción accesible del gráfico para lectores de pantalla.

**Evaluación de la versión del Sprint 2**

La evaluación anterior se realizó sobre la versión del Sprint 1. Con la entrega del Sprint 2, que incorporó el inicio de sesión, la vista del colaborador y la aplicación Flutter, el equipo repitió la evaluación según heurísticas sobre ambas aplicaciones. Las Figuras 190 a 195 presentan las evidencias visuales de esta segunda evaluación.

**UX Heuristics & Principles Evaluation**
**Usability - Inclusive Design - Information Architecture**

| | |
| :---- | :---- |
| **CARRERA** | Ingeniería de Software |
| **CURSO** | 1ACC0238 Aplicaciones para Dispositivos Móviles |
| **NRC** | 4951 |
| **PROFESORES** | Mayta Guillermo, Jorge Luis |
| **AUDITOR** | Diaz Villalba, Diego Alonso |
| **CLIENTE(S)** | Performily |

**SITE o APP A EVALUAR:** Flowboard (versión del Sprint 2), en sus dos aplicaciones: la aplicación nativa para Android (Kotlin con Jetpack Compose) y la aplicación multiplataforma (Flutter). Ambas atienden a los dos roles de la plataforma, personal de Recursos Humanos y colaborador. Cuando un problema solo ocurre en una versión, se indica en el título.

**TAREAS A EVALUAR:**

El alcance de esta evaluación incluye la revisión de la usabilidad de las siguientes tareas:

1. Inicio de sesión con correo corporativo y contraseña.
2. Recuperación de acceso desde la opción "Olvidé mi contraseña".
3. Cambio de idioma de la aplicación.
4. Uso del acceso con huella digital.
5. Navegación por la barra inferior y por la pestaña "Más", con el rol de Recursos Humanos y con el rol de colaborador.
6. Acceso a la asistencia propia del personal de Recursos Humanos (marcar entrada y salida).


No están incluidas en esta versión de la evaluación las siguientes tareas:

1. Creación, revisión y resolución de solicitudes.
2. Registro y edición de colaboradores.
3. Carga y descarga de boletas de pago.
4. Gestión de beneficios y saldo de vacaciones.
5. Monitoreo de bienestar laboral.
6. Evaluación de la seguridad del proceso de autenticación.
7. Pruebas de rendimiento, tiempos de respuesta y uso sin conexión.
8. Evaluación de las reglas de negocio y del funcionamiento del backend.

**ESCALA DE SEVERIDAD:**

Los errores serán puntuados tomando en cuenta la siguiente escala de severidad:

| Nivel | Descripción |
|---|---|
| 1 | Problema superficial: puede ser fácilmente superado por el usuario y ocurre con muy poca frecuencia. No necesita ser arreglado a no ser que exista disponibilidad de tiempo. |
| 2 | Problema menor: puede ocurrir un poco más frecuentemente o es un poco más difícil de superar para el usuario. Se le debería asignar una prioridad baja de cara al siguiente release. |
| 3 | Problema mayor: ocurre frecuentemente o los usuarios no son capaces de resolverlo. Es importante que sea corregido y se le debe asignar una prioridad alta. |
| 4 | Problema muy grave: un error de gran impacto que impide al usuario continuar con el uso de la herramienta. Es imperativo que sea corregido antes del lanzamiento. |

**TABLA RESUMEN:**

| # | Problema | Escala de severidad | Heurística/Principio violada(o) |
|---|---|---|---|
| 1 | Secciones de la app Flutter (Inicio del colaborador, Bienestar y Notificaciones) que muestran una pantalla de "todavía no integrada" | 4 | Information Architecture: Is it Usable? / Information Architecture: Is it Valuable? |
| 2 | La pantalla "Recuperar acceso" no da ningún contacto ni acción para recuperar la contraseña | 3 | Usability: Ayudar a los usuarios a reconocer, diagnosticar y recuperarse de errores / Information Architecture: Is it Usable? |
| 3 | El selector "ES / EN" no cambia el idioma de la aplicación | 2 | Usability: Visibilidad del estado del sistema / Information Architecture: Is it Credible? |
| 4 | La opción de huella digital aparece siempre deshabilitada | 2 | Usability: Diseño estético y minimalista / Inclusive Design: Agrega valor |
| 5 | La barra inferior del colaborador no es igual en la app nativa y en la app Flutter | 2 | Usability: Consistencia y estándares / Information Architecture: Is it Findable? |
| 6 | El personal de RR. HH. marca su propia asistencia desde "Más", escondida en un segundo nivel | 2 | Usability: Flexibilidad y eficiencia de uso / Information Architecture: Is it Findable? |

**DESCRIPCIÓN DE PROBLEMAS:**

**PROBLEMA #1: Secciones de la app Flutter que muestran una pantalla de "todavía no integrada"**

**Severidad:** 4
**Heurística violada:** Information Architecture – Is it Usable? / Information Architecture – Is it Valuable?

**Problema:**
En la app Flutter, tres opciones que aparecen en la navegación llevan a una pantalla que solo dice "Esta sección todavía no está integrada en la app". Estas opciones son la pestaña "Inicio" del colaborador, la opción "Bienestar" del menú "Más" de Recursos Humanos y el botón de notificaciones del panel de Recursos Humanos. En la app nativa estas mismas secciones sí funcionan. El usuario ve la opción y la toca, pero no puede hacer nada con ella, y en el caso del colaborador "Inicio" es la primera pestaña que ve al ingresar.

**Figura 193:** *Pantalla "todavía no integrada" en la app Flutter*

![Pantalla "todavía no integrada" en la app Flutter](assets/Chapter-4/heuristica-s2-p1.png)

*Nota.* Captura de pantalla de la pestaña "Inicio" del colaborador, de "Más › Bienestar" y del botón de notificaciones del panel de RR. HH. en la app Flutter. Elaboración propia.

**Recomendación:**
Terminar estas tres pantallas en Flutter siguiendo lo que ya existe en la app nativa. Si no alcanza el tiempo, ocultar esas opciones hasta que estén listas, para que el usuario no entre a una pantalla vacía.

**PROBLEMA #2: La pantalla "Recuperar acceso" no da ningún contacto ni acción**

**Severidad:** 3
**Heurística violada:** Usabilidad – Ayudar a los usuarios a reconocer, diagnosticar y recuperarse de errores / Information Architecture – Is it Usable?

**Problema:**
Al tocar "Olvidé mi contraseña", las dos apps explican que Recursos Humanos genera una contraseña temporal y que llega al correo corporativo. Pero el recuadro "Contacto de Recursos Humanos" solo dice "Solicita el contacto oficial a tu organización", sin correo, teléfono ni botón para escribir. Un colaborador que no puede ingresar no sabe a quién pedir la contraseña temporal, así que no puede resolver el problema por sí solo.

**Figura 194:** *Pantalla Recuperar acceso*

![Pantalla Recuperar acceso](assets/Chapter-4/heuristica-s2-p2.png)

*Nota.* Captura de la pantalla "Recuperar acceso" de ambas apps. Elaboración propia.

**Recomendación:**
Mostrar un contacto real configurable por organización, por ejemplo un correo de Recursos Humanos con un botón "Escribir a Recursos Humanos" que abra la aplicación de correo.

**PROBLEMA #3: El selector "ES / EN" no cambia el idioma de la aplicación**

**Severidad:** 2
**Heurística violada:** Usabilidad – Visibilidad del estado del sistema / Information Architecture – Is it Credible?

**Problema:**
En el pie del inicio de sesión aparece "ES / EN", que se ve como un selector de idioma. En la app nativa es solo un texto con un ícono: no se puede tocar y no pasa nada. En la app Flutter sí se puede tocar, pero abre un aviso que dice que la traducción al inglés todavía no está disponible. Algo que parece una función y no lo es hace dudar al usuario de si la app funciona bien.

**Figura 195:** *Selector ES / EN del inicio de sesión*

![Selector ES / EN del inicio de sesión](assets/Chapter-4/heuristica-s2-p3.png)

*Nota.* Captura del pie del login en ambas apps y del aviso de la app Flutter. Elaboración propia.

**Recomendación:**
Mientras no exista la traducción, quitar el selector del login y dejar el idioma como información en "Cuenta y seguridad". Si se mantiene, que en ambas apps responda igual, con el mismo aviso.

**PROBLEMA #4: La opción de huella digital aparece siempre deshabilitada**

**Severidad:** 2
**Heurística violada:** Usabilidad – Diseño estético y minimalista / Inclusive Design – Agrega valor

**Problema:**
En el inicio de sesión de las dos apps hay un botón "Ingresar con huella digital" que está deshabilitado, y en "Cuenta y seguridad" hay un interruptor "Desbloqueo con huella" también deshabilitado (con el texto "Disponible cuando se integre la autenticación biométrica"). En la app Flutter el botón del login explica esto en un tooltip, pero en la nativa no hay ninguna explicación. Son controles que ocupan espacio y no se pueden usar. La verificación biométrica sí funciona en la app Flutter, pero solo para abrir las boletas propias, por lo que el usuario encuentra la huella habilitada en una pantalla y deshabilitada en otras.

**Figura 196:** *Opción de huella digital deshabilitada*

![Opción de huella digital deshabilitada](assets/Chapter-4/heuristica-s2-p4.png)

*Nota.* Captura del login y de "Cuenta y seguridad" en ambas apps. Elaboración propia.

**Recomendación:**
Ocultar el botón del login y el interruptor de "Cuenta y seguridad" hasta implementar el ingreso con huella, o reutilizar en ellos la verificación con `local_auth` que ya usa la consulta de boletas en la app Flutter.

**PROBLEMA #5: La barra inferior del colaborador no es igual en las dos apps**

**Severidad:** 2
**Heurística violada:** Usabilidad – Consistencia y estándares / Information Architecture – Is it Findable?

**Problema:**
La app nativa le da al colaborador las pestañas Inicio, Solicitudes, Asistencia, Boletas y Más. La app Flutter le da Inicio, Solicitudes, Asistencia, Boletas y Perfil. El README de la app Flutter dice que tiene las mismas funciones y el mismo diseño que la nativa, pero la última pestaña es distinta. En la nativa, el perfil, los beneficios, el saldo de vacaciones, el organigrama y las notificaciones están dentro de "Más", y en Flutter no queda claro dónde encontrarlos. Un usuario que cambia de una app a la otra tiene que volver a aprender dónde está cada cosa.

**Figura 197:** *Barra inferior del colaborador en ambas aplicaciones*

![Barra inferior del colaborador en ambas aplicaciones](assets/Chapter-4/heuristica-s2-p5-1.png)

![Barra inferior del colaborador en ambas aplicaciones](assets/Chapter-4/heuristica-s2-p5-2.png)

*Nota.* Captura de la barra inferior del colaborador en ambas apps. Elaboración propia.

**Recomendación:**
Dejar la misma barra en las dos apps. Lo más simple es que Flutter use "Más" como la nativa, con las mismas secciones del colaborador adentro.

**PROBLEMA #6: El personal de RR. HH. marca su propia asistencia desde "Más"**

**Severidad:** 2
**Heurística violada:** Usabilidad – Flexibilidad y eficiencia de uso / Information Architecture – Is it Findable?

**Problema:**
El personal de Recursos Humanos también es colaborador y debe marcar su entrada y salida. Pero la pestaña "Asistencia" de su barra inferior es la del equipo, y su asistencia personal está en "Más › Mi asistencia" (sección "Mi cuenta"). Es una acción que se hace todos los días y necesita entrar a un segundo nivel para hacerla. Además, el nombre "Asistencia" en la barra no deja claro que no es la propia.

**Figura 198:** *Opción Mi asistencia dentro de Más*

![Opción Mi asistencia dentro de Más](assets/Chapter-4/heuristica-s2-p6-1.png)
![Opción Mi asistencia dentro de Más](assets/Chapter-4/heuristica-s2-p6-2.png)

*Nota.* Captura de "Más" con la opción "Mi asistencia" en la app nativa o en Flutter. Elaboración propia.

**Recomendación:**
Agregar un acceso directo para marcar entrada y salida en el panel de Recursos Humanos, o separar claramente en la pestaña "Asistencia" las dos vistas ("Mi asistencia" y "Equipo").

---

*Nota de la evaluación.* Los hallazgos se basan en la revisión de las dos aplicaciones y de su código fuente (versión local de la rama `develop` de la app Flutter y de la app nativa). La app Flutter sigue en desarrollo, por lo que el problema #1 puede dejar de aplicar cuando se terminen esas pantallas.

**Seguimiento de los problemas de la evaluación del Sprint 2**

Antes de la validación final, el equipo revisó en qué estado quedaron al cierre del Sprint 3 los seis problemas de la evaluación de la versión del Sprint 2. La revisión se hizo sobre el código de la aplicación Flutter de la rama `main` y sobre el historial de commits de la aplicación nativa. La Tabla 40 muestra que tres problemas quedaron corregidos, uno quedó parcialmente corregido y dos siguen pendientes, y estos últimos pasan al roadmap de las conclusiones.

**Tabla 40:** *Estado de los problemas de la evaluación heurística del Sprint 2 al cierre del Sprint 3*

| # | Problema | Severidad | Estado | Evidencia |
| :----: | :---- | :----: | :----: | :---- |
| 1 | Secciones de la app Flutter que muestran una pantalla de "todavía no integrada" | 4 | Corregido | El inicio del colaborador (9e9c389), Bienestar (4cff8bb) y las notificaciones (870cf84 y a6346cf) ya tienen sus pantallas; la pantalla temporal solo queda como respaldo para rutas no registradas. |
| 2 | La pantalla "Recuperar acceso" no da ningún contacto ni acción | 3 | Pendiente | El recuadro de contacto sigue mostrando "Solicita el contacto oficial a tu organización" en `login_screen.dart`. |
| 3 | El selector "ES / EN" no cambia el idioma de la aplicación | 2 | Parcial | En Flutter el selector ya no aparece en el login y el idioma se muestra como información en Cuenta y seguridad; la traducción al inglés sigue pendiente. En la aplicación nativa no hubo cambios sobre este punto. |
| 4 | La opción de huella digital aparece siempre deshabilitada | 2 | Corregido | El ingreso con huella funciona en Flutter (`biometric_sign_in_use_case.dart`) y en la aplicación nativa (8eb4ad0). |
| 5 | La barra inferior del colaborador no es igual en las dos apps | 2 | Corregido | La app Flutter usa ahora Inicio, Solicitudes, Asistencia, Boletas y Más, igual que la nativa (`top_level_destination.dart`). |
| 6 | El personal de RR. HH. marca su propia asistencia desde "Más" | 2 | Pendiente | La opción sigue en Más › Mi asistencia; el panel de Recursos Humanos solo agregó la asistencia del equipo del día (a3616cb). |

*Nota.* Elaboración propia.



<div style="page-break-after: always;"></div>

# Conclusiones y recomendaciones

* Durante el desarrollo de Flowboard se logró definir con claridad la problemática que afecta a la gestión de recursos humanos en organizaciones en crecimiento. A partir del análisis del problema y de las entrevistas al personal de Recursos Humanos y a colaboradores generales, se identificaron la dependencia de hojas de cálculo, la falta de visibilidad sobre el estado de las solicitudes, la dificultad para consultar saldos de vacaciones y la necesidad de recurrir al área administrativa para obtener información.

* Estos hallazgos permitieron definir los segmentos objetivo y orientar la solución hacia dos experiencias, una de administración para el personal de Recursos Humanos y otra de autogestión para los colaboradores. Los User Personas, la User Task Matrix y los elementos del proceso Lean UX transformaron los problemas en necesidades y funcionalidades concretas.

* A nivel de diseño de software, el dominio se dividió bajo Domain-Driven Design en siete bounded contexts: IAM, Workspace, Attendance, Request, Benefits, Payroll y Wellbeing (Capítulo II). Con EventStorming, Context Mapping, arquitectura en C4 Model y diagramas de componentes, de clases y de base de datos, cada contexto quedó con responsabilidades definidas. Esto permitió que el equipo avanzara en paralelo en el Sprint 1 porque los contratos entre contextos ya estaban establecidos (sección 4.2.1.9).

* En el Capítulo III el diseño de interfaz se concretó en un sistema de diseño sobre Material Design 3 y en 83 pantallas de la aplicación móvil (sección 3.1.4). Estas pasaron de wireframes a mock-ups y a un prototipo navegable en Figma conectado según seis user flows. El Landing Page también se diseñó, con su wireframe y su mock-up en versión de escritorio y móvil (sección 3.1.3).

* En el Sprint 1 el diseño pasó a una implementación funcional y desplegada. El RESTful API tiene 101 endpoints documentados con Swagger UI (Tabla 12) y se ejecuta en Render con la base de datos MySQL en Aiven, el Landing Page se publicó en GitHub Pages y la aplicación nativa Android implementa seis de los siete bounded contexts sobre el API desplegado (secciones 4.2.1.7 y 4.2.1.8). El equipo registró 171 commits (Tabla 15) y 81 Unit Tests sobre las reglas de negocio de mayor riesgo, vacaciones, beneficios y umbrales ambientales (Tablas 9 y 10), además de 4 features de Gherkin para las pruebas de aceptación (sección 4.2.1.5).

* Las cuatro entrevistas de validación, dos por segmento, mostraron que los usuarios entienden que Flowboard centraliza la información laboral y permite gestionar trámites desde el celular. También dejaron mejoras para el Landing Page: reducir los textos secundarios y los términos técnicos, subir la sección de módulos y agregar un botón para solicitar una demo (sección 4.3.2). La evaluación heurística de la versión del Sprint 1 encontró cuatro problemas de severidad 1 a 3: la ausencia de inicio de sesión, la baja visibilidad de Beneficios y Bienestar dentro del menú "Más", los mensajes de error de conexión poco orientadores y el uso exclusivo del color en el gráfico del histórico ambiental (sección 4.3.3).

* Como lección del trabajo en equipo del Sprint 1, cada integrante lideró uno o dos bounded contexts en su propia rama, lo que permitió avanzar en paralelo. Aun así, la base de datos compartida en Aiven obligó a coordinar los cambios de esquema y la exigencia de llave primaria se descubrió tarde (sección 4.2.1.9). En el Sprint 2 el equipo atendió esta lección versionando el esquema con Flyway (sección 4.2.2.8).

* En el Sprint 2 se completó el alcance funcional del RESTful API con el bounded context IAM: inicio y cierre de sesión con tokens JWT, cambio obligatorio de la contraseña temporal, restablecimiento de contraseña, cambio de rol y restricción de acceso por rol, además de la paginación, el filtrado y el ordenamiento de los listados de solicitudes y asistencia (secciones 4.2.2.3 y 4.2.2.7). Ambas aplicaciones exigen ahora iniciar sesión y muestran a cada persona solo la información que le corresponde.

* El Sprint 2 llevó la solución a una segunda plataforma con la aplicación cross-platform en Flutter, que implementa IAM, Workspace, Attendance, Request, Benefits y Payroll, además del panel de Recursos Humanos, sobre la misma arquitectura por capas de la aplicación nativa y consumiendo el mismo API desplegado. En la aplicación nativa se completó la vista del colaborador, y la consulta de boletas en Flutter incorporó la verificación de identidad con huella, rostro o el bloqueo del dispositivo. El equipo registró 211 commits en los tres repositorios de software (Tabla 27).

* La revisión de la calificación del TB1 mostró que la evidencia en dispositivo físico y la concordancia con los User Flows son tan importantes como el código. El Sprint 2 atendió las recomendaciones del Sprint 1 de priorizar IAM, la vista del colaborador con la consulta de boletas (US44) y la aplicación en Flutter. La evaluación heurística de la versión del Sprint 2 encontró seis problemas de severidad 2 a 4, entre ellos secciones de la aplicación Flutter que todavía no están integradas, una pantalla de recuperación de acceso sin un contacto real y diferencias de navegación entre ambas aplicaciones (sección 4.3.3).

* Para el Sprint 3 se recomienda implementar Wellbeing y las secciones pendientes de la aplicación Flutter, la notificación de cambio de estado de las solicitudes (US36) y la distribución de ambas aplicaciones a los testers mediante Firebase App Distribution. También se recomienda corregir los problemas de la evaluación heurística del Sprint 2, unificar la barra inferior del colaborador en ambas aplicaciones, agregar Unit Tests para IAM y para la aplicación Flutter, y repetir la validación con usuarios sobre la versión del Sprint 2 en dispositivos físicos.

* En el Sprint 3 la aplicación Flutter completó las secciones que faltaban, el inicio del colaborador, Bienestar y las notificaciones, y ambas aplicaciones quedaron con la misma barra inferior para el colaborador, el ingreso con huella y un diseño más consistente. El equipo registró 69 commits en las dos aplicaciones (Tabla 39). La aplicación Flutter incorporó además su primera suite de pruebas, con 192 Unit Tests de Request, Workspace y Benefits y 108 escenarios de aceptación en Gherkin (Tablas 33 y 34).

* De los seis problemas de la evaluación heurística del Sprint 2, tres quedaron corregidos, uno parcialmente y dos siguen pendientes: el contacto en la pantalla de recuperación de acceso y el acceso directo para que Recursos Humanos marque su asistencia (Tabla 40).

* En relación con el Problem Statement, la solución ya ofrece lo que el equipo planteó como condición de éxito: el colaborador consulta desde su celular su saldo de vacaciones, sus beneficios, sus boletas y el estado de sus solicitudes, y cada solicitud queda registrada con su estado y su responsable. Sin embargo, los criterios medibles, como que el 70% de las consultas se resuelva en autoservicio, que el 60% de los colaboradores instale la aplicación o que las solicitudes se resuelvan en menos de 24 horas, no se pueden medir dentro del ciclo académico, porque requieren que una organización use la plataforma durante varios meses. Aun así, en la validación final los colaboradores valoraron lo directo que es crear una solicitud de vacaciones desde el celular y la analista de Recursos Humanos valoró poder aprobar solicitudes de forma rápida, lo que apoya la idea de que la aplicación puede reducir las consultas y acelerar la resolución de solicitudes. 

* Respecto a los assumptions, la validación con usuarios reales confirmó que ambos segmentos entienden que Flowboard centraliza su información laboral y que valoran consultarla desde el celular, lo que apoya los User Assumptions del colaborador y del analista de Recursos Humanos. El feature assumption F5 se cumplió solo en parte, porque los avisos de cambio de estado se implementaron dentro de la aplicación y no como notificaciones push con Firebase Cloud Messaging. El assumption de que Firebase App Distribution basta para conseguir usuarios de prueba se cumplió, porque la versión final se probó con usuarios fuera del equipo. Las entrevistas finales también dejaron sugerencias para el roadmap: permitir aumentar el tamaño de la letra, recibir notificaciones cuando una solicitud se aprueba o se rechaza, y registrar la asistencia desde la aplicación. 

* Como recomendaciones para el roadmap de los productos de Flowboard, en primer lugar se recomienda implementar las notificaciones push con Firebase Cloud Messaging, para que el aprobador resuelva desde la notificación y se pueda medir el criterio de menos de 24 horas. En segundo lugar, completar la internacionalización en inglés y español en ambas aplicaciones y corregir los dos problemas heurísticos pendientes. Luego, agregar un workflow de integración continua que ejecute `flutter test` en cada Pull Request, y extender las pruebas a los demás bounded contexts, a la aplicación nativa y al RESTful API. Después, realizar un piloto con una organización de 50 a 500 colaboradores para medir los criterios de éxito del proceso Lean UX. Finalmente, publicar las aplicaciones en Google Play y en App Store, firmando la versión de iOS que ya se compila con GitHub Actions.

<div style="page-break-after: always;"></div>

# Video App Validation

El Video App Validation documenta las sesiones de prueba de las aplicaciones con usuarios de los dos segmentos objetivo, personal de Recursos Humanos y colaboradores. En cada sesión el usuario realiza las tareas definidas en la sección 4.3.1 sobre la versión del Sprint 2 y comenta su experiencia; los hallazgos se evalúan con el formato de evaluación según heurísticas de la sección 4.3.3.

**Figura 199:** *Cuadro representativo del Video App Validation*

![Video App Validation](assets/Chapter-4/app-validation-av2.png)

*Nota.* Elaboración propia.

- Archivo: upc-pre-202620-1acc0238-4951-performily-validation-av2.mp4
- URL de OneDrive: https://upcedupe-my.sharepoint.com/:v:/g/personal/u202412270_upc_edu_pe/IQDPcnM8nRyoRoK1Wm8upqf-AWqoJEBb4hrBLkkAjoxgOSI?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=wFLg8d
- Duración: 24:35 min

**Versión final (TB2):**

- Archivo: upc-pre-202620-1acc0238-4951-performily-validation-tb2.mp4
- URL de OneDrive: https://upcedupe-my.sharepoint.com/:v:/g/personal/u202412270_upc_edu_pe/IQBlLyMvEozCSb5_mWjv9cAuAYWaEGxth7Yek9zcckl4iF0?e=sazY5s
- Duración: 13:25 min

<div style="page-break-after: always;"></div>

# Video About-the-Product

El Video About-the-Product está dirigido a los visitantes del Landing Page que quieren conocer el modelo de negocio y las características principales de Flowboard, y a los usuarios de las aplicaciones que quieren saber qué tareas pueden resolver con ellas. Presenta el problema de la gestión de recursos humanos en organizaciones en crecimiento, la propuesta de valor para el personal de Recursos Humanos y para los colaboradores, y un recorrido por las funcionalidades principales de la aplicación.

**Figura 200:** *Cuadro representativo del Video About-the-Product*

![Video About-the-Product](assets/Chapter-4/about-the-product-av2.png)

*Nota.* Elaboración propia.

- Archivo: upc-pre-202620-1acc0238-4951-performily-about-the-product-tb2.mp4
- URL de OneDrive: https://upcedupe-my.sharepoint.com/:v:/g/personal/u202410478_upc_edu_pe/IQAsWAx918PmTL4_6A_n8vvTAWKdSNqABnK9DZqNoMhsGL4?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=mmZUG4
- URL de YouTube: https://youtu.be/ahgtxH866cE
- Duración: 02:19 min

<div style="page-break-after: always;"></div>

# Video About-the-Team

El Video About-the-Team resume el proceso de trabajo del equipo Performily durante el proyecto. Muestra sesiones de trabajo reales del equipo, con narración del proceso, y el testimonio ante cámara de cada integrante sobre las actividades que realizó, los outcomes que alcanzó y las competencias que desarrolló.



**Figura 201:** *Cuadro representativo del Video About-the-Team*

![Video About-the-Team](assets/Chapter-4/about-the-team-av2.png)

*Nota.* Elaboración propia.

- Archivo: upc-pre-202620-1acc0238-4951-performily-about-the-team-av2.mp4
- URL de Microsoft Stream: https://upcedupe-my.sharepoint.com/:v:/g/personal/u202410478_upc_edu_pe/IQDpWmzRoQCVQpoRD7IY4l4_AYqNNqpdQj9mzMJMGf0PNBU?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=YBFRma
- URL de YouTube: https://youtu.be/xWKk9SYIjGg
- Duración: 04:53 min

<div style="page-break-after: always;"></div>

# Glosario

En este glosario se definen los términos técnicos y las siglas que se usan en el informe. Los términos del dominio del negocio se definen en el Ubiquitous Language de la sección 2.3.6.

| Término | Definición |
| :---- | :---- |
| Aggregate | Grupo de entidades y value objects que se modifican juntos y se guardan como una unidad, con una entidad raíz que controla sus reglas. |
| APK | Archivo instalable de una aplicación Android. |
| Bounded Context | Parte del sistema con su propio modelo y lenguaje, como Request o Workspace. |
| BDD (Behavior-Driven Development) | Forma de trabajo en la que el comportamiento esperado se describe con escenarios Given-When-Then antes de implementarlo. |
| C4 Model | Forma de diagramar la arquitectura de software en cuatro niveles: contexto, contenedores, componentes y código. |
| CI (Integración Continua) | Práctica de compilar y probar el código de forma automática cada vez que se sube un cambio. |
| Conventional Commits | Convención para escribir los mensajes de commit con un tipo y un alcance, por ejemplo `feat(request): ...`. |
| Domain-Driven Design (DDD) | Enfoque de diseño que organiza el software alrededor del dominio del negocio y sus reglas. |
| Fake | Implementación de práctica de una interfaz que se usa en las pruebas en lugar del servicio real. |
| Firebase App Distribution | Servicio de Firebase que entrega versiones de prueba de una aplicación a testers sin publicarla en una tienda. |
| Flutter | Framework de Google para desarrollar aplicaciones multiplataforma con el lenguaje Dart. |
| Flyway | Herramienta que versiona los cambios del esquema de la base de datos mediante migraciones. |
| Gherkin | Lenguaje para escribir criterios de aceptación con la estructura Given-When-Then en archivos `.feature`. |
| GitFlow | Modelo de ramas de Git con `main`, `develop` y ramas de feature, release y hotfix. |
| i18n | Abreviatura de internacionalización: preparar un producto para mostrarse en varios idiomas. |
| a11y | Abreviatura de accesibilidad: diseñar para que personas con distintas capacidades puedan usar el producto. |
| IPA | Archivo instalable de una aplicación iOS. |
| JWT (JSON Web Token) | Token firmado que el API entrega al iniciar sesión y que identifica al usuario en cada petición. |
| Jetpack Compose | Kit de Android para construir interfaces nativas con Kotlin. |
| Kotlin | Lenguaje de programación usado para la aplicación nativa de Android. |
| Lean UX | Proceso de diseño que formula assumptions e hipótesis y las valida con usuarios reales. |
| OpenAPI | Especificación estándar para describir los endpoints de un RESTful API. |
| RESTful API | Servicio web que expone recursos mediante URLs y verbos HTTP como GET, POST, PUT y DELETE. |
| Semantic Versioning | Forma de numerar versiones como MAJOR.MINOR.PATCH según el tipo de cambio. |
| Sprint | Iteración de tiempo fijo de Scrum en la que el equipo entrega un incremento del producto. |
| Story Point | Unidad relativa con la que se estima el esfuerzo de una User Story. |
| Swagger UI | Interfaz web que muestra y permite probar la documentación OpenAPI del API. |
| Unit Test | Prueba automatizada que comprueba una clase o un caso de uso de forma aislada. |
| Value Object | Objeto del dominio definido por sus valores y que valida sus propias reglas, como un DNI o un periodo de fechas. |
| Wireframe | Esquema de baja fidelidad que muestra la estructura de una pantalla sin su diseño visual final. |

<div style="page-break-after: always;"></div>

# Bibliografía

Las referencias se organizan en las tres categorías del Anexo G del enunciado del trabajo final.

**Dominio de negocio**

Anggoro, Y., Aminullah, A., Lazuardi, B., Setyorini, E. E. D., & Chin, J. (2026). The role of HRIS (human resource information system) in improving HR management efficiency. *Dinasti International Journal of Management Science, 7*(3), 609–622. https://doi.org/10.38035/dijms.v7i3.6175

Escudero, F. (2025, 7 de enero). *Madurez digital: ¿cuál es el panorama de las empresas en el Perú?* EY Perú. https://www.ey.com/es_pe/insights/revista-execution/disrupcion/madurez-digital

Feriandy. (2025). Analysis of the role of human resource information system (HRIS) in improving work efficiency and effectiveness in modern organizations. *International Journal of Asian Business and Management, 4*(5), 1211–1222. https://doi.org/10.55927/ijabm.v4i5.619

Instituto Nacional de Estadística e Informática. (2025a). *Perú: Estructura empresarial 2024*. INEI.

Instituto Nacional de Estadística e Informática. (2025b). *Estadísticas de las Tecnologías de Información y Comunicación en los Hogares* (Informe Técnico N.° 03, II Trimestre 2025). INEI. https://www.inei.gob.pe/media/MenuRecursivo/boletines/informetecnico_tics_iit25.pdf

Pérez, E. (2024). Transformación digital en la gestión de recursos humanos. *Revista Científica Global Negotium, 7*(1), 27–43. https://doi.org/10.53485/rgn.v7i1.423

Pérez Panduro, S., & Flores, E. (2022). Gestión de recursos humanos en el sector público de América Latina, 2017-2021: revisión sistemática. *Ciencia Latina Revista Científica Multidisciplinar, 6*(2), 3965–4000. https://doi.org/10.37811/cl_rcm.v6i2.2141

Tejada Ramos, A. A. (2025). Análisis sistemático de la gestión del desempeño en las entidades públicas: herramientas de las oficinas de recursos humanos. *Aula Virtual, 6*(13), 1027–1066. https://doi.org/10.5281/zenodo.16933151

**Métodos y técnicas de ingeniería de software**

Conventional Commits. (s. f.). *Conventional Commits 1.0.0*. https://www.conventionalcommits.org/es/v1.0.0/

Cucumber. (s. f.). *Gherkin reference*. https://cucumber.io/docs/gherkin/reference/

Driessen, V. (2010, 5 de enero). *A successful Git branching model*. nvie.com. https://nvie.com/posts/a-successful-git-branching-model/

Hasan, S. S. U., Ghani, A., Daud, A., Akbar, H., & Khan, M. F. (2025). A review on secure authentication mechanisms for mobile security. *Sensors, 25*(3), 700. https://doi.org/10.3390/s25030700

OWASP Foundation. (s. f.). *OWASP Mobile Application Security Verification Standard (MASVS)*. https://mas.owasp.org/MASVS/

Preston-Werner, T. (s. f.). *Semantic Versioning 2.0.0*. https://semver.org/lang/es/

World Wide Web Consortium. (2018, 5 de junio). *Web Content Accessibility Guidelines (WCAG) 2.1*. https://www.w3.org/TR/WCAG21/

**Lenguajes, frameworks y herramientas**

Flutter. (s. f.). *Testing Flutter apps*. https://docs.flutter.dev/testing/overview

Google. (s. f.). *Firebase App Distribution*. https://firebase.google.com/docs/app-distribution

Google. (s. f.). *Material Design 3*. https://m3.material.io/

Jošt, G., & Taneski, V. (2025). State-of-the-art cross-platform mobile application development frameworks: A comparative study of market and developer trends. *Informatics, 12*(2), 45. https://doi.org/10.3390/informatics12020045

<div style="page-break-after: always;"></div>


