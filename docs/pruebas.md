# Pruebas en la interfaz

Complementan las pruebas automáticas del README. Se ejecutan desde la ventana; la columna *Evidencia* enlaza la captura o el minuto del video.

Fecha: ________

| Caso y responsable | Acción | Resultado esperado | Resultado obtenido | Evidencia |
|---|---|---|---|---|
| P01a, ______ | Nueva partida en Fácil, Intermedio y Avanzado | Tableros 2×4, 4×4 y 4×6 con todos los bloques en «?»; «Parejas · 0 de 4 / 8 / 12» | | |
| P01b, ______ | Voltear dos bloques iguales | Quedan verdes con ✓; intentos +1; parejas +1 | | |
| P01c, ______ | Voltear dos bloques distintos | Se ven un segundo y se ocultan; intentos +1 | | |
| P01d, ______ | Clic dos veces en el mismo bloque | Mensaje «no cuenta como jugada»; intentos sin cambio | | |
| P01e, ______ | Durante la pausa, clic en un tercer bloque | El tercer bloque no se voltea; intentos sin cambio | | |
| P01f, ______ | Con un bloque volteado y durante la pausa, mirar Guardar partida | Deshabilitado; se habilita al quedar listo el siguiente intento | | |
| P01g, ______ | Completar un tablero | «¡Lo lograste! Encontraste las N parejas en X intentos.»; Guardar deshabilitado | | |
| P02, ______ | En Intermedio, encontrar una pareja y fallar un intento; Guardar; anotar posiciones; cerrar la aplicación; reabrir; Continuar partida; completar | Mensaje «Partida guardada…»; tras reabrir: nivel Intermedio, mismos símbolos en las mismas posiciones, la pareja visible, el resto oculto, mismos intentos; se puede completar | | |
| P03a, ______ | Borrar `partida.dat` y pulsar Continuar partida | «No hay una partida guardada. Puedes iniciar una partida nueva.»; Nueva partida funciona | | |
| P03b, ______ | Reemplazar el contenido de `partida.dat` con texto (abrirlo en el Bloc de notas y escribir cualquier cosa) y pulsar Continuar | «El archivo de la partida guardada está dañado o no es válido…»; Nueva partida funciona | | |
