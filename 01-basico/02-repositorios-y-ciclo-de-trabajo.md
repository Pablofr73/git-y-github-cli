# 02. Repositorios y Ciclo de Trabajo

## Crear y publicar un repositorio

### 1. Inicializar un repositorio local

Ubícate en la carpeta de tu proyecto (puedes verificar tu ruta actual con `pwd`) e inicializa Git:

```bash
git init
```

Para inicializarlo estableciendo directamente `main` como rama principal (recomendado):

```bash
git init -b main
```

* `init`: inicializa el repositorio vacío en el directorio actual.
* `-b main`: define `main` como el nombre de la rama inicial.

### 2. Preparar archivos (`git add`)

Antes de guardar cambios en el historial, debes pasar los archivos nuevos, modificados o eliminados al **staging area**:

* `git add archivo.txt`: prepara únicamente el archivo especificado.
* `git add .`: prepara todos los cambios dentro de la carpeta actual y sus subcarpetas.
* `git add -A`: prepara todos los cambios de todo el repositorio, sin importar en qué subcarpeta estés ubicado.
* `git add -u`: prepara solo archivos ya rastreados que fueron modificados o eliminados, ignorando los archivos nuevos.

### 3. Crear un punto de guardado (`git commit`)

Toma los archivos preparados en el staging area y los registra en el historial de la rama actual bajo un identificador único (**hash**):

```bash
git commit -m "Inicio del proyecto"
```

> **Importante:** Si no tienes archivos preparados con `git add`, Git no creará el commit y te avisará que no hay cambios añadidos. Además, el commit vive únicamente en tu equipo local hasta que lo subas al remoto.

### 4. Publicar el repositorio en GitHub con `gh`

Con al menos un commit creado localmente, puedes crear el repositorio en GitHub y subir tu proyecto en un solo comando:

```bash
gh repo create nombre-repositorio --public --source=. --remote=origin --push
```

Si deseas que el repositorio sea privado, cambia `--public` por `--private`:

```bash
gh repo create nombre-repositorio --private --source=. --remote=origin --push
```

| Elemento | Función |
| :--- | :--- |
| `gh repo create` | Crea un nuevo repositorio en tu cuenta de GitHub. |
| `nombre-repositorio` | Nombre que tendrá el repositorio en GitHub. |
| `--public` | Crea el repositorio de acceso público. |
| `--private` | Crea el repositorio de acceso privado. |
| `--source=.` | Toma el directorio local actual como origen. |
| `--remote=origin` | Vincula el repositorio remoto bajo el alias `origin`. |
| `--push` | Sube tus commits locales inmediatamente después de crearlo. |

> **Nota:** El repositorio local y el remoto son independientes hasta que los vinculas. Usar `--source` y `--remote` automatiza esa conexión.

---

## Clonar un repositorio existente

Clonar descarga una copia completa de un repositorio (público o privado al que tengas acceso) junto con todo su historial de versiones.

Con **Git** (usando la URL completa):

```bash
git clone [https://github.com/usuario/repositorio.git](https://github.com/usuario/repositorio.git)
```

Con **GitHub CLI** (usando el formato corto):

```bash
gh repo clone usuario/repositorio
```

* **`git clone`**: funciona con cualquier servidor Git (GitHub, GitLab, Bitbucket, servidores propios).
* **`gh repo clone`**: está optimizado para GitHub y permite usar directamente `usuario/repositorio`.

---

## Inspeccionar el ciclo de trabajo

### Ver el estado actual (`git status`)

Muestra en qué rama te encuentras, qué archivos fueron modificados o creados y cuáles ya están listos en el staging area:

```bash
git status
```

### Comparar cambios (`git diff`)

Muestra línea por línea las diferencias en el contenido de los archivos:

```bash
git diff
```

Variantes principales:

* `git diff archivo.txt`: muestra cambios no preparados de un archivo específico.
* `git diff --staged`: muestra los cambios que ya añadiste con `git add` y están listos para el commit.
* `git diff HEAD`: muestra todos los cambios (preparados y sin preparar) respecto al último commit.

Interpretación de salida:

* `+`: líneas agregadas.
* `-`: líneas eliminadas.

### Consultar el historial (`git log`)

Muestra el historial de commits de la rama actual:

```bash
git log
```

Opciones útiles para visualizar mejor el historial:

* `--oneline`: resume cada commit en una sola línea (hash corto y mensaje).
* `--graph`: dibuja un gráfico ASCII de las ramas y fusiones.
* `--all`: incluye commits de todas las ramas.
* `--decorate`: muestra los nombres de ramas y etiquetas junto a cada commit.

### Ver el detalle de un commit (`git show`)

Muestra el autor, fecha, mensaje y cambios exactos introducidos en el último commit:

```bash
git show
```

Para inspeccionar un commit en específico usando su identificador:

```bash
git show HASH_DEL_COMMIT
```

---

## Sincronizar cambios con GitHub

### Subir commits (`git push`)

Envía tus commits locales hacia la rama remota configurada:

```bash
git push
```

### Descargar referencias sin fusionar (`git fetch`)

Descarga los commits y referencias nuevas desde GitHub para actualizar tu información local, pero **sin modificar los archivos de tu rama de trabajo**:

```bash
git fetch --all --prune
```

Ejemplo práctico de `--prune`:

1. Alguien elimina la rama `feature-inventario` directamente en GitHub.
2. Tu repositorio local aún conserva la referencia `origin/feature-inventario`.
3. Ejecutas `git fetch --all --prune`.
4. Git actualiza los datos remotos y limpia esa referencia obsoleta de tu entorno local.

### Descargar e integrar cambios (`git pull`)

Descarga los cambios del repositorio remoto y los fusiona automáticamente en tu rama actual (equivale a ejecutar `git fetch` seguido de `git merge`):

```bash
git pull
```
