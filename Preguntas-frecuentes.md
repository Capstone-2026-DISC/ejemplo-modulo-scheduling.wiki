# Preguntas frecuentes

**¿Tenemos que pasarnos a JavaScript?**
No. Su módulo es una app aparte, así que pueden usar TypeScript y la versión de Next.js que quieran. Esta plantilla está
en JavaScript solo porque es lo que usa la plataforma.

**¿Tenemos que hacer un login?**
No. La persona ya entró a la plataforma, y su módulo recibe esa sesión. Para saber quién es y qué puede hacer, le
preguntan a la plataforma (ya está hecho en `src/lib/plataforma.js`).

**¿Hay que dibujar el menú y el encabezado?**
No. Los pone la plataforma. Sus páginas solo traen su contenido.

**¿Cómo agregamos una página al menú?**
Agregándola al manifiesto (`src/lib/manifiesto.js`), con su permiso. La plataforma lo lee y la suma al menú.

**¿Podemos tener permisos propios, como uno para sincronizar con ARGOS?**
Es una de las cosas que queremos acordar en el documento formal. Mientras tanto, usen los permisos que ya existen.

**¿Dónde guardamos nuestros datos?**
También va en el documento formal. La idea general: lo que la plataforma ya tiene se lee de la plataforma, y lo propio
de su módulo lo guardan en su espacio.

**¿Qué pasa si nuestro módulo se cae?**
Sus páginas muestran un aviso de que el módulo no responde, y el resto de la plataforma sigue funcionando.

**¿Y si algo de esto no nos sirve?**
Díganlo. Esto es una propuesta, y preferimos cambiarla ahora que descubrirlo en la entrega.
