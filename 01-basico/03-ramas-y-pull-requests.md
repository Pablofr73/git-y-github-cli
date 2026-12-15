# 03. Ramas y Pull Requests

## ¿Qué es una rama (Branch)?

Una rama es una línea independiente de desarrollo. Al crear una rama a partir de `main`, puedes programar nuevas funciones o hacer pruebas de forma aislada sin alterar el código estable. Cuando terminas, integras esos cambios de vuelta a `main`.

![Ejemplo de ramas](./img/ejemplo_rama.svg)

---

## Gestión de ramas en Git

### Listar ramas (`git branch`)

Muestra las ramas locales del repositorio. La rama marcada con un asterisco (`*`) es en la que te encuentras actualmente:

```bash
git branch
```

Opciones adicionales:

* `git branch -a`: muestra tanto ramas locales como referencias remotas.
* `git branch -r`: muestra únicamente referencias de ramas remotas.
* `git branch -v`: muestra el último commit de cada rama.

### Crear y cambiar de rama (`git switch`)

Para crear una nueva rama localmente:

```bash
git branch nombre-rama
```

Para moverte a esa rama y empezar a trabajar en ella:

```bash
git switch nombre-rama
```

Para crear la rama y cambiar a ella en un solo paso:

```bash
git switch -c nombre-rama
```

### Eliminar una rama local

Para borrar una rama local cuyos cambios ya fueron fusionados:

```bash
git branch -d nombre-rama
```

Para forzar el borrado de una rama local aunque tenga cambios sin fusionar:

```bash
git branch -D nombre-rama
```

---

## Ramas remotas en GitHub

### Publicar una rama local

Sube tu rama local a GitHub y la deja vinculada para futuros `git push` o `git pull`:

```bash
git push -u origin nombre-rama
```

* `-u` (o `--set-upstream`): crea un vínculo de rastreo permanente entre tu rama local y la rama creada en GitHub.
* `origin`: alias del repositorio remoto en GitHub hacia donde se envían los datos.

### Eliminar una rama remota

Borra la rama directamente en GitHub para que deje de aparecer en la plataforma:

```bash
git push origin --delete nombre-rama
```

> **Nota:** Este comando **no** elimina tu rama local; únicamente borra la rama en el repositorio remoto.

---

## Fusionar cambios (`git merge` y Pull Requests)

### Fusión local con `git merge`

Integra los cambios de `nombre-rama` dentro de `main` en tu equipo local:

```bash
git switch main
git merge nombre-rama
```

### Pull Requests en GitHub con `gh pr`

Cuando trabajas en equipo o quieres revisar cambios antes de integrarlos en GitHub, se utiliza un **Pull Request (PR)**. Puedes crearlo y fusionarlo desde la terminal con GitHub CLI (asegúrate de haber publicado antes tu rama con `git push -u origin nombre-rama`):

#### 1. Crear un Pull Request

```bash
gh pr create --base main --head nombre-rama
```

* `pr create`: inicia la creación de un nuevo Pull Request.
* `--base main`: rama destino que recibirá los cambios.
* `--head nombre-rama`: rama origen que contiene tus cambios.

#### 2. Fusionar un Pull Request

```bash
gh pr merge nombre-rama --merge
```

* `pr merge`: fusiona el Pull Request aprobado.
* `--merge`: conserva el historial completo creando un commit de fusión (equivalente directo a `git merge`).

Si deseas fusionar el PR y eliminar automáticamente la rama tanto en GitHub como en tu repositorio local:

```bash
gh pr merge nombre-rama --merge --delete-branch
```
