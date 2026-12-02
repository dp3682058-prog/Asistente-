# Control de Línea & Packing

PWA para el piso de producción: perfil **Asistente** (segundas, producción por hora, paros, pendientes, avisos, checklist, resumen de turno) y perfil **Empacador** (calculadora de cajas, cuadre de lote, historial, reporte del día). Funciona sin internet.

## Publicar en GitHub (una sola vez)

1. Crea una cuenta en https://github.com y presiona **New repository**. Nombre sugerido: `control-linea-packing`. Déjalo **Public**.
2. Entra al repositorio → **Add file → Upload files**. Arrastra TODO el contenido de esta carpeta (`index.html`, `sw.js`, `manifest.webmanifest`, `logo.png`, `README.md`, `logo.png`, `icon-192.png` e `icon-512.png`, todos sueltos en la raíz, sin carpetas). Presiona **Commit changes**.
3. Ve a **Settings → Pages**. En *Branch* elige `main` y carpeta `/ (root)` → **Save**.
4. En 1–2 minutos aparece el enlace: `https://TU-USUARIO.github.io/control-linea-packing/`

## Instalar en el teléfono

- **Android (Chrome):** abre el enlace → menú ⋮ → **Instalar aplicación**.
- **iPhone (Safari):** abre el enlace → botón Compartir → **Agregar a pantalla de inicio**.

Compartes el mismo enlace (o un código QR) con todos los usuarios.

## Cómo actualizar sin que nadie pierda datos

1. Cambia lo que necesites en `index.html`.
2. En `sw.js` cambia `VERSION` (ej. `v1.0.0` → `v1.0.1`). **Es lo que avisa a los teléfonos.**
3. Sube los archivos a GitHub (Add file → Upload files, reemplazando).
4. La próxima vez que cada usuario abra la app con internet verá el aviso amarillo **"Hay una versión nueva · Actualizar"**.

Los datos se guardan en el teléfono (`localStorage`), separados del código: actualizar la app **no los borra**. Si cambias la estructura de datos, sube `SCHEMA` en `index.html` y agrega un bloque en `migrate()`.

## Importante

- Cada teléfono guarda sus propios datos (no hay servidor). Para pasar datos a otro teléfono: **Inicio → Exportar** y luego **Importar**.
- Desinstalar la app o borrar los datos del navegador borra los registros: exporten un respaldo cada semana.
- El botón de WhatsApp necesita internet; copiar el resumen funciona sin conexión.
