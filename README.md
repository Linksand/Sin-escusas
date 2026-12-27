# SinExcusas v1.3 (Android / Kotlin)

Aplicación nativa **100% offline** de disciplina extrema para calistenia en casa enfocada en postura (espalda/joroba).

## Novedades v1.3
- **Música de fondo en bucle (60+ min):** Incluye la pista base optimizada `musica_fondo_base.mp3` (~38 min, `17.5 MB`, 64 kbps mono) que se repite automáticamente para cubrir toda la hora.
- **Sube tu propia música (`.mp3` / `.m4a` / `.wav`):** Selector en *Configuración* (se copia al almacenamiento interno para seguir funcionando 100% offline), interruptor ON/OFF y control de volumen independiente (`0%–100%`).
- **Mezcla inteligente (ducking + pausa):** La música suena solo en **TRABAJO**, **DESCANSO** y enfriamiento; **baja al 14% automáticamente** mientras hablan las voces de la app y **se pausa por completo** en **GRACIA (10 s)** y **SIRENA**.

## Novedades v1.2
- **Amplificador de voz integrado (`LoudnessEnhancer`) + MP3 amplificados (~+12 dB):**
  - Las 31 voces en `res/raw/` fueron procesadas con compresor + normalización + limitador (picos a `0.0 dB`).
  - Slider de **+0 a +15 dB extra** en *Configuración* con botón de prueba inmediata.
  - Corrige el enrutamiento de audio: usa `MODE_NORMAL + USAGE_ALARM` (altavoz inferior a máxima potencia) y solo activa `MODE_IN_COMMUNICATION` cuando hay audífonos/BT conectados.
- **Bloqueo Kiosko mucho más estricto:**
  - `startLockTask()` (fijación de pantalla) + soporte opcional de **Device Owner** (`SinExcusasDeviceAdmin`).
  - `KioskAccessibilityService` con `onKeyEvent()` consumiendo `HOME`, `APP_SWITCH` (Ventanas), `VOLUME_DOWN` y `VOLUME_MUTE`, más rebote inmediato con `moveTaskToFront` y `PendingIntent`.
  - `OverlayBlocker` de `68 dp` arriba para bloquear la cortina y pop-ups (*heads-up*).
  - **Modo No Molestar** automático (permiso 6) para silenciar pop-ups de otras apps permitiendo llamadas.
- **Reglas estrictas de entrenamiento (imposible terminar en 3 minutos):**
  - Botón **BLOQUEADO** durante todo el tiempo de **TRABAJO** (ej. 1:30).
  - En **DESCANSO** sí puedes adelantar o descansar.
  - **10 s de gracia** → sirena en bucle + voz amplificada si no confirmas.
  - **Bloqueo mínimo de 60 minutos reales:** aunque termines los ejercicios antes, la pantalla sigue bloqueada en fase tranquila de enfriamiento/reflexión hasta cumplir la hora.
- **Asistente inicial:** Al abrir la app por primera vez, pide la hora diaria y si empieza hoy o mañana, mostrando siempre `Próxima alarma` claramente.

## Modo Kiosko Absoluto (Opcional, ya que tienes Depuración USB)
Con el APK instalado y el móvil conectado al PC:
```powershell
adb shell dpm set-device-owner com.sinexcusas.app/.kiosk.SinExcusasDeviceAdmin
```
*(Android exige no tener cuentas sincronizadas temporalmente para asignar Device Owner; si no quieres hacerlo, la app igual funciona con Accesibilidad + Overlay + Fijación de pantalla.)*

## Salida de emergencia oculta
- Mantén presionada la **esquina superior izquierda (justo debajo del borde superior, ~74 dp abajo) durante 4 segundos**.
- Clave maestra por defecto: `SINEXCUSAS-EMERGENCIA-2027`.
