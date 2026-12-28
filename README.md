# VORTEX · Linux 6.18 para Redmi Note 10 Pro (sweet) · betas

Kernel **Linux 6.18** (Android GKI `android17-6.18`) en lugar del 4.14 de siempre. Aquí solo están los archivos para instalar.

> ⚠️ **Es una beta.** Puede no arrancar en tu ROM. Haz antes tu propia copia de **Boot** y **DTBO** en el recovery.

## Descargas

| Tu ROM | Archivo | Estado |
|---|---|---|
| **AOSP** (LineageOS, RR, crDroid, Evolution X, PixelOS…) y ports con **vendor AOSP** | [**VORTEX-618-sweet-1.0-beta11.zip**](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261228/VORTEX-618-sweet-1.0-beta11.zip) | ✅ Probada en un port de ColorOS (Android 17) con vendor AOSP |
| **MIUI, HyperOS** y ports con **vendor de MIUI** | [**VORTEX-618-sweet-1.0-miui-beta3.zip**](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261227/VORTEX-618-sweet-1.0-miui-beta3.zip) | 🧪 **Experimental.** La base ya arrancó en HyperOS 4 (Android 17) con vendor de MIUI, con la beta1. La beta3 corrige por qué no arrancaba en HyperOS 4.0.100.1; comprobado en un simulador con esa ROM, falta confirmarla en un teléfono. **Todavía no lleva lo nuevo de la beta11** |

> Las betas anteriores siguen en [Releases](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases).

Lo que decide es el **vendor**, no el aspecto del sistema. Si no sabes cuál lleva tu port, pregunta a quien lo hizo.

| Además | |
|---|---|
| [**FinaSU_v2.2.1_33463-release.apk**](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261228/FinaSU_v2.2.1_33463-release.apk) | App de root para la **1.0-beta11** |
| [**FinaSU_v2.0.2_33394-release.apk**](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261227/FinaSU_v2.0.2_33394-release.apk) | App de root para la **1.0-miui-beta3** |
| [VORTEX-618-sweet-recoger-fallos.zip](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261228/VORTEX-618-sweet-recoger-fallos.zip) | Si no arranca: guarda por qué. No cambia nada del teléfono |
| [test_profundo.sh](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261228/test_profundo.sh) · [test_swet.sh](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261228/test_swet.sh) | Si arranca pero algo falla |
| [SHA256SUMS.txt](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261228/SHA256SUMS.txt) | Huellas de la 1.0-beta11 para comprobar la descarga |

## Novedades de la 1.0-beta11 (AOSP)

- **SUSFS v2.4.0** y **FinaSU 2.2.1** dentro del kernel. Instala la app FinaSU de aquí, aunque ya tuvieras una, y **ábrela una vez**.
- **Colores oscuros a 120 Hz:** corregidos. Después de poner 120 Hz, espera 5 segundos y bloquea y desbloquea una vez.
- **Cambiar de Hz:** ya no parpadea al pasar de 60 a 90 ni al subir a 120.
- **Vídeos:** ya no se rompen al salir de la app y volver.
- **Batería:** el porcentaje ya no baja de más tras un uso fuerte.
- **Líneas oscuras al bloquear la pantalla:** arreglo añadido. **Falta que lo confirmes.**
- **Auriculares de cable (3,5 mm) y pantallas táctiles de recambio:** más arreglos. **Falta que los confirmes.**
- **Instalador, `recoger-fallos.zip` y los `.sh`:** en español y en inglés, y explican cada paso. **Descárgalos otra vez.**

## Novedades de la 1.0-miui-beta3 (MIUI, HyperOS)

- **Todo lo de la [1.0-beta10](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/tag/beta-20261227).**
- **HyperOS 4.0.100.1:** corregido el fallo del instalador que le impedía arrancar. Al instalar debe decir «Esta ROM pide SELinux permisivo: se respeta».

## Requisitos

- Redmi Note 10 Pro **sweet** (M2101K6G / M2101K6R). El Pro Max (sweetin) no está probado.
- Bootloader desbloqueado y recovery **OrangeFox** o **TWRP**.
- El root es **FinaSU** y ya va dentro del kernel; solo falta instalar su app. **Usa el APK de aquí y no lo actualices**: 2.2.1 con la beta11 y 2.0.2 con la MIUI beta3. La app tiene que ser de la misma versión que el kernel.
- Si tienes Magisk, desinstálalo antes (app de Magisk → «Restaurar imágenes»).

## Instalar

1. En el recovery, haz copia de seguridad de **Boot** y **DTBO** y guárdala también en el PC.
2. Copia en **Descargas** el zip de tu tipo de ROM y el APK de FinaSU.
3. Recovery → Instalar → el zip → reiniciar. **Espera 5 minutos sin tocar nada**: el logo puede tardar.
4. Instala la app **FinaSU** y ábrela una vez. Debe decir *Funcionando · Built-In*.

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

