# Lección 02 · Estilos con CSS y Bootstrap

## CSS propio

CSS controla colores, tamaños y distribución. Crea `estilos.css`:

```css
body {
  font-family: system-ui, sans-serif;
  margin: 0;
  background: #f6f7fb;
  color: #1c2333;
}

h1 {
  color: #2456c8;
}

.tarjeta {
  background: white;
  border-radius: 12px;
  padding: 20px;
  max-width: 560px;
  margin: 24px auto;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.08);
}
```

Y enlázalo en el `<head>` de tu HTML:

```html
<link rel="stylesheet" href="estilos.css">
```

## Bootstrap: diseño profesional rápido

Bootstrap es una librería de CSS con componentes listos (botones, tarjetas, navegación) y diseño responsive. Se carga desde su CDN oficial:

```html
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
```

Ejemplo con clases de Bootstrap:

```html
<div class="container py-5">
  <div class="card shadow-sm">
    <div class="card-body">
      <h1 class="card-title">Curso de Python</h1>
      <p class="card-text">Aprende Python desde cero, paso a paso.</p>
      <a href="#" class="btn btn-primary">Empezar</a>
    </div>
  </div>
</div>
```

Combina Bootstrap con tu CSS propio para que el diseño tenga identidad y no se vea genérico.

## Ejercicio

Crea una tarjeta con tu nombre, una frase sobre ti y un botón «Contactar», usando Bootstrap y un color propio en tu CSS.

<details>
<summary>Ver solución</summary>

```html
<div class="container py-5">
  <div class="card tarjeta">
    <div class="card-body text-center">
      <h2>Ana García</h2>
      <p>Desarrolladora web en formación.</p>
      <a href="mailto:ana@example.com" class="btn btn-primary">Contactar</a>
    </div>
  </div>
</div>
```

</details>

## Resumen

- CSS se escribe en un archivo `.css` y se enlaza con `<link>`.
- Las clases (`.tarjeta`) aplican estilos a elementos concretos.
- Bootstrap aporta componentes responsive; tu CSS propio le da identidad.

---

© 2026 Wilmer Prada. Todos los derechos reservados.
