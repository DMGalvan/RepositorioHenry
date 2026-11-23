# Asistente para el bebé con un Motorola Edge 30

Notas de la conversación (23/11/2026). Fecha estimada de nacimiento: marzo de 2027.

## Punto de partida
- Celular: Motorola Edge 30 sin usar, con la pantalla rota pero todavía visible y usable (con dificultad).
- Idea: convertirlo en un asistente siempre enchufado que ayude con el bebé.

## Preparar el teléfono (una sola vez)
1. Ajustes → Acerca del teléfono → tocar 7 veces "Número de compilación".
2. Opciones de desarrollador → activar **Depuración USB** y **Depuración inalámbrica**.
3. En la PC instalar `scrcpy` (incluye `adb`), conectar por cable y aceptar el aviso en el teléfono. Con `scrcpy` se controla el teléfono desde la PC y la imagen sale limpia.
4. Opciones de desarrollador → **Mantener activo** mientras carga. Quitar el bloqueo de pantalla o dejar un PIN conocido. Desactivar la optimización de batería para Termux.
5. Instalar **Termux** y **Termux:API** desde **F-Droid** (no desde Play Store). Dentro de Termux: `pkg install python termux-api`.

## Funciones previstas
1. **Registro por voz o texto:** tomas, pañales y sueño con la hora ("tomó 90 ml", "cambié pañal"). Consultas como "¿cuándo fue la última toma?".
2. **Recordatorios:** tomas, vitaminas o medicación, vacunas, controles pediátricos.
3. **Resumen para el pediatra:** historial de tomas, sueño y pañales.
4. **Ruido blanco y canciones de cuna** con temporizador.
5. **Detector de llanto** con aviso al otro celular (opcionalmente, monitor de video por WiFi).
6. **Consultas libres** con la API de Claude, aclarando siempre cuándo consultar al pediatra.

## Cronograma
| Cuándo | Qué hacer |
|---|---|
| Diciembre | Configurar el teléfono. Armar el registro (tomas, pañales, sueño). |
| Enero | Recordatorios y resumen para el pediatra. Probar con datos simulados. |
| Febrero | Ruido blanco, detector de llanto y prueba con el teléfono en su lugar definitivo. |
| Marzo | Ya listo antes del nacimiento. Tener un plan B en papel o en el celular normal. |

## Seguridad
- No usarlo como único monitor ni como alarma de seguridad.
- Para dudas de salud (fiebre, respiración, medicación) solo orienta. Decide el pediatra.
- Con la pantalla rota la batería puede estar dañada. Revisar que no esté hinchada. No dejarlo en la cuna ni pegado al bebé. Ponerlo a más de 1 m, ventilado y con un cable de buena calidad. Si se puede, limitar la carga al 80 %.

## Pendiente de decidir
1. ¿Interfaz por **Telegram** (recomendado al principio, más fiable) o por voz? La voz se puede sumar después.
2. ¿Hay API key de Anthropic? Sin ella, el registro y los recordatorios funcionan igual. Solo las consultas libres la necesitan.

## Próximo paso
Escribir la primera versión del registro (tomas, pañales y sueño) para Termux.