- **Cuelgues y reinicios:** algunos teléfonos todavía pueden congelarse o reiniciarse solos, jugando o con la pantalla apagada. Es lo principal que buscamos. Si se queda congelado, mantén **encendido** unos 7 segundos. Después envía el archivo más reciente de `Descargas/VORTEX-cajanegra/` y di si llevabas el **Bluetooth** encendido y si estaba **cargando**.
- Al salir de 120 Hz puede verse un parpadeo breve. Es el cambio de color de la pantalla.
- 1.0-beta10 y 1.0-miui-beta3: colores oscuros a 120 Hz, vídeos que se rompen al volver a la app y porcentaje de batería que baja de más. Corregido en la beta11.
- 1.0-miui-beta2: no arranca en HyperOS 4.0.100.1. Corregido en la beta3.
- USB con el PC: a veces se pierde la conexión al minuto de arrancar. Vuelve al quitar y poner el cable o al usar otro puerto.
- 1.0-beta8 y anteriores: la pantalla puede quedarse en negro con el AOD. Corregido en la beta9.
- 1.0-beta7 y anteriores: si el módem se cae, puede seguir cayendo hasta reiniciar el teléfono. Corregido en la beta8.
- 1.0-beta7 y 1.0-miui-beta1: el motor de montaje **NoMount** de FinaSU puede reiniciar el teléfono. Déjalo en Automático (FinaSU → Ajustes → Folk Mount).
- Apps o descargas que se pausan en segundo plano: prueba a desactivar «Suspender ejecución de apps en caché» en Opciones de desarrollador y reinicia.
- Puede calentarse más que el 4.14 con la cámara o la pantalla encendida.
- No funcionan: radio FM y «Ok Google» con la pantalla apagada.
- Llamadas en manos libres: puede haber eco.

FinaSU es de sus autores y se publica con licencia GPL-3.0: código fuente de la [2.2.1](https://github.com/LyraVoid/FinaSU/tree/v2.2.1) y de la [2.0.2](https://github.com/LyraVoid/FinaSU/tree/v2.0.2).

---

## English

**Linux 6.18** kernel (Android GKI `android17-6.18`) for the Redmi Note 10 Pro (**sweet**). This repository only holds the flashable beta files.

> ⚠️ **Beta.** It may not boot on your ROM. Back up **Boot** and **DTBO** in recovery first.

- **AOSP ROMs and ports with an AOSP vendor:** [`VORTEX-618-sweet-1.0-beta11.zip`](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261228/VORTEX-618-sweet-1.0-beta11.zip). Tested on a ColorOS port (Android 17) with an AOSP vendor.
- **MIUI, HyperOS and ports with a MIUI vendor:** [`VORTEX-618-sweet-1.0-miui-beta3.zip`](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261227/VORTEX-618-sweet-1.0-miui-beta3.zip). **Experimental, without the beta11 changes yet:** the base has booted on HyperOS 4 (Android 17) with a MIUI vendor (beta1). Beta3 fixes why it did not boot on HyperOS 4.0.100.1; checked in a simulator with that ROM, still to be confirmed on a phone.
- What matters is the **vendor**, not how the system looks.
- **New in beta11 (AOSP):**
  - SUSFS v2.4.0 and FinaSU 2.2.1 built in. Install the FinaSU app from here, even if you already had one, and open it once.
  - Dark colours at 120 Hz fixed. After switching to 120 Hz, wait 5 seconds, then lock and unlock once.
  - No more flicker when going from 60 to 90 Hz or up to 120 Hz.
  - Videos no longer break when you leave the app and come back.
  - Battery percentage no longer drops too much after heavy use.
  - Dark lines when locking the screen, 3.5 mm headphones and replacement touch screens: fixes added, please confirm.
  - Installer, log zip and scripts now in English, explaining each step.
- **New in MIUI beta3:** everything in [beta10](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/tag/beta-20261227), plus the installer bug that stopped HyperOS 4.0.100.1 from booting. The installer must say «Esta ROM pide SELinux permisivo: se respeta».
- The log scripts and `recoger-fallos.zip` were updated too: download them again.

**Install:** back up Boot and DTBO → recovery (OrangeFox or TWRP) → Install → the zip for your ROM → reboot and wait 5 minutes. Then install the FinaSU app and open it once: [`FinaSU_v2.2.1_33463-release.apk`](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261228/FinaSU_v2.2.1_33463-release.apk) for beta11, [`FinaSU_v2.0.2_33394-release.apk`](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261227/FinaSU_v2.0.2_33394-release.apk) for MIUI beta3. Root is built into the kernel, so **use the matching APK and do not update it**. Remove Magisk first.

**Go back:** restore your Boot and DTBO backup.

**If it does not boot:** note where it stops, enter recovery, flash `VORTEX-618-sweet-recoger-fallos.zip` (it changes nothing), restore your backup, and send the `VORTEX-fallo-….txt` file from Download with your ROM name.

**Known issues**

- **Hangs and reboots:** some phones can still freeze or reboot by themselves, while gaming or with the screen off. If it stays frozen, hold **power** for about 7 seconds. Then send the newest file from `Download/VORTEX-cajanegra/` and tell us whether **Bluetooth** was on and whether it was **charging**.
- Leaving 120 Hz may show one short flicker: the panel is changing its colours.
- USB to a PC may drop about a minute after booting. Replug the cable or use another port.
- It can run warmer than the 4.14 kernel with the camera or the screen on.
- Not working: FM radio and "Ok Google" with the screen off. Speakerphone calls may have echo.
- If apps or downloads pause in the background, turn off "Suspend execution for cached apps" in Developer options and reboot.
