# Regla: guardar memoria

Se aplica cuando el usuario pide guardar memoria ("guarda memoria", "guarda en memoria" o similar). En ese momento, haz las tres cosas:

1. **Actualiza la memoria** en `.claude/rules/memoria-proyecto.md`: corrige el estado actual y los pendientes, y añade la sesión al historial. Haz commit y push en la rama de trabajo.
2. **Resume la sesión**: qué se hizo, qué se comprobó, qué no se pudo comprobar y qué queda pendiente.
3. **Crea un evento en Google Calendar** con ese resumen en la descripción:
   - Usa la fecha y hora que indique el usuario. Si no las indica, pregúntalas antes de crearlo.
   - Zona horaria `Europe/Madrid` y 30 minutos de duración, salvo que diga otra cosa.
   - Sin invitados, salvo que los pida.

El repositorio es público: no escribas en la memoria claves, contraseñas, correos, enlaces del calendario ni otros datos personales. Las claves tampoco van en el evento.
