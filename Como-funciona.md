# Cómo funciona

Pongámonos en el lugar de alguien del departamento que entra a la plataforma y abre una página de su módulo.

## Lo que ve esa persona

1. Entra a DISC Scheduling con su cuenta, como siempre.
2. En el menú de la izquierda aparecen, junto a lo demás, las páginas de su módulo. Solo ve las que su rol le permite.
3. Hace clic en una. Arriba sigue el encabezado de la plataforma, con su nombre y el periodo; debajo aparece su página.

Para esa persona, su módulo es una parte más del sistema. No vuelve a iniciar sesión ni cambia de sitio.

## Lo que pasa por detrás

- Su módulo corre en **su propio contenedor**, separado del nuestro.
- La plataforma lo pone en el **mismo dominio**, bajo `/m/<codigo-de-su-modulo>/`. Por eso su app recibe la sesión de la
  persona sin pedirle que entre de nuevo.
- Cuando su app necesita un dato de la plataforma, lo **pide a nuestra API usando la sesión de la persona**. Así cada
  quien ve solo lo que le corresponde, y ustedes no tienen que manejar permisos de datos por su cuenta.
- Para armar el menú, la plataforma le pregunta a su módulo qué páginas tiene (su **manifiesto**).
- Los colores salen de nuestro **kit de diseño**, así su módulo se ve como el resto aunque cambiemos la paleta.

```mermaid
flowchart LR
    P(["👤 Persona"]) --> F["Plataforma<br/>menú · encabezado · sesión"]
    F -->|"/m/ejemplo/..."| M["🧩 Su módulo<br/>(su contenedor)"]
    M -->|"con la sesión de la persona"| A["API de la plataforma"]
```

## Lo que muestra este ejemplo

Para que todo esto se vea funcionando, el ejemplo tiene tres páginas con texto de relleno:

- **Inicio**: les muestra quién está mirando (nombre, rol, departamento, permisos), tal como se lo cuenta la plataforma.
- **Datos**: lee algo sin importancia, los bloques horarios A a G, solo para mostrar cómo se pide un dato.
- **Restringida**: solo la pueden abrir quienes administran usuarios. El menú la esconde a los demás, y la página igual
  lo vuelve a revisar, porque alguien podría escribir la dirección a mano.

Es solo de lectura: no cambia nada en la plataforma.
