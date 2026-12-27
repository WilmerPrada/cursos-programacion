# Lección 01 · Primeros pasos con Git

## ¿Qué es Git?

Git es un sistema de control de versiones: guarda el historial de cambios de tu proyecto para que puedas volver atrás, comparar versiones y trabajar en equipo. GitHub es la plataforma donde se alojan esos repositorios en internet.

## Instalación y configuración

Descarga Git desde [git-scm.com](https://git-scm.com) y configúralo una sola vez:

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu-correo@example.com"
```

## El ciclo básico

```bash
# 1. Crear el repositorio en tu carpeta
git init

# 2. Ver qué ha cambiado
git status

# 3. Preparar los archivos
git add .

# 4. Guardar una versión con un mensaje claro
git commit -m "Primera versión de mi proyecto"

# 5. Ver el historial
git log --oneline
```

## Subirlo a GitHub

1. Crea un repositorio vacío en GitHub (por ejemplo `mi-proyecto`).
2. Conecta tu carpeta y sube el código:

```bash
git remote add origin https://github.com/tu-usuario/mi-proyecto.git
git branch -M main
git push -u origin main
```

A partir de ahí, cada cambio se sube con `git add .`, `git commit -m "..."` y `git push`.

## Ejercicio

Crea una carpeta `hola-git` con un `README.md` que te presente, haz tu primer commit y súbelo a un repositorio nuevo de GitHub.

<details>
<summary>Ver solución</summary>

```bash
mkdir hola-git
cd hola-git
echo "# Hola, soy Ana" > README.md
git init
git add .
git commit -m "Presentación inicial"
git remote add origin https://github.com/tu-usuario/hola-git.git
git branch -M main
git push -u origin main
```

</details>

## Resumen

- Git guarda el historial; GitHub lo aloja y lo muestra como portafolio.
- El ciclo diario es `git add`, `git commit` y `git push`.
- Mensajes de commit claros: qué cambió y por qué.

---

© 2026 Wilmer Prada. Todos los derechos reservados.
