# Lección 03 · Condicionales: tomar decisiones

## La estructura if

```python
edad = 20

if edad >= 18:
    print("Eres mayor de edad")
else:
    print("Eres menor de edad")
```

La sangría (4 espacios) indica qué líneas pertenecen a cada bloque. Es obligatoria en Python.

## Varias opciones con elif

```python
nota = 7.5

if nota >= 9:
    print("Sobresaliente")
elif nota >= 7:
    print("Notable")
elif nota >= 5:
    print("Aprobado")
else:
    print("Suspenso")
```

## Comparaciones y lógica

```python
# Comparaciones: ==  !=  <  >  <=  >=
# Lógica: and (y), or (o), not (no)

usuario = "admin"
clave_correcta = True

if usuario == "admin" and clave_correcta:
    print("Acceso permitido")
else:
    print("Acceso denegado")
```

## Ejercicio

Pide un número y di si es positivo, negativo o cero.

<details>
<summary>Ver solución</summary>

```python
numero = float(input("Escribe un número: "))

if numero > 0:
    print("Positivo")
elif numero < 0:
    print("Negativo")
else:
    print("Es cero")
```

</details>

## Resumen

- `if` / `elif` / `else` ejecutan un bloque según una condición.
- La sangría define los bloques; usa 4 espacios.
- Compara con `==`, `!=`, `<`, `>`, `<=`, `>=` y combina con `and`, `or`, `not`.

---

© 2026 Wilmer Prada. Todos los derechos reservados.
