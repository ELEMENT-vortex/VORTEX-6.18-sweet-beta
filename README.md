# VORTEX · Linux 6.18 para Redmi Note 10 Pro (sweet) · betas

Kernel **Linux 6.18** (Android GKI `android17-6.18`) en lugar del 4.14 de siempre. Aquí solo están los archivos para instalar.

> ⚠️ **Es una beta.** Puede no arrancar en tu ROM. Haz antes tu propia copia de **Boot** y **DTBO** en el recovery.

## Descargas

| Tu ROM | Archivo | Estado |
|---|---|---|
| **AOSP** (LineageOS, RR, crDroid, Evolution X, PixelOS…) y ports con **vendor AOSP** | [**VORTEX-618-sweet-1.0-beta9.zip**](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261225/VORTEX-618-sweet-1.0-beta9.zip) | ✅ Probada en un port de ColorOS (Android 17) con vendor AOSP |
| **MIUI, HyperOS** y ports con **vendor de MIUI** | [**VORTEX-618-sweet-1.0-miui-beta2.zip**](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261225/VORTEX-618-sweet-1.0-miui-beta2.zip) | 🧪 **Experimental.** La base ya arranca en HyperOS 4 (Android 17) con vendor de MIUI, con WiFi y señal (con la beta1). La beta2 es esa misma base con más arreglos; falta confirmarla en un teléfono |

> Las betas anteriores siguen en [Releases](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases).

Lo que decide es el **vendor**, no el aspecto del sistema. Si no sabes cuál lleva tu port, pregunta a quien lo hizo.

| Además | |
|---|---|
| [**FinaSU_v2.0.2_33394-release.apk**](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261225/FinaSU_v2.0.2_33394-release.apk) | App de root. Hace falta en las dos versiones |
| [VORTEX-618-sweet-recoger-fallos.zip](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261225/VORTEX-618-sweet-recoger-fallos.zip) | Si no arranca: guarda por qué. No cambia nada del teléfono |
| [test_profundo.sh](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261225/test_profundo.sh) · [test_swet.sh](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261225/test_swet.sh) | Si arranca pero algo falla |
| [SHA256SUMS.txt](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261225/SHA256SUMS.txt) | Huellas para comprobar la descarga |

## Novedades de la 1.0-beta9 (AOSP)

- **Reinicios:** el almacenamiento ya no pierde la alimentación cuando el teléfono duerme, lo que podía reiniciarlo solo al despertar.
- **Memoria:** unos 80 MB más libres, y las apps que llevan una hora sin usarse ocupan bastante menos. Pensado sobre todo para los de **6 GB**; medido en uno de 8 GB y simulando 6 GB.
- **Pantalla siempre encendida (AOD):** la pantalla ya no se queda en negro. Mientras está puesta, el teléfono gasta algo más.
- **Pantalla:** si se cuelga, se recupera sola. Comprobado solo con un fallo provocado.
- **Vídeo 4K y visor de QR:** no salen girados, tampoco a 120 Hz.
- **Auriculares de cable (3,5 mm):** primera versión con sonido por el conector. **Sin probar con unos auriculares reales**: cuéntanos si se oyen y si va el micrófono.
- **Voltajes** de WiFi, sonido, pantalla y almacenamiento iguales a los del kernel de Xiaomi.

## Novedades de la 1.0-miui-beta2 (MIUI, HyperOS)

- **Todo lo de la 1.0-beta9**, incluida la memoria.
- **Lo de la 1.0-beta8 que le faltaba:** el WiFi vuelve solo tras una caída del módem y despierta al teléfono para las notificaciones, vídeos en horizontal girados por hardware, porcentaje de batería más exacto y NoMount de FinaSU integrado.
- **Carga:** se para un servicio de MIUI que repetía un error sin fin.

`recoger-fallos.zip`, `test_swet.sh` y `test_profundo.sh` también se actualizaron: ahora miden la memoria, dicen por qué se cerraron las apps y guardan el motivo de cada apagado. **Descárgalos otra vez.**

## Requisitos

- Redmi Note 10 Pro **sweet** (M2101K6G / M2101K6R). El Pro Max (sweetin) no está probado.
- Bootloader desbloqueado y recovery **OrangeFox** o **TWRP**.
- El root es **FinaSU** y ya va dentro del kernel; solo falta instalar su app. **Usa el APK de aquí (2.0.2) y no lo actualices**: la app tiene que ser de la misma versión que el kernel.
- Si tienes Magisk, desinstálalo antes (app de Magisk → «Restaurar imágenes»).

## Instalar

