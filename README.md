<h1 align="center">Daniel Abellán</h1>

<p align="center"><strong>Desarrollador backend en la Administración pública · PHP, identidad digital y DevOps</strong></p>

<p align="center">
  <img src="./assets/tecnologias.svg" alt="PHP, Python, PowerShell, JavaScript, HTML, CSS, Git, GitHub, Docker, Linux y Debian" width="554">
</p>

<p align="center">
  <a href="https://daniabe98.github.io/">Portfolio</a> · <a href="https://daniabe98.github.io/cv/">Mi CV</a> · <a href="#proyectos-destacados">Proyectos</a> · <a href="#contacto">Contacto</a>
</p>

## Sobre mí

Tengo amplia experiencia desarrollando en PHP para la Administración pública, especialmente en autenticación e identidad digital. También he implantado el control de versiones y la integración y el despliegue continuos (CI/CD) en mi departamento.

```yaml
trayectoria:
  - Graduado en Economía
  - Soporte TIC
  - Desarrollo de software en la Administración pública
formación_actual: Desarrollo de Aplicaciones Web (DAW)
áreas_de_trabajo:
  - Desarrollo backend con PHP
  - Autenticación e identidad digital
  - Infraestructura para CI/CD y despliegues en producción
  - Automatización de la puesta a punto de equipos
aficiones:
  - Finanzas
  - Deporte
  - Lectura
```

## Tecnologías

| Tecnología | Cómo la utilizo |
| --- | --- |
| ![Python][badge-python] | Fue mi primer lenguaje. Aprendí a programar con proyectos personales y durante DAW incorporé **pandas** y **NumPy** para el análisis de datos. |
| ![PHP][badge-php] | Desarrollo backend en la Administración pública. Autenticación propia, SSO e integración con Cl@ve. |
| ![PowerShell][badge-powershell] | Administración de equipos y automatización de su configuración inicial con JANUS. |
| ![MySQL][badge-mysql] | Experiencia con SQL y bases de datos relacionales en MySQL. |
| ![Docker y Debian][badge-docker] | Despliegue de aplicaciones en contenedores y administración de una VPS con Debian. |
| ![Gitea][badge-gitea] | Control de versiones con Git y GitHub. En el trabajo, monté Gitea y configuré un flujo de CI/CD con pruebas de integración. |
| ![JavaScript][badge-javascript] | Desarrollo de interfaces web con JavaScript, HTML y CSS. |

## Proyectos destacados

### 🔐 Autenticación e integración con Cl@ve

