# Pulso · Piano desde cero

Web app de un curso de piano de 24 semanas: panel de progreso, clase 1 guiada, biblioteca de partituras de dominio público, metrónomo, temporizador de práctica y diario.

- Escucha el piano con el micrófono (también en iPad) o por MIDI (USB o WIDI Uhost) en Chrome/Edge.
- Sitio estático: `index.html` sin dependencias ni paso de compilación. En Vercel, framework «Other».
- El progreso se guarda en el navegador (localStorage).
- PWA: se instala en iPad, móvil u ordenador (manifest + service worker, funciona sin conexión). Imagen para compartir: og.png (1200×630).
