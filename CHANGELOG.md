# Historial de cambios

Lo que fue llegando a la app. Lo de arriba es lo más nuevo. · [English](CHANGELOG-en.md)

## 1.0.5 — mediciones más precisas

- La subida ya no sale baja cuando el otro equipo es lento.
- La pérdida de paquetes se mide con muchas más muestras. Cuando no se puede medir, el detalle de la prueba muestra «—»; antes decía «-1.0 %».
- La nota de bufferbloat ya no le carga a la red la demora que agrega el propio celular: puede salir mejor que las que tenés guardadas.
- Si la conexión se corta en el medio, la prueba se cancela y te avisa, en vez de guardar un resultado falso.
- La tarjeta «Enlace Wi-Fi» aclara que, si el otro equipo también está por Wi-Fi, se llega a la mitad o menos.

## 1.0.4 — Compartir Lanvio

- «Compartir Lanvio», en Ajustes → General: manda una imagen con lo que hace la app y un mensaje ya armado, con el enlace de Google Play, por WhatsApp, por correo o por la app que elijas. Sale en español o en inglés, según el idioma que uses en Lanvio.

## 1.0.3 — arreglos

- Si Android cerraba Lanvio en segundo plano para liberar memoria, la notificación podía seguir diciendo «Servidor activo» sin que nada contestara. Ahora el servidor vuelve solo.
- Si sacás Lanvio de las apps recientes y la abrís de nuevo, encuentra el servidor que seguía prendido. Antes decía «Apagado» y, al iniciarlo, se quedaba en «Iniciando…».
- «Detener» en la notificación funciona también con la app cerrada.

## 1.0.2 — arreglo

- Si Google Play se actualizaba mientras Lanvio seguía abierta en segundo plano, la compra de Lanvio Pro y «Restaurar compra» podían quedar trabadas hasta reiniciar la app. Ahora Lanvio rehace la conexión con Google Play sola y, si no contesta, te avisa.

## 1.0.1 — arreglos

- Si el celular cambia de red, la dirección y el código QR del servidor se actualizan solos. Antes quedaba la dirección vieja y los otros equipos no podían conectarse.
- En Prueba, «Elegir servidor» aparece centrado.
- Algunos textos del Historial y del servidor que salían en otro idioma ahora siguen el idioma de la app, incluida la fecha del detalle de cada prueba.

## 1.0.0 — primera versión pública

Tu celular o tablet es el servidor y medís desde el navegador de cualquier equipo de tu red, sin instalar nada en la otra punta.

- **Qué mide:** descarga, subida, ping, jitter, pérdida de paquetes y bufferbloat con nota de A a F.
- **Siempre activo:** el servidor sigue respondiendo con la pantalla apagada, con una notificación que muestra la prueba en curso y el último resultado.
- **Historial:** cada prueba queda guardada con el equipo que la hizo, con promedios, gráfico, filtros y exportación a CSV.
- **Página de prueba** en español e inglés, con su ícono para el navegador.
- **Gratis con publicidad** en las pantallas Servidor e Historial, nunca en la página de prueba. **Lanvio Pro**, un pago único, la quita para siempre.
