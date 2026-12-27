# Lección 4. Cómo configurar una red wifi paso a paso

**Curso de ciberseguridad** · Wilmer Prada

## Objetivo

Al terminar esta lección sabrás entrar en la configuración de tu router y dejar tu red wifi doméstica segura y bien ajustada: nombre de red, contraseña fuerte, cifrado moderno, bandas, canal, red de invitados y firmware actualizado. Todo lo que se explica aquí es para configurar **tu propia red**.

## 1. Entrar en el router

El router es el aparato que reparte internet en casa. Se configura desde el navegador, escribiendo su dirección local, llamada **puerta de enlace**. Las más típicas son:

- `192.168.1.1`
- `192.168.0.1`
- `192.168.1.254`

La dirección exacta y los datos de acceso iniciales suelen venir en una pegatina en la parte inferior del router.

> **Ejemplo práctico:** abre el navegador, escribe `http://192.168.1.1` en la barra de direcciones y pulsa Enter. Verás la pantalla de acceso del router. Si no carga, prueba las otras direcciones o mira la pegatina.

Consejo: haz la configuración conectado por cable o muy cerca del router, porque al cambiar el nombre o la contraseña de la wifi te desconectarás y tendrás que volver a entrar con los datos nuevos.

## 2. Cambiar la contraseña de administrador

La contraseña de administrador **no es la de la wifi**: es la que protege la configuración del router. Muchos routers traen una por defecto (`admin`, `1234`…) que cualquiera puede buscar en internet.

1. Busca el apartado *Administración*, *Sistema* o *Cambiar contraseña*.
2. Pon una contraseña larga y única, distinta de la de la wifi.
3. Guárdala en tu gestor de contraseñas (lección 2).

## 3. Nombre de red (SSID)

El **SSID** es el nombre que ves al buscar redes wifi. Cámbialo por uno que no te identifique:

- ❌ Mal: tu nombre y apellidos, tu dirección o el modelo del router (`MOVISTAR_XXXX` delata el operador y el equipo).
- ✅ Bien: un nombre neutro, por ejemplo `CasaAzul` o `RedHogar`.

## 4. Contraseña wifi fuerte

Es la llave de tu red. Una buena contraseña wifi:

- Tiene al menos **12-16 caracteres**.
- Mezcla letras, números y símbolos, o es una frase larga fácil de recordar para ti.
- No es tu fecha de nacimiento, tu teléfono ni la que viene en la pegatina.

> **Ejemplo:** una frase como `MiPerroCorrePorElParque2026!` es larga, fácil de recordar y muy difícil de adivinar.

Al cambiarla, todos tus dispositivos se desconectarán: vuelve a conectarlos con la contraseña nueva.

## 5. Cifrado: WPA3 o WPA2

El cifrado protege lo que viaja por tu wifi. En el apartado de seguridad inalámbrica elige, en este orden:

1. **WPA3**: el más moderno y seguro.
2. **WPA2/WPA3 mixto**: si algún dispositivo antiguo no admite WPA3.
3. **WPA2 (AES)**: aceptable si no hay otra opción.

Evita WEP y WPA a secas: están rotos desde hace años.

## 6. Bandas: 2,4 GHz y 5 GHz

Muchos routers emiten en dos bandas a la vez:

| Banda | Alcance | Velocidad | Ideal para |
|---|---|---|---|
| 2,4 GHz | Mayor, atraviesa paredes | Menor | Habitaciones lejanas, domótica |
| 5 GHz | Menor | Mayor | Cerca del router, vídeo, juegos |

Puedes dejar el mismo nombre y contraseña en ambas (el dispositivo elige) o nombres distintos (`CasaAzul` y `CasaAzul-5G`) para decidir tú.

## 7. Canal: evitar interferencias

Si tus vecinos usan el mismo canal, la wifi va lenta. En 2,4 GHz los canales que no se solapan son el **1, 6 y 11**. Deja el canal en *Automático* si funciona bien; si notas lentitud, prueba manualmente uno de esos tres. En 5 GHz hay más canales y menos saturación: automático suele bastar.

## 8. Red de invitados

Casi todos los routers permiten una **red de invitados**: una wifi separada, con su propio nombre y contraseña, sin acceso a tus dispositivos.

- Úsala para visitas y para aparatos de domótica poco fiables.
- Así, aunque compartas esa contraseña, tu red principal queda protegida.

## 9. Desactivar WPS

El **WPS** permite conectar dispositivos pulsando un botón o con un código PIN. Ese PIN es débil y se puede atacar. Busca la opción *WPS* y **desactívala**: conectar con contraseña es igual de fácil y mucho más seguro.

## 10. Actualizar el firmware

El firmware es el sistema interno del router. Las actualizaciones corrigen fallos de seguridad.

1. Busca *Actualización de firmware* o *Sistema*.
2. Si hay una versión nueva, instálala y no apagues el router durante el proceso.
3. Activa las actualizaciones automáticas si el router lo permite.

## 11. Ocultar el SSID: pros y contras

Ocultar el nombre de red hace que no aparezca en la lista de redes:

- **A favor:** no se ve a simple vista.
- **En contra:** no es una medida de seguridad real (la red sigue detectable con herramientas), y tus dispositivos tienen que buscarla activamente, lo que puede dar problemas de conexión.

Conclusión: no hace falta ocultarlo; lo que protege es la contraseña fuerte y el cifrado WPA3/WPA2.

## 12. Filtrado MAC

Cada dispositivo tiene una dirección MAC única. El filtrado MAC permite dejar entrar solo a los dispositivos de una lista:

- **A favor:** una barrera extra.
- **En contra:** es laborioso de mantener y la MAC se puede falsificar, así que no sustituye a una buena contraseña.

Úsalo solo si te gusta tener todo controlado; para la mayoría basta con los pasos anteriores.

## 13. Comprobar la configuración

Al terminar, revisa esta lista:

- [ ] Contraseña de administrador cambiada.
- [ ] Nombre de red (SSID) neutro, sin datos personales.
- [ ] Contraseña wifi de 12+ caracteres, distinta de la de la pegatina.
- [ ] Cifrado WPA3 o WPA2/WPA3.
- [ ] WPS desactivado.
- [ ] Firmware actualizado.
- [ ] Red de invitados creada para visitas.
- [ ] Todos tus dispositivos reconectados y navegando.

Guarda los datos nuevos en tu gestor de contraseñas.

## Ejercicio

Entra en tu router y comprueba: ¿qué cifrado usa tu red ahora mismo (WEP, WPA, WPA2 o WPA3)? ¿Está el WPS activado? Anota qué cambiarías según esta lección, sin compartir tus contraseñas con nadie.

<details>
<summary>Ver solución orientativa</summary>

Si tu red usa WEP o WPA, cámbiala a WPA3 o WPA2/WPA3 cuanto antes. Si el WPS está activado, desactívalo. Y si la contraseña wifi es la de la pegatina del router, cámbiala por una frase larga propia. Con esos tres cambios tu red pasa de débil a bien protegida.

</details>

## Resumen

- Se entra al router por su puerta de enlace (`192.168.1.1` y similares).
- Cambia la contraseña de administrador y la de la wifi; que sean largas y distintas.
- Usa cifrado WPA3 (o WPA2), desactiva WPS y actualiza el firmware.
- Nombre de red neutro, red de invitados para visitas y canal 1, 6 u 11 si hay interferencias.
- Ocultar el SSID y el filtrado MAC son opcionales: no sustituyen a una buena contraseña.

**Siguiente lección:** Cómo reconocer correos y mensajes fraudulentos (phishing).

---

© 2026 Wilmer Prada. Todos los derechos reservados.
