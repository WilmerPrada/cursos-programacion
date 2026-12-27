# Lección 01 · Crear la base de datos y las tablas

## ¿Qué es SQLite?

SQLite guarda toda la base de datos en un solo archivo (por ejemplo `tienda.db`). Python lo trae incluido en el módulo `sqlite3`, sin instalar nada.

## Crear la base de datos y una tabla

```python
import sqlite3

conexion = sqlite3.connect("tienda.db")
cursor = conexion.cursor()

cursor.execute("""
    CREATE TABLE IF NOT EXISTS productos (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        nombre TEXT NOT NULL,
        precio REAL NOT NULL,
        stock INTEGER DEFAULT 0
    )
""")

conexion.commit()
conexion.close()
print("Base de datos creada")
```

## Insertar datos con seguridad

Usa siempre `?` como marcador y pasa los valores aparte. Así evitas errores y ataques de inyección SQL:

```python
import sqlite3

conexion = sqlite3.connect("tienda.db")
cursor = conexion.cursor()

cursor.execute(
    "INSERT INTO productos (nombre, precio, stock) VALUES (?, ?, ?)",
    ("Teclado", 24.99, 15),
)
cursor.execute(
    "INSERT INTO productos (nombre, precio, stock) VALUES (?, ?, ?)",
    ("Ratón", 12.50, 30),
)

conexion.commit()
conexion.close()
```

## Ejercicio

Crea una tabla `alumnos` con `id`, `nombre` y `nota`, e inserta dos alumnos.

<details>
<summary>Ver solución</summary>

```python
import sqlite3

conexion = sqlite3.connect("escuela.db")
cursor = conexion.cursor()
cursor.execute("""
    CREATE TABLE IF NOT EXISTS alumnos (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        nombre TEXT NOT NULL,
        nota REAL
    )
""")
cursor.execute("INSERT INTO alumnos (nombre, nota) VALUES (?, ?)", ("Ana", 8.5))
cursor.execute("INSERT INTO alumnos (nombre, nota) VALUES (?, ?)", ("Luis", 6.0))
conexion.commit()
conexion.close()
```

</details>

## Resumen

- `sqlite3.connect("archivo.db")` crea o abre la base de datos.
- `CREATE TABLE` define columnas y tipos.
- Inserta con marcadores `?`, nunca pegando texto en la consulta.
- `commit()` guarda los cambios y `close()` cierra la conexión.

---

© 2026 Wilmer Prada. Todos los derechos reservados.
