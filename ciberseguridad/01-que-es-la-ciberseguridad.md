# Lección 01 · Qué es la ciberseguridad y amenazas comunes

## Objetivo

Entender qué es la ciberseguridad, qué se protege y cuáles son las amenazas más comunes que te puedes encontrar en tu día a día: phishing, malware y ransomware.

## 1. ¿Qué es la ciberseguridad?

La **ciberseguridad** es el conjunto de prácticas y herramientas que protegen los sistemas, las redes y la información frente a accesos no autorizados, robos o daños.

Todo lo que proteges se puede resumir en tres ideas, conocidas como la **tríada CIA** (por sus siglas en inglés):

- **Confidencialidad**: que solo las personas autorizadas vean la información. Ejemplo: tu contraseña no la conoce nadie más.
- **Integridad**: que la información no se modifique sin permiso. Ejemplo: nadie cambia el importe de una transferencia.
- **Disponibilidad**: que puedas usar tus sistemas y datos cuando los necesites. Ejemplo: tus archivos no quedan bloqueados.

## 2. ¿Quién ataca y por qué?

La mayoría de los ataques buscan **dinero**: robar cuentas bancarias, vender datos personales o pedir un rescate. No buscan a personas concretas: envían el mismo engaño a miles de personas y esperan a que alguien caiga. Por eso cualquiera puede ser objetivo, y por eso la defensa principal es reconocer el engaño.

## 3. Amenazas comunes

### Phishing (suplantación)

Un mensaje que se hace pasar por una empresa o persona de confianza (tu banco, una tienda, Correos, una red social) para que hagas clic en un enlace falso e introduzcas tus datos.

Señales típicas:

- Urgencia: «Tu cuenta será bloqueada hoy», «Tienes un paquete retenido».
- Remitente raro: la dirección no coincide con la empresa real.
- Enlaces que no llevan a la web oficial.
- Faltas de ortografía o mensajes genéricos sin tu nombre.

### Malware (programas maliciosos)

Software diseñado para dañar o espiar tu dispositivo. Tipos frecuentes:

- **Virus y troyanos**: se esconden en archivos o programas aparentemente normales.
- **Spyware**: espía lo que escribes, incluidas tus contraseñas.
- **Adware**: inunda el equipo de publicidad.

Suele llegar por descargas de sitios no oficiales, archivos adjuntos o programas «gratis» de origen dudoso.

### Ransomware (secuestro de archivos)

Un tipo de malware que **cifra tus archivos** (fotos, documentos) y pide un rescate económico para recuperarlos. La mejor defensa es tener copias de seguridad actualizadas, tema que veremos en la lección 07.

### Otras amenazas

- **Ingeniería social**: manipular a la persona en lugar de atacar la máquina, por ejemplo una llamada haciéndose pasar por el banco. Recuerda: **tu banco nunca te pedirá tus claves por teléfono**.
- **Redes wifi falsas**: puntos de acceso con nombres parecidos a los legítimos para interceptar tu tráfico (lección 03).
- **Filtraciones de datos**: empresas que sufren un robo de datos de sus clientes; por eso no debes reutilizar la misma contraseña en varios sitios (lección 02).

## 4. Ejemplo práctico: analizar un mensaje sospechoso

Imagina que recibes este SMS:

> «Correos: su paquete está retenido por falta de pago de aduanas (1,99 €). Pague aquí: correos-paquetes.example»

Apliquemos la lista de comprobación:

1. ¿Esperaba un paquete? Si no, sospecha.
2. ¿El enlace es la web oficial? La oficial es `correos.es`; este dominio es inventado.
3. ¿Crea urgencia y pide un pago pequeño? Sí: es el patrón clásico del phishing.

Conclusión: no hacer clic, borrar el mensaje y, si dudas, entrar tú mismo a la web oficial escribiendo la dirección en el navegador.

## Ejercicio

Te llega un correo de «tu banco» diciendo que detectó un acceso sospechoso y que debes verificar tu identidad en las próximas 2 horas pulsando un botón. El remitente es `seguridad@banco-verificacion.example`. ¿Qué tres señales indican que es phishing y qué deberías hacer?

<details>
<summary>Ver solución</summary>

Señales: 1) urgencia artificial (2 horas), 2) remitente que no es el dominio oficial del banco, 3) botón para introducir datos desde el correo. Qué hacer: no pulsar nada, borrar el correo y comprobar tu cuenta entrando desde la app oficial del banco o escribiendo tú la dirección en el navegador. Si quieres, avisa al banco reenviando el mensaje a su canal oficial de fraude.

</details>

## Resumen

- La ciberseguridad protege la confidencialidad, la integridad y la disponibilidad de tu información.
- La mayoría de los ataques buscan dinero y se envían a miles de personas: reconocer el engaño es tu mejor defensa.
- Phishing, malware y ransomware son las amenazas más comunes.
- Ante un mensaje urgente con enlace: para, comprueba el remitente y entra siempre por la web oficial.

**Siguiente lección:** contraseñas seguras y autenticación en dos pasos.

---

© 2026 Wilmer Prada. Todos los derechos reservados.
