# Lección 05 · Funciones: organizar tu código

## Definir una función

Una función agrupa instrucciones con un nombre para reutilizarlas:

```python
def saludar(nombre):
    return f"Hola, {nombre}"

mensaje = saludar("Carmen")
print(mensaje)  # Hola, Carmen
```

- `def` define la función.
- `nombre` es un **parámetro**: el dato que recibe.
- `return` devuelve el resultado.

## Varios parámetros y valores por defecto

```python
def precio_final(precio, descuento=0):
    return precio * (1 - descuento / 100)

print(precio_final(100))       # 100.0
print(precio_final(100, 20))   # 80.0
```

## Funciones que trabajan juntas

```python
def es_par(numero):
    return numero % 2 == 0

def describir(numero):
    if es_par(numero):
        return f"{numero} es par"
    return f"{numero} es impar"

print(describir(7))   # 7 es impar
print(describir(12))  # 12 es par
```

## Ejercicio

Crea una función `area_rectangulo(base, altura)` que devuelva el área, y úsala con dos rectángulos distintos.

<details>
<summary>Ver solución</summary>

```python
def area_rectangulo(base, altura):
    return base * altura

print(area_rectangulo(5, 3))   # 15
print(area_rectangulo(10, 2))  # 20
```

</details>

## Resumen

- Las funciones se definen con `def` y devuelven valores con `return`.
- Los parámetros permiten reutilizar la misma función con datos distintos.
- Un parámetro con valor por defecto (`descuento=0`) es opcional al llamar.

---

© 2026 Wilmer Prada. Todos los derechos reservados.
