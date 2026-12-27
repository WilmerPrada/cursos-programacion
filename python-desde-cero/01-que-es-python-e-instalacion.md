# Lección 01 · Qué es Python e instalación

## ¿Qué es Python?

Python es un lenguaje de programación creado en 1991 por Guido van Rossum. Se usa en desarrollo web, análisis de datos, inteligencia artificial, automatización y educación, porque su sintaxis es clara y se parece al inglés sencillo.

```python
print("Hola, mundo")
```

Esa línea ya es un programa completo: muestra un mensaje en pantalla.

## Instalación paso a paso

1. Entra en [python.org](https://www.python.org/downloads/) y descarga la versión estable más reciente para tu sistema.
2. En Windows, marca la casilla **«Add python.exe to PATH»** antes de instalar.
3. Comprueba la instalación en la terminal:

```bash
python --version
```

Deberías ver algo como `Python 3.13.x`. En macOS y Linux puede que el comando sea `python3`.

## Tu primer programa

1. Crea un archivo llamado `hola.py`.
2. Escribe dentro:

```python
nombre = "Wilmer"
print("Hola,", nombre)
print("Bienvenido a Python")
```

3. Ejecútalo desde la terminal:

```bash
python hola.py
```

Salida:

```text
Hola, Wilmer
Bienvenido a Python
```

## Ejercicio

Crea `presentacion.py` que muestre tu nombre, tu ciudad y qué quieres aprender.

<details>
<summary>Ver solución</summary>

```python
print("Me llamo Ana")
print("Vivo en Madrid")
print("Quiero aprender Python")
```

</details>

## Resumen

- Python es un lenguaje claro y muy usado en web, datos e IA.
- Se instala desde python.org; en Windows marca «Add to PATH».
- Los programas se guardan en archivos `.py` y se ejecutan con `python archivo.py`.
- `print()` muestra mensajes en pantalla.

---

© 2026 Wilmer Prada. Todos los derechos reservados.
