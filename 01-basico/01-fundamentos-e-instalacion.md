# 01. Fundamentos e Instalación

## ¿Qué es Git?

**Git** es un sistema de control de versiones distribuido (DVCS). Permite llevar un historial de los cambios de un proyecto, comparar versiones, recuperar estados anteriores y trabajar en diferentes ramas sin perder el historial.

## ¿Qué es GitHub?

**GitHub** es una plataforma en la nube basada en Git para alojar y colaborar en proyectos de software. Reúne los repositorios junto con herramientas de planeación, revisión de código y automatización en todas las fases del ciclo de vida de desarrollo de software (SDLC).

### Relación entre Git y GitHub

* **Git** es la herramienta local que realiza el seguimiento de los cambios en tus archivos, registra el historial y permite combinar tu trabajo con el de otras personas de forma segura.
* **GitHub** aloja esos proyectos de Git en la nube (repositorios remotos) y añade funciones colaborativas como Pull Requests, Issues y control de accesos.

---

## Glosario

| Concepto | Significado |
| :--- | :--- |
| **Repositorio** | Proyecto cuyo historial de versiones está gestionado por Git. |
| **Commit** | Registro (punto de guardado) de un conjunto de cambios en el historial. |
| **Branch (rama)** | Línea independiente de desarrollo dentro de un repositorio. |
| **Working directory** | Directorio de trabajo con los archivos actuales que estás editando. |
| **Staging area** | Área intermedia donde preparas los cambios que entrarán en el próximo commit. |
| **HEAD** | Referencia al commit o rama actual en la que te encuentras trabajando. |
| **Remote** | Repositorio alojado en otro lugar (por ejemplo, en GitHub). |
| **Origin** | Nombre convencional por defecto del repositorio remoto principal. |
| **Merge** | Integración de los cambios de una rama dentro de otra. |

---

## Instalar y configurar Git

### Verificar o instalar Git

Abre una terminal y comprueba si ya lo tienes instalado:

```bash
git --version
```

Si no está instalado, en Debian o distribuciones basadas en Debian (como Ubuntu) ejecuta:

```bash
sudo apt update
sudo apt install git
```

### Configurar tu identidad

Sirve para etiquetar cada commit con el nombre y correo del autor que realizó el cambio:

```bash
git config --global user.name "Tu_Usuario"
git config --global user.email "tu_correo@ejemplo.com"
```

> **Nota:** La bandera `--global` aplica la configuración a todos los repositorios de tu usuario en el equipo.

Existen tres niveles de configuración en Git:

* `--system`: configuración para todos los usuarios del sistema.
* `--global`: configuración para el usuario actual.
* `--local`: configuración específica únicamente para el repositorio actual.

Comandos útiles para revisar tu configuración:

* `git config --list`: muestra toda la configuración activa.
* `git config user.name`: consulta el nombre configurado.
* `git config user.email`: consulta el correo configurado.

---

## Instalar y autenticar GitHub CLI (`gh`)

**GitHub CLI** es la herramienta oficial de línea de comandos para gestionar tu cuenta, repositorios y Pull Requests de GitHub directamente desde la terminal.

### Verificar o instalar `gh`

Comprueba si está instalado:

```bash
gh --version
```

Para instalarlo en Debian o distribuciones derivadas:

```bash
sudo apt update
sudo apt install gh
```

### Iniciar sesión en GitHub

Ejecuta el asistente de autenticación:

```bash
gh auth login
```

Para comenzar, selecciona estas opciones en el menú interactivo:

1. **GitHub.com**
2. **HTTPS**
3. **Yes (`Y`)** cuando pregunte si deseas autenticar Git con tus credenciales de GitHub CLI.
4. **Login with a web browser**
5. Copia el código de un solo uso que aparece en la terminal.
6. Presiona **Enter** para abrir el navegador.
7. Inicia sesión en tu cuenta y autoriza a GitHub CLI.

> **Nota:** HTTPS y SSH son dos protocolos distintos para autenticar Git con GitHub. HTTPS es la opción más directa para empezar; más adelante puedes configurar llaves SSH.

### Verificar y gestionar sesiones

Para comprobar que la autenticación funciona correctamente:

```bash
gh auth status
```

Otros comandos útiles de sesión:

* `gh auth logout`: cierra la sesión activa.
* `gh auth switch`: cambia entre distintas cuentas autenticadas.
* `gh auth refresh`: actualiza permisos o credenciales.