1. En el recovery, haz copia de seguridad de **Boot** y **DTBO** y guárdala también en el PC.
2. Copia en **Descargas** el zip de tu tipo de ROM y el APK de FinaSU.
3. Recovery → Instalar → el zip → reiniciar. El primer arranque tarda más.
4. Instala la app **FinaSU**. Debe decir *Funcionando · Built-In*.

**Para volver atrás:** restaura tu copia de Boot y DTBO desde el recovery.

## Si no arranca

1. Fíjate dónde se queda: logo de Redmi, animación de la ROM, pantalla negra o bucle.
2. Entra al recovery (encendido + subir volumen).
3. Instala `VORTEX-618-sweet-recoger-fallos.zip`.
4. Restaura tu copia de Boot y DTBO y reinicia.
5. Envía el archivo `VORTEX-fallo-….txt` que deja en Descargas, con el nombre de tu ROM.

## Si arranca pero algo falla

Copia los dos `.sh` en Descargas. En Termux, con root:

```
su -c sh /sdcard/Download/test_profundo.sh "lo que falló"
```

Tarda unos 6 minutos y hace una foto y un vídeo corto. No toques el teléfono hasta que termine. Envía el `test_profundo-….txt` que deja en Descargas.

## Fallos conocidos

- USB con el PC: a veces se pierde la conexión al minuto de arrancar. Vuelve al quitar y poner el cable o al usar otro puerto.
- 1.0-beta8 y anteriores: el teléfono puede reiniciarse solo al despertar, y la pantalla quedarse en negro con el AOD. Corregido en la beta9.
- 1.0-beta7 y anteriores: si el módem se cae, puede seguir cayendo hasta reiniciar el teléfono. Corregido en la beta8.
- 1.0-beta7 y 1.0-miui-beta1: el motor de montaje **NoMount** de FinaSU puede reiniciar el teléfono. Déjalo en Automático (FinaSU → Ajustes → Folk Mount).
- Apps o descargas que se pausan en segundo plano: prueba a desactivar «Suspender ejecución de apps en caché» en Opciones de desarrollador y reinicia.
- Puede calentarse más que el 4.14 con la cámara o la pantalla encendida.
- No funcionan: radio FM y «Ok Google» con la pantalla apagada.
- Llamadas en manos libres: puede haber eco.

FinaSU es de sus autores y se publica con licencia GPL-3.0: [código fuente de la 2.0.2](https://github.com/LyraVoid/FinaSU/tree/v2.0.2).

---

## English

**Linux 6.18** kernel (Android GKI `android17-6.18`) for the Redmi Note 10 Pro (**sweet**). This repository only holds the flashable beta files.

> ⚠️ **Beta.** It may not boot on your ROM. Back up **Boot** and **DTBO** in recovery first.

- **AOSP ROMs and ports with an AOSP vendor:** `VORTEX-618-sweet-1.0-beta9.zip`. Tested on a ColorOS port (Android 17) with an AOSP vendor.
- **MIUI, HyperOS and ports with a MIUI vendor:** `VORTEX-618-sweet-1.0-miui-beta2.zip`. **Experimental:** the base already boots on HyperOS 4 (Android 17) with a MIUI vendor, with Wi-Fi and signal (beta1). Beta2 is the same base with more fixes and still needs to be confirmed on a phone.
- What matters is the **vendor**, not how the system looks.
- **New in beta9 (AOSP):** storage keeps its power during sleep (it could reboot the phone on wake-up); about 80 MB more free RAM and stronger compression for apps idle for an hour, aimed at 6 GB phones; no more black screen with always-on display; a hung panel recovers by itself (tested with a forced fault only); 4K video and QR viewfinder are no longer rotated; first version of 3.5 mm headphone audio (**not tested with real headphones yet**).
- **New in MIUI beta2:** everything in beta9, plus the beta8 changes it was missing (Wi-Fi recovery and wake-up, hardware video rotation, battery level, built-in NoMount) and an endless charging-service error is gone.
- The log scripts and `recoger-fallos.zip` were updated too: download them again.

**Install:** back up Boot and DTBO → recovery (OrangeFox or TWRP) → Install → the zip for your ROM → reboot. Then install `FinaSU_v2.0.2_33394-release.apk`. Root is built into the kernel, so **use this APK version and do not update it**. Remove Magisk first.

**Go back:** restore your Boot and DTBO backup.

**If it does not boot:** note where it stops, enter recovery, flash `VORTEX-618-sweet-recoger-fallos.zip` (it changes nothing), restore your backup, and send the `VORTEX-fallo-….txt` file from Download with your ROM name.