En la Administración pública he desarrollado sistemas de autenticación propios e implementado soluciones de inicio de sesión único (SSO) para compartir el acceso entre aplicaciones. También integré la pasarela de identificación electrónica Cl@ve para que las personas usuarias pudieran identificarse al acceder a un servicio público. [Pasarela Cl@ve](https://clave.gob.es/clave/funcionalidad)

### 🛠️ Gitea y CI/CD en la Administración pública

Introduje el control de versiones en un departamento que todavía no lo utilizaba. Monté y configuré el servidor Gitea e implementé el pipeline de integración y despliegue continuos, incluidas las pruebas de integración. Los cambios en la rama `main` ponen en marcha el flujo, que ejecuta las pruebas y automatiza el despliegue a producción. [Gitea](https://about.gitea.com/products/gitea/)

### 💻 JANUS · Puesta a punto de equipos con PowerShell

Creé JANUS para automatizar la preparación inicial de ordenadores en el equipo de IT. El script agrupa en funciones de PowerShell la instalación de programas y la aplicación de las configuraciones necesarias. Así, el personal de IT puede preparar nuevos equipos sin repetir cada paso a mano.

### 🚀 Despliegue de una aplicación en una VPS

Desarrollé una aplicación junto con mi socio y me encargué de toda la infraestructura de su despliegue. Preparé una VPS con Debian, configuré el acceso por SSH y desplegué la aplicación con contenedores, un proxy inverso, una base de datos y copias de seguridad. También creé una página interna para consultar el estado del servidor.

<details>
<summary>Proyectos de formación</summary>

- ☕ **Senda Café.** Adapté el diseño a pantallas pequeñas y preparé imágenes que el navegador puede elegir según el tamaño de pantalla. **HTML y CSS.**
- 🪑 **La Buhardilla Mobiliario.** Rediseñé una web de varias páginas y usé una hoja de estilos compartida para mantener la coherencia visual. **HTML y CSS.**

</details>

## Arquitectura e infraestructura

**Integración con Cl@ve.** Recorrido desde el servicio público hasta la pasarela de identificación.

```mermaid
flowchart LR
    Persona["Persona usuaria"] --> Aplicacion["Aplicación del servicio público"]
    Aplicacion -->|Acceso con Cl@ve| Pasarela["Pasarela de identificación"]

    classDef aplicacion fill:#1E3A5F,stroke:#5B8FC4,color:#FFFFFF
    classDef identidad fill:#FDE8BB,stroke:#9A5D00,color:#382200
    class Aplicacion aplicacion
    class Pasarela identidad
```

**CI/CD en Gitea.** El flujo incluye pruebas de integración y despliegue a producción.

```mermaid
flowchart LR
    Cambios["Cambios en main"] --> Canalizacion["Pipeline de CI/CD en Gitea"]
    Canalizacion --> Pruebas["Pruebas de integración"]
    Canalizacion --> Produccion["Despliegue a producción"]

    classDef servicio fill:#115E59,stroke:#38A89D,color:#FFFFFF
    classDef destino fill:#FDE8BB,stroke:#9A5D00,color:#382200
    class Canalizacion,Pruebas servicio
    class Produccion destino
```

**Despliegue en la VPS.** Vista general del tráfico web y los servicios desplegados.

```mermaid
flowchart LR
    Trafico["Tráfico web"] --> Proxy["Proxy inverso"]
    Proxy --> Aplicacion["Aplicación en contenedores"]
    Aplicacion --> Base[("Base de datos")]
    Base --> Copias["Copias de seguridad"]

    classDef servicio fill:#115E59,stroke:#38A89D,color:#FFFFFF
    classDef almacenamiento fill:#FDE8BB,stroke:#9A5D00,color:#382200
    class Proxy,Aplicacion servicio
    class Base,Copias almacenamiento
```

## Principios de ingeniería

- **Seguridad.** Separar la autenticación de los permisos y mantener los secretos fuera del control de versiones.
- **Arquitectura por capas.** Separar la lógica de negocio del acceso a datos y de las integraciones externas.
- **Automatización.** Hacer que las comprobaciones se puedan repetir en local y en integración continua.
- **Mantenibilidad.** Documentar cómo se pone en marcha un servicio y por qué se tomaron las decisiones que condicionan cambios futuros.

## 🤖 IA y desarrollo agéntico

Estoy desarrollando proyectos con flujos de trabajo de agentes de IA y probando cómo coordinar equipos de agentes para repartir tareas de implementación y revisión. Uso {ai} Engineering como framework de desarrollo agéntico. Asisto con frecuencia a los encuentros de Arcasiles Community para seguir aprendiendo y conocer cómo otras personas aplican estas herramientas. [{ai} Engineering](https://github.com/arcasilesgroup/ai-engineering) · [Arcasiles Community](https://arcasiles.com/es/community)

## Qué estoy aprendiendo

📚 En DAW sigo profundizando en el diseño de APIs, el modelado de datos y las pruebas automatizadas.

## Contacto

abellancid@gmail.com

[✉️ Correo](mailto:abellancid@gmail.com) · [💼 LinkedIn](https://www.linkedin.com/in/daniel-abell%C3%A1n-cid-b67a1314b/)

[badge-python]: ./assets/python.svg
[badge-php]: ./assets/php.svg
[badge-powershell]: ./assets/powershell.svg
[badge-mysql]: ./assets/mysql.svg
[badge-docker]: ./assets/docker.svg
[badge-gitea]: ./assets/gitea.svg
[badge-javascript]: ./assets/javascript.svg
