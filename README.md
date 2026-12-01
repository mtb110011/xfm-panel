# xfm-panel

Panel de misión del MVP de x.FM (panel.xfm.es). HTML estático, sin dependencias.

## Archivos
- `index.html`: el panel. Lee `estado.json`; si no lo encuentra usa datos incorporados.
- `estado.json`: estado del proyecto (tareas, hitos, avisos, decisiones). Lo actualiza el chat 00 Gobierno de Claude.
- `CNAME`: dominio personalizado para GitHub Pages (`panel.xfm.es`).

## Publicar con GitHub Pages
1. Crear el repositorio `xfm-panel` (privado o público) en la cuenta mtb110011 y subir estos 4 archivos a la rama `main`.
2. Settings > Pages > Source: `Deploy from a branch` > `main` / `(root)`.
3. En Custom domain escribir `panel.xfm.es` y marcar `Enforce HTTPS` cuando esté disponible.
4. En el DNS de xfm.es crear un registro CNAME: nombre `panel`, valor `mtb110011.github.io`.
5. Esperar la propagación (minutos a horas) y abrir https://panel.xfm.es

Nota: GitHub Pages en repositorios privados requiere un plan de pago. Si el repositorio es público, `estado.json` será visible: no incluir datos confidenciales (precios, nombres de clientes).

## Actualizar el estado
Editar `estado.json` y hacer commit en `main`. Pages se republica solo en un minuto.
Estados de tarea: `done`, `doing`, `todo`, `block`. Avisos: `l: "r"` (alto) o `"a"` (medio).
