# Encenderlo en la plataforma

Esta parte la hacemos nosotros. Se la contamos para que sepan qué necesitamos de ustedes y qué pasa con su módulo.

## Qué necesitamos de ustedes

- El **enlace a su repo** y la **etiqueta** de la versión que quieren publicar.
- El **código** de su módulo (el mismo de su manifiesto).
- Que su repo tenga el `Dockerfile` en la raíz, como esta plantilla.

No necesitamos su código en nuestra repo, ni ustedes acceso a la nuestra.

## Qué hacemos nosotros

En la plataforma hay un solo archivo donde se anotan los módulos. Ahí agregamos el suyo, apuntando a su repo y su
etiqueta, y Docker se encarga de descargarlo y construirlo. Cada módulo viene **apagado** hasta que lo encendemos, así
que sumar uno no afecta a nadie más.

Cuando lo encendemos, sus páginas aparecen en el menú para las personas que tienen permiso. Si en algún momento hay que
apagarlo, desaparece del menú y el resto de la plataforma sigue funcionando igual.

## Cuando sacan una versión nueva

Nos avisan la etiqueta nueva, la cambiamos y volvemos a construir. Así siempre sabemos qué versión está corriendo y
podemos volver a la anterior si algo sale mal.
