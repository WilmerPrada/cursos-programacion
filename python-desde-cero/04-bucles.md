# Lección 04 · Bucles: repetir tareas

## Bucle for

Repite una acción para cada elemento de una secuencia:

```python
frutas = ["manzana", "plátano", "naranja"]

for fruta in frutas:
    print(f"Me gusta la {fruta}")
```

Con `range()` repites un número de veces:

```python
for numero in range(1, 6):
    print(numero)  # 1, 2, 3, 4, 5
```

## Bucle while

Repite mientras una condición sea verdadera:

```python
contador = 0

while contador < 3:
    print("Vuelta", contador)
    contador += 1
```

Cuidado: si la condición nunca se vuelve falsa, el bucle no termina nunca.

## break y continue

```python
for numero in range(10):
    if numero == 5:
        break       # sale del bucle
    if numero % 2 == 0:
        continue    # salta a la siguiente vuelta
    print(numero)   # 1, 3
```

## Ejercicio

Muestra la tabla de multiplicar del 7 (del 1 al 10).

<details>
<summary>Ver solución</summary>

```python
for numero in range(1, 11):
    print(f"7 x {numero} = {7 * numero}")
```

</details>

## Resumen

- `for` recorre secuencias y `range()` genera números.
- `while` repite mientras la condición sea verdadera.
- `break` sale del bucle y `continue` salta una vuelta.

---

© 2026 Wilmer Prada. Todos los derechos reservados.
