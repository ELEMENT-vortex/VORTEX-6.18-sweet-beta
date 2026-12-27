# VORTEX · Linux 6.18 para Redmi Note 10 Pro (sweet) · betas

Kernel **Linux 6.18** (Android GKI `android17-6.18`) en lugar del 4.14 de siempre. Aquí solo están los archivos para instalar.

> ⚠️ **Es una beta.** Puede no arrancar en tu ROM. Haz antes tu propia copia de **Boot** y **DTBO** en el recovery.

## Descargas

| Tu ROM | Archivo | Estado |
|---|---|---|
| **AOSP** (LineageOS, RR, crDroid, Evolution X, PixelOS…) y ports con **vendor AOSP** | [**VORTEX-618-sweet-1.0-beta10.zip**](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261227/VORTEX-618-sweet-1.0-beta10.zip) | ✅ Probada en un port de ColorOS (Android 17) con vendor AOSP |
| **MIUI, HyperOS** y ports con **vendor de MIUI** | [**VORTEX-618-sweet-1.0-miui-beta3.zip**](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261227/VORTEX-618-sweet-1.0-miui-beta3.zip) | 🧪 **Experimental.** La base ya arrancó en HyperOS 4 (Android 17) con vendor de MIUI, con la beta1. La beta3 corrige por qué no arrancaba en HyperOS 4.0.100.1; comprobado en un simulador con esa ROM, falta confirmarla en un teléfono |

> Las betas anteriores siguen en [Releases](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases).

Lo que decide es el **vendor**, no el aspecto del sistema. Si no sabes cuál lleva tu port, pregunta a quien lo hizo.

| Además | |
|---|---|
| [**FinaSU_v2.0.2_33394-release.apk**](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261227/FinaSU_v2.0.2_33394-release.apk) | App de root. Hace falta en las dos versiones |
| [VORTEX-618-sweet-recoger-fallos.zip](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261227/VORTEX-618-sweet-recoger-fallos.zip) | Si no arranca: guarda por qué. No cambia nada del teléfono |
| [test_profundo.sh](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261227/test_profundo.sh) · [test_swet.sh](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261227/test_swet.sh) | Si arranca pero algo falla |
| [SHA256SUMS.txt](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261227/SHA256SUMS.txt) | Huellas para comprobar la descarga |

## Novedades de la 1.0-beta10 (AOSP)

- **Almacenamiento más rápido:** la memoria interna lee a unos **395 MB/s**; antes, a 236 (medido en nuestro teléfono). Usa las mismas velocidades que el kernel de Xiaomi.
- **Fallos al dormir:** corregidos tres, en los datos móviles (podía colgar el teléfono), los auriculares y los vídeos en pausa.
- **Si el kernel se cuelga, el teléfono se reinicia solo** (como mucho en un minuto) y casi siempre deja escrito qué falló en `Descargas/VORTEX-cajanegra/`. Antes se quedaba congelado o no dejaba rastro.
- **MicroSD y memoria interna:** reintentan al despertar si no contestan a la primera. **Cuéntanos** si la tarjeta sigue ahí después de una noche.
- **Auriculares de cable (3,5 mm):** corregidos el volumen (saturaba) y unos cortes de 1 o 2 segundos. **Falta confirmarlo con más auriculares:** cuéntanos cómo se oyen y si va el micrófono.
- **Más fluido al tocar:** la gráfica sube antes al empezar cada gesto.
- **Más ROMs:** el instalador respeta las que necesitan SELinux permisivo, y el kernel acepta opciones antiguas de `/data` que impedían arrancar.
- **Informes más privados:** ya no llevan el número de serie ni la dirección completa del router.

## Novedades de la 1.0-miui-beta3 (MIUI, HyperOS)

- **Todo lo de la 1.0-beta10.**
- **HyperOS 4.0.100.1:** corregido el fallo del instalador que le impedía arrancar. Al instalar debe decir «Esta ROM pide SELinux permisivo: se respeta».

`recoger-fallos.zip`, `test_swet.sh` y `test_profundo.sh` también cambiaron. **Descárgalos otra vez.**

## Requisitos

