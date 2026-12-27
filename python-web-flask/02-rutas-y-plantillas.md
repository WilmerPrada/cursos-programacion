# Lección 02 · Rutas y plantillas

## Por qué plantillas

Escribir HTML dentro de Python se vuelve incómodo. Las **plantillas** separan el diseño (archivos HTML) de la lógica (Python), usando el motor Jinja2 que trae Flask.

## Estructura del proyecto

```text
mi-web/
├── app.py
└── templates/
    ├── base.html
    ├── inicio.html
    └── cursos.html
```

## Plantilla base

`templates/base.html`:

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <title>{% block titulo %}Mi web{% endblock %}</title>
</head>
<body>
  <nav>
    <a href="/">Inicio</a> · <a href="/cursos">Cursos</a>
  </nav>
  {% block contenido %}{% endblock %}
</body>
</html>
```

## Plantilla de página

`templates/cursos.html`:

```html
{% extends "base.html" %}
{% block titulo %}Cursos{% endblock %}
{% block contenido %}
<h1>Nuestros cursos</h1>
<ul>
  {% for curso in cursos %}
  <li>{{ curso }}</li>
  {% endfor %}
</ul>
{% endblock %}
```

## La aplicación

`app.py`:

```python
from flask import Flask, render_template

app = Flask(__name__)


@app.route("/")
def inicio():
    return render_template("inicio.html", nombre="Ana")


@app.route("/cursos")
def cursos():
    lista = ["Python desde cero", "Flask", "SQLite"]
    return render_template("cursos.html", cursos=lista)


if __name__ == "__main__":
    app.run(debug=True)
```

## Ejercicio

Crea `templates/inicio.html` que herede de `base.html` y salude usando la variable `nombre`.

<details>
<summary>Ver solución</summary>

```html
{% extends "base.html" %}
{% block contenido %}
<h1>Hola, {{ nombre }}</h1>
<p>Bienvenido a mi web hecha con Flask.</p>
{% endblock %}
```

</details>

## Resumen

- Las plantillas viven en `templates/` y se muestran con `render_template`.
- `{{ variable }}` inserta datos y `{% for %}` repite bloques.
- `{% extends %}` y `{% block %}` evitan repetir el diseño común.

---

© 2026 Wilmer Prada. Todos los derechos reservados.
