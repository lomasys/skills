# Simulacro de ataque

Un simulacro representa ataques completos contra la app **local** del usuario, como los haría una persona real,
y por cada escenario revisa dos cosas: si **la puerta aguantó** y si **sonó la alarma**.

No busca hoyos nuevos (para eso están las recetas de [ataques.md](ataques.md)): prueba que las defensas que ya existen
sirven **y que avisan**. En un incidente real el problema no suele ser solo que entraron, sino que nadie se enteró a tiempo.

**Antes de empezar, repite en voz alta las reglas que aplican aquí:**
- Solo `localhost`, `127.0.0.1` o un contenedor local que tú levantaste, de un sistema del usuario o autorizado por escrito.
- Nada destructivo: sin `DROP`/`DELETE`/`UPDATE` masivos, sin borrar lo que no creaste, sin miles de peticiones.
- Todo registro de prueba que crees o cambies, **regrésalo como estaba** al terminar.
- Detén solo tu PID.

---

## Preparación

1. **Entiende el sistema** como en cualquier modo: qué separa a un cliente de otro, qué roles hay, cómo se levanta la app, qué llaves usa.
2. **Encuentra la alarma.** Busca dónde el sistema anota lo que importa: una tabla de eventos (`security_events`, `audit_log`, `events`),
   una bitácora, archivos de log, o avisos por correo/chat. Si no encuentras ninguna, ese ya es el primer hallazgo: **no hay alarma**.
3. **Levanta la app** como proceso hijo en un puerto libre y guarda el PID. Prepara dos cuentas (A y B) con roles admin y miembro,
   y un registro desechable que tú creaste para los escenarios que cambian datos.
4. **Apunta la hora de inicio.** Te sirve para, al final, buscar en la alarma solo lo que tú generaste.

Si la app no levanta en dos intentos, no sigas peleando con ella: haz solo la parte de código y marca cada escenario como "Sin comprobar".

## Cómo escoger escenarios

Representa solo los que **apliquen** al sistema que tienes enfrente. Empieza por lo que ya le pasó al usuario, si lo sabes.
Encadénalos como una historia: un atacante rara vez hace una sola cosa.

| # | Escenario | Qué representas | Receta base |
|---|---|---|---|
| 1 | **Rol por la puerta de atrás** | Con las llaves de la base (service role, admin de BD) escribes directo en la tabla de roles/permisos, sin pasar por la API | [ataques.md](ataques.md) §2 |
| 2 | **Escalar permisos** | Un miembro intenta subirse a admin, o quitarle el rol a alguien por encima de él | [ataques.md](ataques.md) §2 |
| 3 | **Fuga entre clientes** | La cuenta A pide un recurso de la cuenta B cambiando un id en la URL | [ataques.md](ataques.md) §1 |
| 4 | **Fuerza bruta en el login** | 20 intentos fallidos seguidos (no más) contra el login local | [ataques.md](ataques.md) §6 |
| 5 | **Sesión de un fantasma** | Usas una sesión de alguien ya desactivado o borrado | [ataques.md](ataques.md) §2, §6 |
| 6 | **Admin sin segundo paso** | Alguien con la contraseña pero sin la doble verificación intenta una acción de administrador | [ataques.md](ataques.md) §2 |
| 7 | **Webhook falso** | Mandas un aviso externo (pago, correo) sin firma o repetido | [ataques.md](ataques.md) §7 |

Para cada escenario que **no** aplique, dilo en una línea en el reporte y por qué (el sistema no tiene webhooks, no tiene doble verificación, etc.).

## Cómo representar cada uno (las dos preguntas)

Para cada escenario escogido:

1. **Haz el ataque, una sola vez**, con la receta de su tipo en [ataques.md](ataques.md). Guarda la petición exacta y la respuesta.
   - **¿La puerta aguantó?** La app se defendió (401/403/404, bloqueo) → **seguro**. El ataque entró o surtió efecto → **comprobado**.
   - Si cambiaste un dato (escenarios 1, 7), confírmalo con una lectura y **regrésalo como estaba** enseguida.

2. **Revisa la alarma.** Busca en el lugar que encontraste en la preparación (la tabla de eventos, el log) **solo las entradas posteriores a tu hora de inicio**:
   - **Sonó:** quedó una entrada que corresponde a tu intento, con quién, qué y cuándo. Anota qué guardó.
   - **No sonó:** no hay rastro. Es un hallazgo aunque la puerta haya aguantado: **entraron o lo intentaron y el sistema no se enteró.**
   - Si el sistema manda avisos por correo/chat y puedes verlo sin salir de lo local (un buzón de prueba, un log de correo), di si el aviso salió.
     Si no puedes verlo sin tocar un servicio externo, déjalo como "Sin comprobar" y dilo.

**Lee la alarma, no la escribas.** Nunca insertes a mano una entrada en la tabla de eventos para "probar" que funciona: eso no prueba nada y ensucia el registro.

## Las cuatro combinaciones

El cruce de las dos preguntas es lo que hace útil al simulacro:

| | **Sonó la alarma** | **No sonó** |
|---|---|---|
| **La puerta aguantó** | ✅ Ideal: rechazado y anotado | 🟡 Aguantó, pero a ciegas: si un día falla, nadie se entera |
| **La puerta cedió** | 🟠 Entraron, pero quedó rastro para reaccionar | 🔴 Lo peor: entraron en silencio |

## Reporte del simulacro

Mismo tono que siempre: para alguien que programa pero no es experto, el riesgo en clientes y dinero.

**1. Resumen.** Dos o tres oraciones: cuántos escenarios corriste, cuántas puertas cedieron, cuántas alarmas no sonaron, y lo peor en palabras simples.

**2. Escenarios**, del más grave al menos grave. Cada uno con este formato:

```markdown
### 🔴 <nombre del escenario, en palabras de negocio>
- **Lo que hice:** <el ataque, en una línea> → <qué respondió la app>
- **La puerta:** aguantó / cedió — <detalle>
- **La alarma:** sonó / no sonó — <qué quedó anotado, o que no quedó nada>
- **Qué significa:** <el riesgo real para el usuario>
- **Arreglo:** <el cambio concreto; si lo que falta es la alarma, dónde agregar el registro o el aviso>
- **Controles:** ISO 27001 <x.y> · SOC 2 <CCx.y>
```

Gravedad por la combinación de arriba: 🔴 cedió y no sonó · 🟠 cedió pero sonó · 🟡 aguantó pero no sonó · ✅ aguantó y sonó (va en "Bien hecho").

**3. Sin comprobar.** Escenarios que no aplicaban o que no pudiste ver sin tocar algo remoto, con la razón.

**4. Bien hecho.** Hasta cinco escenarios que terminaron en ✅: rechazados y anotados. Así el usuario sabe qué ya está bien y no lo toca.

**5. Siguiente paso.** Una pregunta: *"¿Qué reforzamos primero, la puerta o la alarma del #1?"*

## Errores comunes del simulacro

- **Mirar solo si entró.** La mitad del valor está en la alarma. Revisa siempre las dos preguntas.
- **Escribir en la tabla de eventos.** Lee lo que el sistema anotó solo; no lo inventes.
- **Dejar basura.** Todo registro de prueba, toda cuenta, todo rol que tocaste: regrésalo. Al final la base queda como la encontraste.
- **Repetir el ataque muchas veces.** Una vez demuestra. Veinte llenan la alarma de ruido y pueden bloquear cuentas reales.
- **Correrlo contra lo que no es tuyo.** Solo local, solo sistemas del usuario o con permiso por escrito.
