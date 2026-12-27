# Lección 01 · Tu primera página web

## Qué es HTML

HTML describe la **estructura** de una página con etiquetas: títulos, párrafos, enlaces, imágenes y listas.

## La estructura mínima

Crea `index.html`:

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Mi primera página</title>
</head>
<body>
  <h1>Hola, soy Ana</h1>
  <p>Estoy aprendiendo a crear páginas web.</p>

  <h2>Mis intereses</h2>
  <ul>
    <li>Programación</li>
    <li>Diseño</li>
    <li>Música</li>
  </ul>

  <p>Visita mi <a href="https://github.com">GitHub</a>.</p>
</body>
</html>
```

Ábrelo con doble clic en tu navegador y verás tu página.

## Etiquetas esenciales

| Etiqueta | Para qué sirve |
|---|---|
| `<h1>` a `<h6>` | Títulos, del más importante al menos |
| `<p>` | Párrafos |
| `<a href="...">` | Enlaces |
| `<img src="..." alt="...">` | Imágenes |
| `<ul>` / `<ol>` / `<li>` | Listas |
| `<div>` / `<section>` | Agrupar contenido |

## Ejercicio

Añade una sección «Sobre mí» con un título `<h2>`, dos párrafos y una lista de tres habilidades.

<details>
<summary>Ver solución</summary>

```html
<h2>Sobre mí</h2>
<p>Soy estudiante de programación en Madrid.</p>
<p>Me gusta construir cosas para la web.</p>
<ul>
  <li>HTML</li>
  <li>CSS</li>
  <li>Python</li>
</ul>
```

</details>

## Resumen

- HTML estructura el contenido con etiquetas.
- Toda página lleva `<!DOCTYPE html>`, `<head>` y `<body>`.
- `lang="es"` y el `meta viewport` ayudan a accesibilidad y móviles.

---

© 2026 Wilmer Prada. Todos los derechos reservados.
