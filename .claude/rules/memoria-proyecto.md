# Memoria del proyecto

Estado a 2026-12-24. Verifica lo que pueda haber cambiado antes de darlo por cierto. El usuario habla español.

## Estado actual

- Es un fork de `chrisleekr/binance-trading-bot`.
- `master` sigue en la versión antigua 0.0.101, que **no puede operar**: Binance retiró `listenKey` (`/api/v3/userDataStream`) el 2026-02-20. Con un Binance simulado que devolvía 410, hizo 0 ciclos de trading.
- `chore/upgrade-v1.12.1` es la rama buena: versión oficial 1.12.1 más los puertos locales de Postgres y Redis limitados a `127.0.0.1`.
- `claude/determined-noether-i8ve8r` conserva la versión antigua con stop-loss al 20 % y puertos cerrados. Solo sirve de referencia.

## Lo que conviene saber

- Binance responde 451 desde el entorno en la nube de Claude (ubicación restringida). Operar solo se puede probar en el equipo del usuario.
- Para Docker, borra `DATABASE_URL` y `REDIS_URL` del `.env` copiado del ejemplo. `docs/get-started/install.md` dice que se dejen, pero apuntan a `localhost` y la app no encuentra la base de datos.
- El compose local no reinicia la app si se cae; `docker-compose.prod.yml` sí.
- La cuenta inicial se crea en testnet. El texto "BOT LIVE" del panel indica que el bot está en marcha, no que use dinero real.
- La configuración inicial de `trailing-trade` trae stop-loss al 3 %. Para la versión antigua, el usuario aceptó el 20 % por defecto; no ha elegido valor para la nueva.
- El hook de pre-push rechaza ramas con prefijo `claude/`. Usa `feat`, `fix`, `chore`, `refactor`, `docs`, `test`, `ci` o `archive`.

## Pendiente

1. Arrancar la 1.12.1 en el equipo del usuario; construir la imagen en local aún no se ha probado.
2. Conectar claves de testnet y comprobar compras, ventas y stop-loss.
3. Elegir el stop-loss y decidir si se activa `sell.protectiveStop`.
4. Si testnet va bien, pasar la rama a `master`.
5. Mejoras propuestas, sin aprobar: presupuesto máximo por moneda, backtests previos, avisos si el bot deja de operar y guía de instalación en español.

No usar dinero real todavía: el autor no lo recomienda para esta versión.

## Historial

- **2026-12-24:** análisis del fork, stop-loss y puertos en la versión antigua, hallazgo de la retirada de `listenKey`, migración a 1.12.1 y creación de esta memoria. En la 1.12.1 pasaron typecheck, lint y unos 10 800 tests (1293 omitidos), y funcionaron el arranque con la imagen publicada y el registro en el panel.
