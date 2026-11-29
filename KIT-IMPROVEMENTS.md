# Mejoras para el kit

Lo que se vio al usar el kit con Shadow Tower (piloto, 2026-11-17) y que **no** se cambió en el juego. Estaban en PENDING.md, «Para el kit»; pasaron aquí al cerrar la 1.0.0 (DECISIONS 2026-11-29).

- Un aviso de `loc.py check` (por ejemplo, caja T-3 después de una edición) no puede convertirse en hallazgo aprobado, así que `loc.py edits` rechaza la corrección del editor. En el piloto lo resolvió el usuario a mano (`equip#0117`). Propuesta: que `loc.py findings` acepte los avisos de `checks.jsonl` como hallazgos con su regla.
- El control de glosario solo reconoce género y número si el término está en minúscula (el sufijo se quita con una regla en minúscula). Hoy se resuelve escribiendo los afijos en minúscula en GLOSSARY.md.
