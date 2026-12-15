# LAB-S1 Heritage

**VITALAB Audio Pro · Instrument Series 001**

Sintetizador sustractivo de 16 voces para macOS en Apple Silicon · AU y VST3

LAB-S1 Heritage reúne dos osciladores, un filtro resonante y un arpegiador en un panel de inspiración analógica. El teclado de 49 teclas permite explorar los sonidos desde la propia interfaz. Con un controlador MIDI, el instrumento responde a la fuerza de la pulsación, al pedal de sustain y al *pitch bend*.

> **Estado del proyecto · 15 de diciembre de 2026**<br>
> La versión 0.1.3 está en pruebas privadas. Este repositorio presenta el instrumento. El código fuente, los instaladores y los binarios aún no están disponibles para descarga pública.

## El panel

| Sección | Controles y alcance |
| --- | --- |
| Osciladores A y B | Seno, triángulo, cuadrada y sierra. Nivel independiente, afinación de ±2 octavas y ajuste fino de ±50 cents. |
| Filtro | Paso bajo resonante de 12 dB por octava con controles de frecuencia de corte y resonancia. |
| Amplitud y salida | Envolvente ADSR, sensibilidad a la pulsación y anchura estéreo. |
| Interpretación | Polifonía de 16 voces, pedal de sustain (CC64), *pitch bend* de ±2 semitonos y botón Panic. |
| Banco de fábrica | 25 programas, cinco de ellos dedicados al arpegiador. |

## Arpegiador

**Latch** mantiene el grupo de notas al soltar las teclas. Al levantar todas las teclas y volver a tocar, el nuevo grupo sustituye al anterior. Así quedan las manos libres para ajustar el filtro o cambiar la articulación desde el panel.

- **Recorrido.** Up, Down, Up/Down, As Played y Random, con una extensión de una a cuatro octavas.
- **Ritmo.** Doce divisiones, ajuste de Swing y Gate del 5 al 100 %. La intensidad puede seguir la pulsación o mantenerse fija.
- **Reloj.** Sincronización con el tempo del DAW o reloj interno de 30 a 300 BPM. La primera nota suena al pulsar la tecla, sin esperar al siguiente punto de la rejilla.

El arpegiador actúa dentro del sintetizador. LAB-S1 recibe MIDI y entrega audio. La secuencia generada no se envía por MIDI a otras pistas.

## Estado de las pruebas

La edición **0.1.2** incorporó el arpegiador. La **0.1.3** actualiza la firma visual del panel y conserva los 28 parámetros, los 25 programas y el formato de estado.

| Prueba de la versión 0.1.3 | Resultado |
| --- | --- |
| Comparación VST3 con 0.1.2 | Los 25 programas produjeron audio idéntico bit a bit en el ensayo a 48 kHz con bloques de 257 muestras. |
| Cambio de programa | En el anfitrión de prueba, el indicador del arpegiador puede mostrar temporalmente el valor anterior al elegir los programas 21 a 25. |
| CTest y Audio Unit | Pasaron ocho de las nueve pruebas de CTest. Falló el registro del componente en el entorno de compilación. Quedan pendientes AUVAL y la prueba en Logic Pro para esta revisión. |

El instrumento se desarrolla de forma independiente de [VitaDAW](https://github.com/sergiodevece/VITADAW). El núcleo de síntesis está escrito en C++20 y la interfaz utiliza JUCE.

---

**VITALAB Audio Pro** · designed by [SerxDev](https://serxdev.org)
