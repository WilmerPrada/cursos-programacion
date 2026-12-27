# Lección 02 · Variables y tipos de datos

## Variables

Una variable es un nombre que guarda un valor. Se crea con el signo `=`:

```python
nombre = "Lucía"
edad = 28
altura = 1.65
es_estudiante = True
```

## Tipos básicos

| Tipo | Ejemplo | Para qué sirve |
|---|---|---|
| `str` | `"hola"` | Texto |
| `int` | `42` | Números enteros |
| `float` | `3.14` | Números decimales |
| `bool` | `True` / `False` | Verdadero o falso |

Puedes consultar el tipo con `type()`:

```python
print(type(nombre))  # <class 'str'>
print(type(edad))    # <class 'int'>
```

## Operaciones

```python
precio = 19.99
cantidad = 3
total = precio * cantidad
print(total)  # 59.97

saludo = "Hola, " + nombre
print(saludo)  # Hola, Lucía
```

## Texto con f-strings

La forma moderna de mezclar texto y variables:

```python
print(f"{nombre} tiene {edad} años")
```

## Entrada del usuario

```python
nombre = input("¿Cómo te llamas? ")
edad = int(input("¿Cuántos años tienes? "))
print(f"Hola {nombre}, el año que viene tendrás {edad + 1}")
```

`input()` siempre devuelve texto; por eso convertimos con `int()`.

## Ejercicio

Pide el precio de un producto y la cantidad, y muestra el total a pagar.

<details>
<summary>Ver solución</summary>

```python
precio = float(input("Precio: "))
cantidad = int(input("Cantidad: "))
print(f"Total: {precio * cantidad:.2f} €")
```

</details>

## Resumen

- Las variables guardan valores con `nombre = valor`.
- Tipos básicos: `str`, `int`, `float` y `bool`.
- Las f-strings mezclan texto y variables: `f"Hola {nombre}"`.
- `input()` lee texto; convierte con `int()` o `float()` si necesitas números.

---

© 2026 Wilmer Prada. Todos los derechos reservados.