- Redmi Note 10 Pro **sweet** (M2101K6G / M2101K6R). El Pro Max (sweetin) no está probado.
- Bootloader desbloqueado y recovery **OrangeFox** o **TWRP**.
- El root es **FinaSU** y ya va dentro del kernel; solo falta instalar su app. **Usa el APK de aquí (2.0.2) y no lo actualices**: la app tiene que ser de la misma versión que el kernel.
- Si tienes Magisk, desinstálalo antes (app de Magisk → «Restaurar imágenes»).

## Instalar

1. En el recovery, haz copia de seguridad de **Boot** y **DTBO** y guárdala también en el PC.
2. Copia en **Descargas** el zip de tu tipo de ROM y el APK de FinaSU.
3. Recovery → Instalar → el zip → reiniciar. **Espera 5 minutos sin tocar nada**: el logo puede tardar.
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

- **Cuelgues y reinicios:** algunos teléfonos todavía pueden congelarse o reiniciarse solos, jugando o con la pantalla apagada. Es lo principal que buscamos. Si se queda congelado, mantén **encendido** unos 7 segundos. Después envía el archivo más reciente de `Descargas/VORTEX-cajanegra/` y di si llevabas el **Bluetooth** encendido y si estaba **cargando**.
- 1.0-miui-beta2: no arranca en HyperOS 4.0.100.1. Corregido en la beta3.
- USB con el PC: a veces se pierde la conexión al minuto de arrancar. Vuelve al quitar y poner el cable o al usar otro puerto.
- 1.0-beta8 y anteriores: la pantalla puede quedarse en negro con el AOD. Corregido en la beta9.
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

- **AOSP ROMs and ports with an AOSP vendor:** `VORTEX-618-sweet-1.0-beta10.zip`. Tested on a ColorOS port (Android 17) with an AOSP vendor.
- **MIUI, HyperOS and ports with a MIUI vendor:** `VORTEX-618-sweet-1.0-miui-beta3.zip`. **Experimental:** the base has booted on HyperOS 4 (Android 17) with a MIUI vendor (beta1). Beta3 fixes why it did not boot on HyperOS 4.0.100.1; checked in a simulator with that ROM, still to be confirmed on a phone.
- What matters is the **vendor**, not how the system looks.
- **New in beta10 (AOSP):** faster internal storage (about 395 MB/s reads, up from 236 on our phone); three faults while going to sleep fixed: mobile data (it could hang the phone), headphones and paused video; if the kernel hangs, the phone now reboots by itself within a minute and usually saves the reason in `Download/VORTEX-cajanegra/`; microSD and storage retry on wake-up; 3.5 mm headphone volume and dropouts fixed (please confirm with your headphones); quicker GPU response to touch; support for ROMs that need permissive SELinux.
- **New in MIUI beta3:** everything in beta10, plus the installer bug that stopped HyperOS 4.0.100.1 from booting. The installer must say «Esta ROM pide SELinux permisivo: se respeta».
- The log scripts and `recoger-fallos.zip` were updated too: download them again.

**Install:** back up Boot and DTBO → recovery (OrangeFox or TWRP) → Install → the zip for your ROM → reboot and wait 5 minutes. Then install `FinaSU_v2.0.2_33394-release.apk`. Root is built into the kernel, so **use this APK version and do not update it**. Remove Magisk first.

**Go back:** restore your Boot and DTBO backup.

**If it does not boot:** note where it stops, enter recovery, flash `VORTEX-618-sweet-recoger-fallos.zip` (it changes nothing), restore your backup, and send the `VORTEX-fallo-….txt` file from Download with your ROM name.

**Known issues**

- **Hangs and reboots:** some phones can still freeze or reboot by themselves, while gaming or with the screen off. If it stays frozen, hold **power** for about 7 seconds. Then send the newest file from `Download/VORTEX-cajanegra/` and tell us whether **Bluetooth** was on and whether it was **charging**.
- USB to a PC may drop about a minute after booting. Replug the cable or use another port.
- It can run warmer than the 4.14 kernel with the camera or the screen on.
- Not working: FM radio and "Ok Google" with the screen off. Speakerphone calls may have echo.
- If apps or downloads pause in the background, turn off "Suspend execution for cached apps" in Developer options and reboot.
