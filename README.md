# VORTEX · Linux 6.18 para Redmi Note 10 Pro (sweet) · betas

Kernel **Linux 6.18** (Android GKI `android17-6.18`) en lugar del 4.14 de siempre. Aquí solo están los archivos para instalar.

> ⚠️ **Es una beta.** Puede no arrancar en tu ROM. Haz antes tu propia copia de **Boot** y **DTBO** en el recovery.

## Descargas

| Tu ROM | Archivo | Estado |
|---|---|---|
| **AOSP** (LineageOS, RR, crDroid, Evolution X, PixelOS…) y ports con **vendor AOSP** | [**VORTEX-618-sweet-1.0-beta15.zip**](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20270102/VORTEX-618-sweet-1.0-beta15.zip) | ✅ Instalada y probada en un port de ColorOS (Android 17) con vendor AOSP |
| **MIUI, HyperOS** y ports con **vendor de MIUI** | [**VORTEX-618-sweet-1.0-miui-beta4.zip**](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261228/VORTEX-618-sweet-1.0-miui-beta4.zip) | 🧪 **Experimental.** La base ya arrancó en HyperOS 4 (Android 17) con vendor de MIUI, con la beta1. La beta4 lleva el mismo kernel que la 1.0-beta11; comprobada en un simulador con HyperOS 4.0.100.1, falta confirmarla en un teléfono |

> Las betas anteriores siguen en [Releases](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases).

Lo que decide es el **vendor**, no el aspecto del sistema. Si no sabes cuál lleva tu port, pregunta a quien lo hizo.

| Además | |
|---|---|
| [**FinaSU_v2.2.1_33463-release.apk**](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20270102/FinaSU_v2.2.1_33463-release.apk) | App de root. Hace falta en las dos versiones |
| [**VORTEX-Hz-1.5.apk**](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20270102/VORTEX-Hz-1.5.apk) | Hz, color de la pantalla, bypass de carga e informe para el grupo sin Termux. En español, inglés e indonesio. Necesita root. Para ROMs AOSP y ColorOS |
| [VORTEX-618-sweet-recoger-fallos.zip](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20270102/VORTEX-618-sweet-recoger-fallos.zip) | Si no arranca: guarda por qué. No cambia nada del teléfono |
| [test_profundo.sh](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20270102/test_profundo.sh) · [test_swet.sh](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20270102/test_swet.sh) | Si arranca pero algo falla: el informe desde Termux |
| [SHA256SUMS.txt](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20270102/SHA256SUMS.txt) | Huellas para comprobar la descarga |

## Novedades de la 1.0-beta15 (AOSP)

Todos los cambios desde la 1.0-beta14. La versión de MIUI todavía no los lleva.

- **Auriculares de 3,5 mm:** el teléfono ya los reconoce aunque los enchufes sin nada sonando o los metas despacio. Probado en nuestro teléfono.
- **Altavoces, coche o cascos con amplificador por el jack:** ahora el sonido sale por ellos. **Falta que lo confirmes.**
- **Llamadas sin sonido:** después de sacar los auriculares, el teléfono podía creer que seguían puestos. Corregido. **Falta que lo confirmes** con una llamada normal y otra de WhatsApp después de sacarlos.
- **Colores a 120 Hz:** corregidos los tonos oscuros para que se parezcan a los de 60 Hz.
- **App VORTEX Hz 1.5, sin destellos:** con «Color de la pantalla» → «Sin destellos», la pantalla no da un destello al cambiar de Hz. Si en tu panel no se ve igual, «Ajustar a mi pantalla» cambia 60, 90 y 120 Hz por separado y se queda guardado.
- **App VORTEX Hz 1.5, interfaz nueva:** a pantalla completa, con el bypass de carga también dentro de la app, y en **español, inglés e indonesio** (el idioma se elige en Android 13 o posterior). Dinos si algo se ve mal en tu teléfono.
- **`test_swet.sh` y `test_profundo.sh`:** el informe añade tu ajuste de color. Descárgalos otra vez.

⚠️ **ColorOS 17.0.2:** apaga **Dolby** antes de enchufar los auriculares. Con Dolby encendido el sonido se corta; es un fallo del port, no del kernel.

## Novedades de la 1.0-beta14 (AOSP)

Todos los cambios desde la 1.0-beta13. La versión de MIUI todavía no los lleva.

