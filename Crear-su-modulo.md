# Crear su módulo

Esta repo está marcada como **plantilla**, así que lo más rápido es partir desde ella.

## Paso a paso

1. **Hagan su copia.** En GitHub, botón **Use this template**. Pónganle el nombre de su módulo.
2. **Elijan un código corto** para su módulo, en minúsculas y sin espacios (por ejemplo `argos`). Ese código va en
   tres lugares, y tiene que ser el mismo en los tres:
   - `src/lib/manifiesto.js`, en `codigo`;
   - la ruta base `RUTA_BASE` (`/m/argos`), al construir la imagen;
   - lo que nos digan a nosotros para encenderlo.
3. **Armen su menú** en `src/lib/manifiesto.js`: el nombre del grupo del menú y una entrada por página, con el permiso
   que la muestra (o `null` si la puede ver cualquiera que haya entrado).
4. **Escriban sus páginas** en `src/app/`. Para pedir datos a la plataforma usen lo que está en `src/lib/plataforma.js`:
   ya se encarga de la sesión.
5. **Revisen el permiso en cada página**, aunque el menú ya la esconda. Copien lo que hace `src/app/restringida/page.js`.
6. **Usen los colores del kit** (`var(--c-brand)`, `var(--c-surface)`, `var(--radius-md)`...) en vez de inventar los suyos.
7. **Prueben en su máquina:**

   ```bash
   npm install
   API_URL=http://127.0.0.1:8000 npm run dev
   ```

   Abran `http://127.0.0.1:3100/m/<codigo>`. Fuera de la plataforma no van a tener sesión ni colores: es normal.
8. **Marquen cada entrega con una etiqueta** (`v1.0.0`, `v1.1.0`...). Nosotros construimos su módulo desde esa etiqueta.

## Un par de consejos

- Si su página puede crecer mucho, no se preocupen por el alto: el componente `AlturaIncrustada` ya le avisa a la
  plataforma para que no aparezca una segunda barra de desplazamiento.
- Si necesitan algo que la plataforma todavía no ofrece, no lo resuelvan por su lado: díganos y lo vemos juntos. Es
  justamente lo que queremos acordar en el documento formal.
