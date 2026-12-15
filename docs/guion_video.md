# Guion del video (breve)

Duración sugerida: 5–7 minutos. **J** = Juan, **A** = Alejandra.

Antes de grabar: borrar `partida.dat` (para mostrar el caso sin archivo) y tener IntelliJ abierto en `Partida.java` y `ArchivoPartida.java`.

## 1. Presentación (J, 20 s)
"Somos Juan Ángel Mavesoy y Alejandra Villota. Este es Bloques de memoria, en JavaFX con MVC."

## 2. Jugar (A, 1 min)
1. Nivel Intermedio → **Nueva partida**: "16 bloques ocultos, 8 parejas".
2. Voltear dos distintos: "se ven un segundo y se ocultan; si hago clic en otro durante la pausa, no pasa nada".
3. Voltear una pareja: "queda en verde con ✓; intentos y parejas suben".
4. Voltear un bloque y señalar que **Guardar partida** está deshabilitado; completar el intento y mostrar que se habilita.

## 3. Guardar, cerrar y reabrir (J, 1,5 min)
1. Pulsar **Guardar partida** → "solo confirma cuando termina bien".
2. Leer en voz alta nivel, intentos, parejas y la posición de la pareja visible.
3. **Cerrar la aplicación** y volver a ejecutarla desde IntelliJ.
4. **Continuar partida** → "mismo nivel, mismos intentos, la pareja en el mismo lugar y el resto oculto".
5. Jugar un par de intentos más para mostrar que sigue normal (opcional: completarla).

## 4. Qué se serializó y cómo se recuperó (J, 1,5 min)
- Mostrar `Partida implements Serializable`: nivel, `List<Bloque>` en orden de posición (cada `Bloque` con símbolo y `emparejado`), intentos y parejas encontradas.
- Mostrar `ArchivoPartida.guardar()`: `ObjectOutputStream` en *try con recursos*, escritura a `partida.dat.tmp` y reemplazo de `partida.dat` solo si todo salió bien.
- Mostrar `ArchivoPartida.cargar()`: `ObjectInputStream`, `instanceof Partida` y `partida.validar()`.
- Mostrar `MemoriaController.iniciarTablero()`: crea un `Button` por bloque en el `GridPane`, en el mismo orden, y `actualizarVista()` muestra los emparejados y oculta el resto.

## 5. Archivos problemáticos (A, 1 min)
1. Cerrar el juego, borrar `partida.dat`, abrir → **Continuar partida** → «No hay una partida guardada…» → **Nueva partida** funciona.
2. Crear `partida.dat` con texto cualquiera → **Continuar partida** → mensaje de archivo dañado → **Nueva partida** funciona.

## 6. Cierre (A, 15 s)
Mostrar las pruebas automáticas en verde (`mvnw test`) y el commit final.