- **Más rápido:** compilado con el perfil de optimización de Google. Gana a la 1.0-beta13 en nuestras 12 pruebas de velocidad.
- **Bypass de carga:** con el cable puesto, el teléfono se alimenta del cargador y la batería ni carga ni se gasta. Se quita solo al desenchufar. **Falta saber si calienta menos jugando:** pruébalo y cuéntanos.
- **App VORTEX Hz 1.4:** botones de **60/90/120 Hz** y de **bypass** para el centro de control, y **«Informe para el grupo»**, que crea el `.txt` y lo envía sin usar Termux. Necesita root. En una ROM AOSP aún no se ha probado: dinos si te va.
- **Menos consumo:** un 9 % menos al mover la pantalla en nuestra prueba, y el servicio de sonido ya no gasta procesador en segundo plano.
- **Sensor de proximidad en ColorOS 17.0.2:** no daba datos. Corregido. **Falta que lo confirmes** con una llamada normal y otra de WhatsApp: mira que la pantalla se apague y que se oiga por los dos lados.
- **Teléfonos de 6 GB:** si la «Ampliación de RAM» de tu ROM deja menos memoria comprimida que VORTEX, se añade la que falta. **Falta que lo confirmes.**
- **`test_swet.sh` y `test_profundo.sh`:** el informe añade el bypass, el sensor de proximidad y la memoria ampliada. Descárgalos otra vez.

## Novedades de la 1.0-beta13 (AOSP)

Todos los cambios desde la 1.0-beta12. La versión de MIUI todavía no los lleva.

- **Pantalla en llamadas:** en ports de ColorOS como el nuestro no se apagaba al acercar el teléfono a la oreja, porque la ROM no encontraba en el kernel si había una llamada. En nuestras pruebas el sensor ya se enciende. **Falta que lo confirmes** con una llamada normal y otra de WhatsApp: mira que la pantalla se apague y que se oiga por los dos lados.
- **Cargar con el teléfono apagado:** en algunas ROMs salía una batería con «?» y el teléfono se reiniciaba una y otra vez. Corregido. **Falta que lo confirmes.**
- **Colores a 120 Hz:** vuelven los de fábrica del panel, sin el tono verdoso que se veía en algunas pantallas.
- **Vídeo:** posible arreglo para cuando deja de reproducir o grabar hasta reiniciar. Si te vuelve a pasar, el registro guarda más datos.
- **Fluidez:** menos tirones en ROMs como crDroid.
- **Carga rápida QC3:** admite más corriente, solo con la batería por debajo de 36 °C.
- **Táctil FocalTech de recambio:** ajuste para que responda siempre al encender la pantalla. **Falta que lo confirmes.**
- **Base:** Linux 6.18.70.
- **`test_swet.sh` y `test_profundo.sh`:** avisan si el vídeo se atascó y si tu teléfono lleva otro chip de carga. Descárgalos otra vez.

## Novedades de la 1.0-beta12 (AOSP)

Todos los cambios desde la 1.0-beta11. La versión de MIUI todavía no los lleva.

- **Llamadas por la SIM 2:** antes quedaban mudas en los dos lados; faltaba su canal de voz. **Falta que lo confirmes** con una llamada por cada SIM.
- **MicroSD:** las tarjetas rápidas (UHS-I) van mucho más rápido: en nuestro teléfono, de 21 MB/s a entre 50 y 88. Si una tarjeta da errores, el kernel vuelve solo a la velocidad de antes.
- **Colores a 90 y 120 Hz:** casi iguales que a 60, también con poco brillo. Ya no hay que esperar 5 segundos ni bloquear la pantalla. Dinos si en la tuya se ven bien.
- **Si el kernel falla:** el teléfono se reinicia en más casos en vez de quedarse congelado, y guarda más datos de lo que pasó.
- **`test_swet.sh` y `test_profundo.sh`:** el informe añade cómo acabaron los últimos arranques, el reposo, la batería, el calor y qué retrasa el encendido. Descárgalos otra vez.

## Novedades de la 1.0-beta11 (AOSP) y la 1.0-miui-beta4 (MIUI, HyperOS)

Las dos llevan el mismo kernel. Todos los cambios desde la 1.0-beta10:

