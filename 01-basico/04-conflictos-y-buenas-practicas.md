# 04. Conflictos y Buenas Prácticas

## Conflictos de Merge

Un conflicto ocurre cuando Git no puede combinar automáticamente los cambios de dos ramas porque ambas modificaron las mismas líneas de un archivo de forma incompatible (o una eliminó un archivo que la otra editó).

### Cómo resolver un conflicto paso a paso

1. Ejecuta el comando de fusión (`git merge nombre-rama`) y observa el aviso de conflicto.
2. Identifica qué archivos tienen conflictos ejecutando:
   ```bash
   git status
   ```
3. Abre los archivos afectados en tu editor de código.
4. Localiza los marcadores de conflicto que inserta Git:
   ```text
   <<<<<<< HEAD
   Código de tu rama actual
   =======
   Código de la rama que intentas fusionar
   >>>>>>> nombre-rama
   ```
5. Edita el archivo conservando el código definitivo y **elimina las líneas de marcadores** (`<<<<<<<`, `=======`, `>>>>>>>`).
6. Marca el archivo como resuelto añadiéndolo al staging area:
   ```bash
   git add archivo-resuelto.txt
   ```
7. Finaliza la fusión confirmando el commit:
   ```bash
   git commit
   ```

### Cancelar un merge en curso

Si te equivocas o prefieres detener la fusión para volver al estado exacto anterior al intento de merge:

```bash
git merge --abort
```

---

## ¿Qué es `git push -f` y cuándo evitarlo?

`git push -f` (o `--force`) sobrescribe el historial de una rama en el repositorio remoto para que coincida exactamente con tu rama local, ignorando las validaciones de seguridad de Git.

### Riesgos principales

* **Omite verificaciones:** Por defecto, Git exige que tu rama local contenga los commits más recientes del remoto antes de subir cambios. Con `-f` te saltas ese bloqueo.
* **Pérdida de trabajo:** Si otra persona subió commits a esa rama mientras trabajabas, sus cambios serán sobrescritos y eliminados del historial remoto.
* **Desincronización del equipo:** Quienes tengan esa rama clonada sufrirán errores al hacer `git pull` o al ejecutar flujos automáticos (CI/CD).

### Regla de uso seguro

* **Nunca** uses `git push -f` en ramas compartidas como `main`.
* Úsalo únicamente en ramas personales donde solo tú trabajas (por ejemplo, tras corregir el mensaje o contenido de un commit propio antes de fusionar un PR).
* Siempre que necesites forzar un push, utiliza `--force-with-lease` en lugar de `-f`:

```bash
git push --force-with-lease
```

`--force-with-lease` realiza la misma actualización, pero **aborta la operación automáticamente** si detecta que alguien más subió commits nuevos a esa rama remota mientras tú trabajabas.
