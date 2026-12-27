# Lección 03 · Seguridad en redes wifi y navegación segura

## Objetivo

Conectarte a redes wifi sin poner en riesgo tus datos y navegar por la web reconociendo cuándo una conexión es segura.

## 1. El riesgo de las redes wifi abiertas

En una red wifi abierta (sin contraseña), como las de cafeterías, aeropuertos o centros comerciales, otras personas conectadas a la misma red podrían intentar interceptar tu tráfico o crear una red falsa con un nombre parecido, por ejemplo `Wifi_Cafeteria_Gratis`, para que te conectes a la suya.

Reglas básicas fuera de casa:

- Prefiere **tus datos móviles** para operaciones delicadas como la banca.
- Si usas wifi pública, entra solo en webs con **HTTPS** (ver apartado 3).
- Desactiva la conexión automática a redes abiertas en tu móvil.
- Al terminar, «olvida» la red para no reconectarte sin darte cuenta.

## 2. Proteger la wifi de casa

Tu router es la puerta de entrada a todos tus dispositivos:

1. **Cambia la contraseña de administración** del router si sigue siendo la de fábrica.
2. Usa cifrado **WPA2 o WPA3**; evita WEP y WPA antiguo, que son inseguros.
3. Pon una contraseña de wifi larga y única (recuerda la lección 02).
4. **Actualiza el firmware** del router cuando el fabricante publique mejoras.
5. Si tu router lo permite, crea una **red de invitados** separada para visitas y aparatos inteligentes.

## 3. Navegación segura: HTTPS

Cuando una dirección empieza por `https://` y el navegador muestra un candado, la comunicación entre tu dispositivo y la web va **cifrada**: nadie en la red puede leer lo que envías, como tus contraseñas o datos de tarjeta.

- Si el navegador avisa de que la conexión «no es privada» o el certificado no es válido, **no sigas**, sobre todo en webs donde vayas a identificarte o pagar.
- HTTPS garantiza cifrado, pero no que la web sea honesta: una página falsa de phishing también puede tener candado. Comprueba siempre que el dominio sea el oficial, como viste en la lección 01.

## 4. Descargas y extensiones

- Descarga programas solo de las **webs oficiales** o tiendas de aplicaciones.
- Desconfía de botones enormes de «DESCARGAR» en páginas de descargas: suelen ser publicidad engañosa.
- Revisa las extensiones del navegador: instala solo las que necesites y de autores conocidos; una extensión maliciosa puede ver todo lo que haces en la web.

## 5. Ejemplo práctico: comprobar si una web usa HTTPS con Python

Este ejemplo consulta una dirección y muestra si responde por HTTPS. Solo hace una petición normal a una web pública, igual que tu navegador.

```python
import urllib.request

def comprobar(url):
    try:
        with urllib.request.urlopen(url, timeout=5) as respuesta:
            print(url, "->", respuesta.status, respuesta.geturl())
    except Exception as error:
        print(url, "-> error:", error)

comprobar("https://www.python.org")
```

Si la dirección final empieza por `https://`, la conexión va cifrada.

## Ejercicio

Estás en un aeropuerto y ves dos redes: `Airport_Free_Wifi` sin contraseña y otra con el nombre oficial del aeropuerto que te pide registrarte en una página. Necesitas consultar tu banco. ¿Qué haces?

<details>
<summary>Ver solución</summary>

No uses ninguna de las dos para el banco: una red abierta o desconocida puede ser falsa o estar interceptada. Usa tus datos móviles para entrar en la app oficial del banco, o espera a estar en una red de confianza. La wifi del aeropuerto déjala, como mucho, para navegar por webs con HTTPS sin introducir datos sensibles.

</details>

## Resumen

- En wifi pública, nada de banca ni datos sensibles; mejor tus datos móviles.
- En casa: WPA2/WPA3, contraseña larga, firmware actualizado y red de invitados si puedes.
- HTTPS cifra tu conexión, pero comprueba siempre que el dominio sea el oficial.
- Descarga solo de sitios oficiales y cuida las extensiones del navegador.

**Siguiente lección:** cómo reconocer correos y mensajes fraudulentos (phishing).

---

© 2026 Wilmer Prada. Todos los derechos reservados.