- **Vídeo:** ya no se rompe al salir de la app y volver. La memoria que usa se limpia como en el kernel 4.14.
- **Cámara:** el mismo arreglo de memoria; podía usar medidas viejas de luz y enfoque.
- **Colores oscuros a 120 Hz:** corregidos. Después de poner 120 Hz, espera 5 segundos y bloquea y desbloquea una vez.
- **Cambiar de Hz:** ya no parpadea al pasar de 60 a 90 ni al subir a 120.
- **Líneas oscuras al bloquear la pantalla:** arreglo añadido. **Falta que lo confirmes.**
- **Batería:** el porcentaje ya no baja de más justo después de un uso fuerte.
- **Auriculares de cable (3,5 mm):** quitada la protección que los dejaba mudos. **Falta que lo confirmes.**
- **Pantallas táctiles de recambio:** si el chip no contesta, se reinicia, y se aceptan otros modelos. **Falta que lo confirmes.**
- **Estabilidad:** corregido un cuelgue posible en las líneas que comparten los dos chips táctiles.
- **Root:** **SUSFS v2.4.0** y **FinaSU 2.2.1** dentro del kernel. Corrige órdenes de root que en la 2.0.2 estaban cambiadas. Instala la app FinaSU de aquí, aunque ya tuvieras una, y **ábrela una vez**.
- **Instalador, `recoger-fallos.zip` y los `.sh`:** en español y en inglés, y explican cada paso. **Los `.sh` y `recoger-fallos.zip` se actualizaron el 30 de diciembre: descárgalos otra vez.** El informe añade ahora cómo acabaron los últimos arranques, el reposo, la batería, el calor y qué retrasa el encendido, y avisa si va a salir incompleto. Los zips del kernel son los mismos.

En HyperOS 4.0.100.1, al instalar debe decir «Esta ROM pide SELinux permisivo: se respeta».

## Requisitos

- Redmi Note 10 Pro **sweet** (M2101K6G / M2101K6R). El Pro Max (sweetin) no está probado.
- Bootloader desbloqueado y recovery **OrangeFox** o **TWRP**.
- El root es **FinaSU** y ya va dentro del kernel; solo falta instalar su app. **Usa el APK de aquí (2.2.1) y no lo actualices**: la app tiene que ser de la misma versión que el kernel.
- Si tienes Magisk, desinstálalo antes (app de Magisk → «Restaurar imágenes»).

## Instalar

1. En el recovery, haz copia de seguridad de **Boot** y **DTBO** y guárdala también en el PC.
2. Copia en **Descargas** el zip de tu tipo de ROM y el APK de FinaSU.
3. Recovery → Instalar → el zip → reiniciar. **Espera 5 minutos sin tocar nada**: el logo puede tardar.
4. Instala la app **FinaSU** y ábrela una vez. Debe decir *Funcionando · Built-In*.

**Para volver atrás:** restaura tu copia de Boot y DTBO desde el recovery.

## Si no arranca

