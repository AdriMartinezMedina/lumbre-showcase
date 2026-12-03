# Cómo trabajamos con Git (Git Flow)

Esta guía explica cómo se organizan las ramas de el escaparate de LUMBRE, cómo se empieza y se termina una tarea y cómo se publica
un cambio. Es el mismo flujo que en el resto de mis proyectos.

---

## 1. Las ramas

```
master   ●───────────────────────●──────────●──────▶   producción
          \                     / \        /
develop    ●──●────●──────●────●───●──────●────────▶   integración
               \  /        \  /     \    /
feature/…       ●●          ●●       feature/…
```

| Rama | Qué contiene | Reglas |
|---|---|---|
| **`master`** | Lo que está **publicado**. | Nunca se hacen commits directos. Solo recibe `develop` mediante *pull request* |
| **`develop`** | Lo **terminado y revisado** que saldrá en la próxima publicación. Es la rama por defecto en GitHub | Nunca se hacen commits directos. Recibe `feature/*` mediante *pull request* |
| **`feature/<nombre>`** | **Una** funcionalidad, tarea o arreglo no urgente | Sale de `develop` y vuelve a `develop` |

### Protección de `master` y `develop`

En GitHub hay una regla (*Settings → Rules → Rulesets*, «master y develop solo por pull request») que en las dos ramas:

- obliga a entrar por **pull request** (sin aprobaciones obligatorias: trabajo solo, pero el cambio queda revisado y con la CI pasada);
- impide **borrarlas** y los **push forzados**.

Además:

- `develop` es la rama por defecto: las *pull requests* apuntan ahí sin tener que elegirla.
- Las ramas se borran solas al fusionar su *pull request*.
- Se permiten **Squash and merge** (para `feature/*`) y **Create a merge commit** (para `develop` → `master`). *Rebase and merge* está desactivado.

### Nombres de las ramas

En minúsculas, con guiones y sin acentos. Que se entienda qué es sin abrirla.

| Tipo de trabajo | Prefijo | Ejemplos |
|---|---|---|
| Funcionalidad, tarea o arreglo que puede esperar | `feature/` | `feature/filtro-por-fecha`, `feature/arreglo-zona-horaria`, `feature/docs-despliegue` |

---

## 2. Día a día: una funcionalidad

### Empezar

```bash
git switch develop
git pull
git switch -c feature/nombre-de-la-tarea
```

### Mientras trabajas

Commits pequeños y frecuentes:

```bash
git add -A
git commit -m "Añade el filtro por fecha"
git push -u origin feature/nombre-de-la-tarea   # la primera vez; luego basta con: git push
```

### Terminar

1. Revisa que los enlaces e imágenes de los documentos funcionan.
2. Abre una *pull request* hacia `develop`:
   ```bash
   gh pr create --base develop --fill
   ```
3. Revisa los cambios en GitHub y fusiónala con **Squash and merge** (deja un único commit limpio en `develop`).
4. Vuelve a `develop` y actualízala: `git switch develop && git pull`.

---

## 3. Publicar

Cuando lo que hay en `develop` está listo para verse:

```bash
gh pr create --base master --head develop --title "Publica la documentación" --fill
```

Fusiónala con **Create a merge commit**.

---

## 4. Qué se despliega y dónde

| Rama | Resultado |
|---|---|
| `master` | Lo que se ve en GitHub: la documentación publicada del juego |
| `develop`, `feature/*` | Cambios de documentación en preparación |
