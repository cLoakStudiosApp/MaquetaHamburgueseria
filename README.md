# MaquetaHamburgueseria

Maqueta web de Lumbre & Miga: portada animada, carta y reserva de mesa.

## Abrirla

    python3 -m http.server 8000

Y entrar en http://localhost:8000. Con doble clic en `index.html` no se ven las animaciones: el navegador bloquea la carga de los vídeos.
Al publicarla hace falta HTTPS por el mismo motivo (WebCodecs).

## Qué cambiar

- Platos, precios, alérgenos, dirección y teléfono: en el HTML de `index.html` (son inventados).
- Horas de reserva y día de cierre: `HORAS` y `CERRADO`, en el script de `index.html`.
- La reserva solo se confirma en pantalla: no se envía ni se guarda.
