# Lección 02 · Contraseñas seguras y autenticación en dos pasos

## Objetivo

Aprender a crear contraseñas que resistan ataques, gestionarlas sin memorizarlas todas y activar la autenticación en dos pasos (2FA) en tus cuentas importantes.

## 1. Por qué fallan las contraseñas

Los atacantes prueban millones de combinaciones por segundo y usan listas de contraseñas filtradas de otros servicios. Los dos errores más peligrosos son:

- **Contraseñas cortas o predecibles**: `123456`, tu fecha de nacimiento, el nombre de tu mascota.
- **Reutilizar la misma contraseña** en varios sitios: si una web sufre una filtración, probarán esa contraseña en tu correo, tu banco y tus redes sociales. Esto se llama *credential stuffing*.

## 2. Cómo es una contraseña segura

- **Larga**: mínimo 12-14 caracteres. La longitud importa más que los símbolos raros.
- **Única** para cada cuenta.
- **Impredecible**: nada de datos personales.

Un truco fácil es la **frase de contraseña**: une 4 o 5 palabras sin relación y añade números y un símbolo.

Ejemplo de estructura (no uses este ejemplo tal cual):

```text
gato-montana-rio-42-luna!
```

Es larga, fácil de recordar para ti y muy difícil de adivinar para una máquina.

## 3. Gestores de contraseñas

No puedes memorizar 50 contraseñas únicas, y no hace falta: un **gestor de contraseñas** las guarda cifradas y solo memorizas una contraseña maestra, que debe ser la más fuerte de todas.

Opciones conocidas: Bitwarden (gratuito y de código abierto), 1Password, o el gestor integrado de tu navegador o móvil. Activa también el desbloqueo con huella o rostro si tu dispositivo lo permite.

## 4. Autenticación en dos pasos (2FA)

La autenticación en dos pasos pide, además de la contraseña, una segunda prueba de que eres tú:

1. Algo que **sabes**: tu contraseña.
2. Algo que **tienes**: tu móvil (una app de códigos, una notificación o una llave física).

Así, aunque te roben la contraseña, no podrán entrar sin tu móvil.

Métodos, de más a menos recomendable:

- **App de autenticación** (Google Authenticator, Microsoft Authenticator, Authy): genera códigos de 6 dígitos que cambian cada 30 segundos.
- **Notificación en el móvil**: apruebas el acceso desde la app oficial.
- **SMS**: mejor que nada, pero es el método más débil; úsalo solo si no hay otra opción.

Activa el 2FA empezando por lo más importante: **correo principal, banco, redes sociales y gestor de contraseñas**. Guarda los códigos de recuperación que te den en un lugar seguro, fuera del móvil (por ejemplo, impresos en casa).

## 5. Ejemplo práctico: comprobar la fortaleza con Python

Si sigues el curso de Python, este pequeño programa estima la fortaleza de una contraseña por su longitud y variedad de caracteres. Pruébalo con contraseñas inventadas, **nunca escribas tus contraseñas reales en programas de ejemplo**.

```python
import string

def fortaleza(clave):
    puntos = 0
    if len(clave) >= 12:
        puntos += 2
    elif len(clave) >= 8:
        puntos += 1
    if any(c.islower() for c in clave):
        puntos += 1
    if any(c.isupper() for c in clave):
        puntos += 1
    if any(c.isdigit() for c in clave):
        puntos += 1
    if any(c in string.punctuation for c in clave):
        puntos += 1
    return puntos

for ejemplo in ["123456", "gato123", "gato-montana-rio-42-luna!"]:
    print(ejemplo, "->", fortaleza(ejemplo), "/ 6")
```

La frase larga obtiene la puntuación máxima; las cortas y simples quedan muy por debajo.

## Ejercicio

Usas la misma contraseña en tu correo, Instagram y una tienda online, y la tienda anuncia una filtración de datos. ¿Qué debes hacer, en qué orden?

<details>
<summary>Ver solución</summary>

1. Cambia primero la contraseña de tu **correo**: es la llave para recuperar todas las demás cuentas.
2. Cambia después la de Instagram y la de la tienda, cada una única y larga.
3. Activa la autenticación en dos pasos en las tres cuentas.
4. Empieza a usar un gestor de contraseñas para no volver a reutilizar ninguna.

</details>

## Resumen

- Contraseñas largas, únicas e impredecibles; la frase de contraseña es tu aliada.
- Un gestor de contraseñas guarda todas por ti: solo memorizas la maestra.
- Activa el 2FA en correo, banco y redes sociales, preferiblemente con app de autenticación.
- Guarda los códigos de recuperación fuera del móvil.

**Siguiente lección:** seguridad en redes wifi y navegación segura.

---

© 2026 Wilmer Prada. Todos los derechos reservados.
