# Lección 02 · CRUD completo

CRUD son las cuatro operaciones básicas: **C**rear, **R**eer (read), **U**pdate (actualizar) y **D**elete (borrar).

## Leer datos

```python
import sqlite3

conexion = sqlite3.connect("tienda.db")
conexion.row_factory = sqlite3.Row
cursor = conexion.cursor()

cursor.execute("SELECT id, nombre, precio FROM productos ORDER BY precio")
for fila in cursor.fetchall():
    print(fila["id"], fila["nombre"], fila["precio"])

conexion.close()
```

## Actualizar y borrar

```python
import sqlite3

conexion = sqlite3.connect("tienda.db")
cursor = conexion.cursor()

# Actualizar el precio del producto 1
cursor.execute("UPDATE productos SET precio = ? WHERE id = ?", (19.99, 1))

# Borrar el producto 2
cursor.execute("DELETE FROM productos WHERE id = ?", (2,))

conexion.commit()
conexion.close()
```

## Todo junto con funciones

```python
import sqlite3


def conectar():
    conexion = sqlite3.connect("tienda.db")
    conexion.row_factory = sqlite3.Row
    return conexion


def crear_producto(nombre, precio, stock):
    with conectar() as conexion:
        cursor = conexion.execute(
            "INSERT INTO productos (nombre, precio, stock) VALUES (?, ?, ?)",
            (nombre, precio, stock),
        )
        return cursor.lastrowid


def listar_productos():
    with conectar() as conexion:
        return conexion.execute(
            "SELECT * FROM productos ORDER BY nombre"
        ).fetchall()


def actualizar_precio(id_producto, precio):
    with conectar() as conexion:
        conexion.execute(
            "UPDATE productos SET precio = ? WHERE id = ?",
            (precio, id_producto),
        )


def borrar_producto(id_producto):
    with conectar() as conexion:
        conexion.execute("DELETE FROM productos WHERE id = ?", (id_producto,))


if __name__ == "__main__":
    nuevo = crear_producto("Monitor", 129.99, 5)
    actualizar_precio(nuevo, 119.99)
    for producto in listar_productos():
        print(producto["id"], producto["nombre"], producto["precio"])
    borrar_producto(nuevo)
```

El bloque `with` guarda los cambios automáticamente al terminar sin errores.

## Ejercicio

Añade una función `buscar(nombre)` que devuelva los productos cuyo nombre contenga ese texto (pista: `WHERE nombre LIKE ?` con `f"%{nombre}%"`).

<details>
<summary>Ver solución</summary>

```python
def buscar(nombre):
    with conectar() as conexion:
        return conexion.execute(
            "SELECT * FROM productos WHERE nombre LIKE ?",
            (f"%{nombre}%",),
        ).fetchall()
```

</details>

## Resumen

- `SELECT` lee, `INSERT` crea, `UPDATE` actualiza y `DELETE` borra.
- `row_factory = sqlite3.Row` permite acceder por nombre de columna.
- Encapsula cada operación en una función y usa `with` para guardar cambios.

---

© 2026 Wilmer Prada. Todos los derechos reservados.
