# VORTEX · Linux 6.18 para Redmi Note 10 Pro (sweet) · betas

Kernel **Linux 6.18** (Android GKI `android17-6.18`) en lugar del 4.14 de siempre. Aquí solo están los archivos para instalar.

> ⚠️ **Es una beta.** Puede no arrancar en tu ROM. Haz antes tu propia copia de **Boot** y **DTBO** en el recovery.

## Descargas

| Tu ROM | Archivo | Estado |
|---|---|---|
| **AOSP** (LineageOS, RR, crDroid, Evolution X, PixelOS…) y ports con **vendor AOSP** | [**VORTEX-618-sweet-1.0-beta8.zip**](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261224/VORTEX-618-sweet-1.0-beta8.zip) | ✅ Probada en un port de ColorOS (Android 17) con vendor AOSP |
| **MIUI, HyperOS** y ports con **vendor de MIUI** | [**VORTEX-618-sweet-1.0-miui-beta1.zip**](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261224/VORTEX-618-sweet-1.0-miui-beta1.zip) | 🧪 **Experimental: todavía no ha arrancado en ningún teléfono** |

> Las betas anteriores siguen en [Releases](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases).

Lo que decide es el **vendor**, no el aspecto del sistema. Si no sabes cuál lleva tu port, pregunta a quien lo hizo.

| Además | |
|---|---|
| [**FinaSU_v2.0.2_33394-release.apk**](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261224/FinaSU_v2.0.2_33394-release.apk) | App de root. Hace falta en las dos versiones |
| [VORTEX-618-sweet-recoger-fallos.zip](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261224/VORTEX-618-sweet-recoger-fallos.zip) | Si no arranca: guarda por qué. No cambia nada del teléfono |
| [test_profundo.sh](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261224/test_profundo.sh) · [test_swet.sh](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261224/test_swet.sh) | Si arranca pero algo falla |
| [SHA256SUMS.txt](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261224/SHA256SUMS.txt) | Huellas para comprobar la descarga |

## Novedades de la 1.0-beta8 (AOSP)

- **Módem:** ya no se queda cayendo y reiniciándose sin parar, lo que gastaba batería, calentaba y dejaba sin señal.
- **WiFi:** vuelve solo después de una caída del módem.
- **Notificaciones:** llegan por WiFi con la pantalla apagada.
- **Pantalla:** los vídeos en horizontal se giran por hardware y no con la GPU.
- **Batería:** porcentaje más exacto, sin quedarse atascado. Comprobado en simulación.
- **Memoria:** baja de velocidad a frecuencias medias de la CPU. El ahorro está sin medir.
- **Root:** NoMount de FinaSU va integrado para que no reinicie el teléfono. Comprobado en simulación, pendiente de confirmar en un teléfono.
- **Audio:** ya no se reinicia cuando cae el módem.

En los ajustes del teléfono aparece como `1.0-beta8-p8`: es la misma versión.

`recoger-fallos.zip`, `test_swet.sh` y `test_profundo.sh` también se actualizaron: ahora guardan las caídas del módem. Descárgalos otra vez.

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

- USB con el PC: a veces se pierde la conexión al minuto de arrancar. Vuelve al quitar y poner el cable.
- 1.0-beta7 y anteriores: si el módem se cae, puede seguir cayendo hasta reiniciar el teléfono. Corregido en la beta8.
- 1.0-beta7 y 1.0-miui-beta1: el motor de montaje **NoMount** de FinaSU puede reiniciar el teléfono. Déjalo en Automático (FinaSU → Ajustes → Folk Mount).
- Vídeo 4K: puede salir dañado o girado al exportarlo.
- Puede calentarse más que el 4.14 con la cámara o la pantalla encendida.
- No funcionan: auriculares con cable (3,5 mm), radio FM y «Ok Google» con la pantalla apagada.
- Llamadas en manos libres: puede haber eco.

FinaSU es de sus autores y se publica con licencia GPL-3.0: [código fuente de la 2.0.2](https://github.com/LyraVoid/FinaSU/tree/v2.0.2).

---

## English

**Linux 6.18** kernel (Android GKI `android17-6.18`) for the Redmi Note 10 Pro (**sweet**). This repository only holds the flashable beta files.

> ⚠️ **Beta.** It may not boot on your ROM. Back up **Boot** and **DTBO** in recovery first.

- **AOSP ROMs and ports with an AOSP vendor:** `VORTEX-618-sweet-1.0-beta8.zip`. Tested on a ColorOS port (Android 17) with an AOSP vendor.
- **MIUI, HyperOS and ports with a MIUI vendor:** `VORTEX-618-sweet-1.0-miui-beta1.zip`. **Experimental: it has not booted on any phone yet.**
- What matters is the **vendor**, not how the system looks.
- **New in beta8 (AOSP):** no more endless modem restarts; Wi-Fi recovers after a modem crash and wakes the phone for notifications; landscape video is rotated in hardware; more accurate battery level (verified in simulation only); FinaSU NoMount built in (verified in simulation only). It shows up as `1.0-beta8-p8` in Settings. The log scripts and `recoger-fallos.zip` were updated too: download them again.

**Install:** back up Boot and DTBO → recovery (OrangeFox or TWRP) → Install → the zip for your ROM → reboot. Then install `FinaSU_v2.0.2_33394-release.apk`. Root is built into the kernel, so **use this APK version and do not update it**. Remove Magisk first.

**Go back:** restore your Boot and DTBO backup.

**If it does not boot:** note where it stops, enter recovery, flash `VORTEX-618-sweet-recoger-fallos.zip` (it changes nothing), restore your backup, and send the `VORTEX-fallo-….txt` file from Download with your ROM name.
