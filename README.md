<p align="center">
  <img src="./github_perfil.jpg" alt="Retrato de Daniel Abellán" width="112" height="112">
</p>

<h1 align="center">Daniel Abellán</h1>

<p align="center"><strong>Desarrollador backend en la Administración pública · PHP, identidad digital y DevOps</strong></p>

<p align="center">
  <a href="#proyectos-destacados">Proyectos</a> · <a href="#contacto">Contacto</a>
</p>

## Sobre mí

Tengo amplia experiencia desarrollando en PHP para la Administración pública, especialmente en autenticación e identidad digital. He desarrollado sistemas de autenticación propios e implementado soluciones de inicio de sesión único (SSO). En DevOps, he montado un servidor Gitea para mi entorno de trabajo.

```yaml
trayectoria:
  - Economía
  - Soporte TIC
  - Desarrollo de software en la Administración pública
formación_actual: Desarrollo de Aplicaciones Multiplataforma (DAM)
áreas_de_trabajo:
  - Desarrollo backend con PHP
  - Autenticación e identidad digital
  - Infraestructura de desarrollo
```

## Tecnologías

| Área | Experiencia y aprendizaje |
| --- | --- |
| Backend e identidad | ![PHP][badge-php] · Autenticación propia, SSO e integración con Cl@ve |
| Bases de datos | SQL y modelado relacional como áreas de formación |
| Infraestructura | ![Gitea][badge-gitea] · Despliegue de un servidor propio de repositorios Git |
| Automatización | Pruebas y compilaciones automatizadas como áreas de aprendizaje |
| Herramientas y desarrollo web | ![Git][badge-git] ![GitHub][badge-github] ![HTML][badge-html] ![CSS][badge-css] |

## Proyectos destacados

### 🔐 Autenticación e integración con Cl@ve

En mi trabajo como desarrollador en la Administración pública he creado sistemas de autenticación propios y he implementado SSO para compartir el inicio de sesión entre aplicaciones. También implementé la integración con la pasarela de identificación electrónica para que las personas usuarias pudieran acreditar su identidad al acceder al servicio. [Pasarela Cl@ve](https://clave.gob.es/clave/funcionalidad)

### 🛠️ Servidor Gitea en mi entorno de trabajo

Monté y configuré un servidor propio de Gitea para alojar repositorios Git y trabajar con ellos en el día a día. [Gitea](https://about.gitea.com/products/gitea/)

<details>
<summary>Proyectos de formación</summary>

- ☕ **Senda Café.** Adapté el diseño a pantallas pequeñas y preparé imágenes que el navegador puede elegir según el tamaño de pantalla. **HTML y CSS.**
- 🪑 **La Buhardilla Mobiliario.** Rediseñé una web de varias páginas y usé una hoja de estilos compartida para mantener la coherencia visual. **HTML y CSS.**

</details>

## Arquitectura e infraestructura

**Identificación electrónica con Cl@ve.** Esquema conceptual del recorrido desde el servicio público hasta la pasarela de identificación.

```mermaid
flowchart LR
    Persona["Persona usuaria"] --> Aplicacion["Aplicación del servicio público"]
    Aplicacion -->|Acceso con Cl@ve| Pasarela["Pasarela de identificación"]

    classDef aplicacion fill:#1E3A5F,stroke:#5B8FC4,color:#FFFFFF
    classDef identidad fill:#FDE8BB,stroke:#9A5D00,color:#382200
    class Aplicacion aplicacion
    class Pasarela identidad
```

**Servidor de desarrollo con Gitea.** Vista general del acceso a los repositorios Git en una instancia autogestionada.

```mermaid
flowchart LR
    Desarrollo["Entorno de desarrollo"] --> Servidor["Servidor Gitea"]
    Servidor --> Repositorios[("Repositorios Git")]

    classDef servicio fill:#115E59,stroke:#38A89D,color:#FFFFFF
    classDef almacenamiento fill:#FDE8BB,stroke:#9A5D00,color:#382200
    class Servidor servicio
    class Repositorios almacenamiento
```

## Principios de ingeniería

- **Seguridad.** Separar la autenticación de los permisos y mantener los secretos fuera del control de versiones.
- **Arquitectura por capas.** Separar la lógica de negocio del acceso a datos y de las integraciones externas.
- **Automatización.** Hacer que las comprobaciones se puedan repetir en local y en integración continua.
- **Mantenibilidad.** Documentar cómo se pone en marcha un servicio y por qué se tomaron las decisiones que condicionan cambios futuros.

## Qué estoy aprendiendo

- 📚 **Formación en DAM.** Profundizo en diseño de APIs, modelado de datos y pruebas automatizadas.
- 🧪 **Laboratorios personales.** Quiero ampliar mi experiencia de infraestructura con entornos reproducibles mediante contenedores y automatización de pruebas.

## Contacto

Me interesa conectar con profesionales del desarrollo backend, la identidad digital y DevOps.

<!-- Añadir la URL de LinkedIn y el correo profesional elegidos para el perfil público. -->

[badge-php]: ./assets/php.svg
[badge-gitea]: ./assets/gitea.svg
[badge-git]: ./assets/git.svg
[badge-github]: ./assets/github.svg
[badge-html]: ./assets/html.svg
[badge-css]: ./assets/css.svg
