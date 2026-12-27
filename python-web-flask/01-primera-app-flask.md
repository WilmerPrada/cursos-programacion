# Lección 01 · Tu primera aplicación Flask

## ¿Qué es Flask?

Flask es un framework ligero para crear aplicaciones web con Python. Tú defines **rutas** (direcciones como `/` o `/hola`) y Flask responde con páginas HTML.

## Instalación

```bash
pip install flask
```

## La aplicación mínima

Crea `app.py`:

```python
from flask import Flask

app = Flask(__name__)


@app.route("/")
def inicio():
    return "<h1>Hola desde Flask</h1><p>Mi primera web con Python.</p>"


@app.route("/saludo/<nombre>")
def saludo(nombre):
    return f"<h1>Hola, {nombre}</h1>"


if __name__ == "__main__":
    app.run(debug=True)
```

Ejecútala:

```bash
python app.py
```

Abre en el navegador `http://127.0.0.1:5000/` y prueba también `http://127.0.0.1:5000/saludo/Ana`.

## Cómo funciona

- `@app.route("/")` conecta una dirección con la función de debajo.
- `<nombre>` en la ruta captura ese trozo de la dirección y lo pasa como parámetro.
- `debug=True` recarga la aplicación al guardar cambios (solo en desarrollo).

## Ejercicio

Añade una ruta `/acerca-de` que muestre tu nombre y qué estás aprendiendo.

<details>
<summary>Ver solución</summary>

```python
@app.route("/acerca-de")
def acerca_de():
    return "<h1>Sobre mí</h1><p>Soy Ana y estoy aprendiendo Flask.</p>"
```

</details>

## Resumen

- Flask se instala con `pip install flask`.
- Cada ruta es una función decorada con `@app.route(...)`.
- La aplicación se ejecuta con `python app.py` y se visita en `127.0.0.1:5000`.

---

© 2026 Wilmer Prada. Todos los derechos reservados.