1. Después de instalar VORTEX, reinicia y **espera 5 minutos**, aunque siga en el logo. Si no lo dejas arrancar primero, el archivo sale vacío.
2. Fíjate dónde se queda: logo de Redmi, animación de la ROM, pantalla negra o bucle.
3. Entra al recovery (encendido + subir volumen).
4. Instala `VORTEX-618-sweet-recoger-fallos.zip` **antes** de restaurar nada.
5. Restaura tu copia de Boot y DTBO y reinicia.
6. Envía el archivo `VORTEX-fallo-….txt` que deja en Descargas, con el nombre de tu ROM, al [grupo](https://t.me/VortexKernelSweet), en el tema **Bug reports**.

Si en el recovery dice que el intento duró pocos segundos y lo apagaste tú, repite desde el paso 1.

## Si arranca pero algo falla

**Lo más fácil:** app **VORTEX Hz** → «Informe para el grupo» → «Crear informe» → «Enviar informe». Tarda 1 o 2 minutos.

**Prueba profunda**, si falla la cámara, el vídeo, el WiFi o la batería: copia los dos `.sh` en Descargas. En Termux, con root:

```
su -c sh /sdcard/Download/test_profundo.sh "lo que falló"
```

Tarda unos 6 minutos y hace una foto y un vídeo corto. No toques el teléfono hasta que termine. Envía el `test_profundo-….txt` que deja en Descargas al [grupo](https://t.me/VortexKernelSweet), en el tema **Bug reports**. Si el teléfono acaba de encenderse, el script espera solo hasta 3 minutos.

## Fallos conocidos

- **Cuelgues y reinicios:** algunos teléfonos todavía pueden congelarse o reiniciarse solos, jugando o con la pantalla apagada. Es lo principal que buscamos. Si se queda congelado, mantén **encendido** unos 7 segundos. Después envía el archivo más reciente de `Descargas/VORTEX-cajanegra/` y di si llevabas el **Bluetooth** encendido y si estaba **cargando**.
- **ColorOS 17.0.2, auriculares con Dolby:** con Dolby encendido el sonido se corta y los vídeos se quedan cargando. Es un fallo del port: apaga Dolby antes de enchufarlos.
- **1.0-beta14 y anteriores:** los auriculares pueden no reconocerse si los enchufas sin nada sonando, y después de sacarlos las llamadas pueden quedarse sin sonido. Corregido en la 1.0-beta15; lo de las llamadas, a falta de confirmarlo.
- **1.0-beta13 y anteriores:** en ColorOS 17.0.2 el sensor de proximidad no da datos y la pantalla no se apaga en las llamadas. Corregido en la 1.0-beta14, a falta de confirmarlo.
- **1.0-beta12 y anteriores:** en ports de ColorOS la pantalla no se apaga en las llamadas; en algunas ROMs, al cargar apagado sale una batería con «?»; y los colores a 120 Hz pueden verse verdosos. Corregido en la 1.0-beta13, a falta de confirmar las llamadas y la carga.
- **1.0-beta11 y 1.0-miui-beta4:** las llamadas por la SIM 2 quedan mudas, los colores a 120 Hz pueden verse algo más oscuros o marrones y al salir de 120 Hz puede verse un parpadeo breve. Corregido en la 1.0-beta12; lo de la SIM 2, a falta de confirmarlo.
- 1.0-beta10 y 1.0-miui-beta3: colores oscuros a 120 Hz, vídeos que se rompen al volver a la app y porcentaje de batería que baja de más. Corregido en la 1.0-beta11 y la 1.0-miui-beta4.
- 1.0-miui-beta2: no arranca en HyperOS 4.0.100.1. Corregido en la beta3.
- USB con el PC: a veces se pierde la conexión al minuto de arrancar. Vuelve al quitar y poner el cable o al usar otro puerto.
- 1.0-beta8 y anteriores: la pantalla puede quedarse en negro con el AOD. Corregido en la beta9.
- 1.0-beta7 y anteriores: si el módem se cae, puede seguir cayendo hasta reiniciar el teléfono. Corregido en la beta8.
- 1.0-beta7 y 1.0-miui-beta1: el motor de montaje **NoMount** de FinaSU puede reiniciar el teléfono. Déjalo en Automático (FinaSU → Ajustes → Folk Mount).
- Apps o descargas que se pausan en segundo plano: prueba a desactivar «Suspender ejecución de apps en caché» en Opciones de desarrollador y reinicia.
- Puede calentarse más que el 4.14 con la cámara o la pantalla encendida.
- No funcionan: radio FM y «Ok Google» con la pantalla apagada.
- Llamadas en manos libres: puede haber eco.

FinaSU es de sus autores y se publica con licencia GPL-3.0: [código fuente de la 2.2.1](https://github.com/LyraVoid/FinaSU/tree/v2.2.1).

---

## English

**Linux 6.18** kernel (Android GKI `android17-6.18`) for the Redmi Note 10 Pro (**sweet**). This repository only holds the flashable beta files.

> ⚠️ **Beta.** It may not boot on your ROM. Back up **Boot** and **DTBO** in recovery first.

- **AOSP ROMs and ports with an AOSP vendor:** [`VORTEX-618-sweet-1.0-beta15.zip`](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20270102/VORTEX-618-sweet-1.0-beta15.zip). Tested on a ColorOS port (Android 17) with an AOSP vendor.
- **MIUI, HyperOS and ports with a MIUI vendor:** [`VORTEX-618-sweet-1.0-miui-beta4.zip`](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20261228/VORTEX-618-sweet-1.0-miui-beta4.zip). **Experimental:** the base has booted on HyperOS 4 (Android 17) with a MIUI vendor (beta1). Beta4 has the same kernel as beta11; checked in a simulator with HyperOS 4.0.100.1, still to be confirmed on a phone.
- What matters is the **vendor**, not how the system looks.
- **New in beta15 (AOSP)** (every change since beta14; not in the MIUI version yet):
  - **3.5 mm headphones:** now detected even if you plug them in with nothing playing or push them in slowly. Tested on our phone.
  - **Speakers, car audio or amplified headphones on the jack:** sound now goes to them. **Please confirm.**
  - **Calls with no sound:** after unplugging the headphones, the phone could think they were still plugged in. Fixed. **Please confirm** with a normal call and a WhatsApp call after unplugging them.
  - **Colours at 120 Hz:** dark tones corrected to look closer to 60 Hz.
  - **VORTEX Hz 1.5 app, no flashes:** with "Screen colour" → "No flashes", the screen does not flash when the refresh rate changes. If it does not match on your panel, "Match it to my screen" changes 60, 90 and 120 Hz separately, and it is saved.
  - **VORTEX Hz 1.5 app, new interface:** full screen, with the charging bypass inside the app too, and in **Spanish, English and Indonesian** (choosing the language needs Android 13 or later). Tell us if anything looks wrong on your phone.
  - **`test_swet.sh` and `test_profundo.sh`:** the report now includes your colour settings. Download them again.
  - ⚠️ **ColorOS 17.0.2:** turn **Dolby** off before plugging in headphones. With Dolby on, the sound cuts out; it is a bug in the port, not in the kernel.
- **New in beta14 (AOSP)** (every change since beta13; not in the MIUI version yet):
  - **Faster:** built with Google's optimization profile. It beats 1.0-beta13 in our 12 speed tests.
  - **Charging bypass:** while plugged in, the phone runs from the charger and the battery neither charges nor drains. It turns off by itself when you unplug. **We still do not know if it runs cooler while gaming:** try it and tell us.
  - **VORTEX Hz 1.4 app:** **60/90/120 Hz** and **bypass** buttons for quick settings, and **"Report for the group"**, which creates the `.txt` and sends it without Termux. Needs root. Not tested on an AOSP ROM yet: tell us if it works for you.
  - **Lower power use:** 9% less while moving the screen in our test, and the audio service no longer uses CPU in the background.
  - **Proximity sensor on ColorOS 17.0.2:** it gave no data. Fixed. **Please confirm** with a normal call and a WhatsApp call: check that the screen turns off and that both sides can hear.
  - **6 GB phones:** if your ROM's RAM expansion leaves less compressed memory than VORTEX would, the missing part is added. **Please confirm.**
  - **`test_swet.sh` and `test_profundo.sh`:** the report now shows the bypass, the proximity sensor and the added memory. Download them again.
- **New in beta13 (AOSP)** (every change since beta12; not in the MIUI version yet):
  - **Screen during calls:** on ColorOS ports like ours it did not turn off near your ear, because the ROM could not see in the kernel that there was a call. In our tests the sensor now turns on. **Please confirm** with a normal call and a WhatsApp call: check that the screen turns off and that both sides can hear.
  - **Charging while powered off:** some ROMs showed a battery with a "?" and the phone rebooted over and over. Fixed. **Please confirm.**
  - **Colours at 120 Hz:** back to the panel's factory colours, without the greenish tint seen on some screens.
  - **Video:** possible fix for when it stops playing or recording until a reboot. If it happens again, the log saves more data.
  - **Smoothness:** less stutter on ROMs like crDroid.
  - **QC3 fast charging:** allows more current, only while the battery is below 36 °C.
  - **Replacement FocalTech touch screens:** change so that touch always answers when the screen turns on. **Please confirm.**
  - **Base:** Linux 6.18.70.
  - **`test_swet.sh` and `test_profundo.sh`:** they tell you if video got stuck and if your phone has another charging chip. Download them again.
- **New in beta12 (AOSP)** (every change since beta11; not in the MIUI version yet):
  - **Calls on SIM 2:** both sides were silent because its voice channel was missing. **Please confirm** with one call on each SIM.
  - **MicroSD:** fast (UHS-I) cards are much faster: from 21 MB/s to between 50 and 88 on our phone. If a card gives errors, the kernel goes back to the old speed by itself.
  - **Colours at 90 and 120 Hz:** almost the same as at 60, also at low brightness. No need to wait 5 seconds or lock the screen any more. Tell us if they look right on yours.
  - **If the kernel fails:** the phone reboots in more cases instead of staying frozen, and it saves more details about what happened.
  - **`test_swet.sh` and `test_profundo.sh`:** the report now also shows how the last boots ended, sleep, battery, heat and what slows down booting. Download them again.
- **New in beta11 (AOSP) and MIUI beta4** (same kernel, every change since beta10):
  - Video no longer breaks when you leave the app and come back: its memory is flushed like on the 4.14 kernel.
  - Camera: same memory fix; it could use old light and focus data.
  - Dark colours at 120 Hz fixed. After switching to 120 Hz, wait 5 seconds, then lock and unlock once.
  - No more flicker when going from 60 to 90 Hz or up to 120 Hz.
  - Dark lines when locking the screen: fix added, **please confirm**.
  - Battery percentage no longer drops too much right after heavy use.
  - 3.5 mm headphones: the protection that muted them is now off, **please confirm**.
  - Replacement touch screens: the chip is reset if it does not answer, and other models are accepted, **please confirm**.
  - Stability: fixed a possible crash in the lines shared by the two touch chips.
  - Root: SUSFS v2.4.0 and FinaSU 2.2.1 built in, which fixes root calls that were swapped in 2.0.2. Install the FinaSU app from here, even if you already had one, and open it once.
  - Installer, log zip and scripts are now in English too, explaining each step. **The scripts and the log zip were updated on December 30: download them again.** The report now also shows how the last boots ended, sleep, battery, heat and what slows down booting, and it warns you if it would be incomplete. The kernel zips are the same.
- On HyperOS 4.0.100.1 the installer must say that the ROM asks for permissive SELinux and that it is kept.

**Install:** back up Boot and DTBO → recovery (OrangeFox or TWRP) → Install → the zip for your ROM → reboot and wait 5 minutes. Then install [`FinaSU_v2.2.1_33463-release.apk`](https://github.com/ELEMENT-vortex/VORTEX-6.18-sweet-beta/releases/download/beta-20270102/FinaSU_v2.2.1_33463-release.apk) and open it once. Root is built into the kernel, so **use this APK version and do not update it**. Remove Magisk first.

**Go back:** restore your Boot and DTBO backup.

**If it does not boot:** after flashing VORTEX, reboot and **wait 5 minutes**, even if it stays on the logo; without a boot attempt the report is empty. Note where it stops, enter recovery, flash `VORTEX-618-sweet-recoger-fallos.zip` (it changes nothing) **before** restoring anything, then restore your backup and send the `VORTEX-fallo-….txt` file from Download with your ROM name to the [group](https://t.me/VortexKernelSweet), topic **Bug reports**. If the recovery says that the attempt lasted only a few seconds and you turned the phone off yourself, try again and wait.

**If it boots but something fails:** the easiest way is the **VORTEX Hz** app → "Report for the group" → "Create report" → "Send report" (1 or 2 minutes). For a deep test (camera, video, WiFi or battery), copy `test_profundo.sh` to Download and run it in Termux with root:

```
su -c sh /sdcard/Download/test_profundo.sh "what failed"
```

It takes about 6 minutes, one photo and one short video. Do not touch the phone until it finishes. Send the `test_profundo-….txt` file from Download to the [group](https://t.me/VortexKernelSweet), topic **Bug reports**.

**Known issues**

- **Hangs and reboots:** some phones can still freeze or reboot by themselves, while gaming or with the screen off. If it stays frozen, hold **power** for about 7 seconds. Then send the newest file from `Download/VORTEX-cajanegra/` and tell us whether **Bluetooth** was on and whether it was **charging**.
- **ColorOS 17.0.2, headphones with Dolby:** with Dolby on, the sound cuts out and videos keep loading. It is a bug in the port: turn Dolby off before plugging them in.
- **1.0-beta14 and earlier:** headphones may not be detected if you plug them in with nothing playing, and calls may have no sound after you unplug them. Fixed in 1.0-beta15; calls still to be confirmed.
- **1.0-beta13 and earlier:** on ColorOS 17.0.2 the proximity sensor gives no data and the screen does not turn off during calls. Fixed in 1.0-beta14, still to be confirmed.
- **1.0-beta12 and earlier:** on ColorOS ports the screen does not turn off during calls; on some ROMs, charging while powered off shows a battery with a "?"; and colours at 120 Hz can look greenish. Fixed in 1.0-beta13; calls and charging still need confirming.
- **1.0-beta11 and 1.0-miui-beta4:** calls on SIM 2 are silent, colours at 120 Hz can look a bit darker or brownish, and leaving 120 Hz may show one short flicker. Fixed in 1.0-beta12; SIM 2 calls still to be confirmed.
- USB to a PC may drop about a minute after booting. Replug the cable or use another port.
- It can run warmer than the 4.14 kernel with the camera or the screen on.
- Not working: FM radio and "Ok Google" with the screen off. Speakerphone calls may have echo.
- If apps or downloads pause in the background, turn off "Suspend execution for cached apps" in Developer options and reboot.
