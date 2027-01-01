# 🖥️ maquinaV8

**Linux Cloud Desktop — Openbox + Selkies + OpenCode**

![Linux](https://img.shields.io/badge/Linux-Ubuntu%2026.04-E95420?logo=ubuntu&logoColor=white)
![Openbox](https://img.shields.io/badge/Escritorio-Openbox-2E8B57)
![Selkies](https://img.shields.io/badge/Stream-Selkies%202.x-4B6BFB)
![GitHub Actions](https://img.shields.io/badge/GitHub-Actions-2088FF?logo=githubactions&logoColor=white)

Escritorio Linux en la nube que se crea solo con ejecutar el workflow
[`.github/workflows/maquinaV8.yml`](.github/workflows/maquinaV8.yml) en GitHub Actions.
Usa el runner **Ubuntu** de GitHub, sin GPU y sin instalar nada en tu PC.
Se controla desde el navegador con ratón, teclado y portapapeles.

## 🖼️ Vista previa

Así se ve el escritorio al iniciar (fondo `wallpaper.png`, menú Whisker arriba y panel tint2 abajo):

![Vista previa del escritorio maquinaV8](previe.jpg)

## ⚙️ Qué instala y configura

- **Sistema**: Ubuntu 26.04.1 LTS (runner `ubuntu-latest`, se borra al terminar).
- **Escritorio**: Xorg virtual (Xvfb 1280x720), Openbox, panel tint2 y tema/iconos Adwaita.
- **Fondo**: `wallpaper.png` del repositorio, aplicado con `feh`. Si otro usuario copia el
  workflow a su repo, se descarga la imagen del repo original.
- **Menú Whisker**: `xfce4-panel` + `xfce4-whiskermenu-plugin` en la barra superior
  ("Aplicaciones" o tecla Super). El menú de Openbox (clic derecho) también está disponible.
- **Archivos y terminal**: Thunar y xterm (entrada "Terminal" en el menú).
- **OpenCode**: instalador oficial (CLI y lanzador en terminal).
- **Freebuff**: CLI oficial de npm y Freebuff Desktop (`.deb` oficial).
- **Apps**: GNOME Software con Flatpak + Flathub y Google Chrome.
- **Stream**: Selkies 2.x (vídeo H.264 por CPU en modo CRF) detrás de un túnel HTTPS
  temporal de Cloudflare (`trycloudflare.com`).

## 🚀 Cómo se usa

1. Haz **fork** o copia el workflow en tu repositorio (o usa `JephMD/maquinaV8`).
2. Ve a **Actions → maquinaV8 → Run workflow**. Puedes ajustar `duracion_minutos` (1–350).
3. Espera ~9 minutos. La ejecución muestra en el resumen:
   - **URL del escritorio** (temporal, cambia en cada ejecución)
   - **Usuario**: `ubuntu`
   - **Contraseña**: aleatoria, de un solo uso (aparece en el resumen y en el log del paso 13)
4. Abre la URL en Chrome, inicia sesión y usa el escritorio.
5. Para apagarla antes de tiempo: **Actions → ejecución → Cancel workflow**.

> La URL y la sesión terminan cuando la ejecución termina o se cancela.
> La contraseña se enmascara en los logs y solo se muestra en el resumen del run.

## 🧪 Qué prueba en cada ejecución

El workflow ejecuta pruebas reales y escribe un resumen PASS/FAIL:

- Ubuntu arranca y Openbox está activo.
- Google Chrome, OpenCode (CLI y terminal), Freebuff Desktop y GNOME Software abren ventana.
- Flatpak/Flathub descubre aplicaciones.
- El menú de Openbox contiene Chrome, OpenCode, Freebuff, Software, Thunar y Terminal.
- El fondo de escritorio `maquinaV8` está aplicado y el menú Whisker está activo.
- Selkies responde en local y a través del túnel HTTPS.
- Rendimiento: OpenGL por software (llvmpipe), FPS de `glxgears` y CPU.

Las capturas, `resultados.txt`, `hardware.txt` y `rendimiento.txt` se guardan como
artefacto `maquinaV8-diagnostico` de cada ejecución.

## 🖥️ Hardware real del runner (medido)

| Dato | Valor |
| --- | --- |
| Sistema | Ubuntu 26.04.1 LTS (Resolute Raccoon) |
| CPU | AMD EPYC 7763 64-Core (vCPUs del runner de GitHub) |
| Memoria | ~15 GiB de RAM |
| GPU | Ninguna (`/dev/dri` no existe, VA-API no disponible) |
| Vídeo | OpenGL por software (llvmpipe); el stream codifica H.264 con x264 en CPU |

## 🎮 Gaming: evaluación honesta

- **No hay GPU.** El render es por software (llvmpipe) y la codificación del stream también
  usa CPU. `glxgears` da del orden de **~3.000 FPS** por software, pero eso no equivale a
  rendimiento de juego real.
- **Juegos 2D ligeros, emuladores antiguos o juegos web simples**: jugables a ratos, con
  latencia del túnel y del stream (~decenas de ms). Probados solo de forma indirecta.
- **Juegos 3D modernos (por ejemplo Minecraft en calidad normal)**: no es una experiencia
  usable. El render por software es demasiado lento y compite con el codificador del stream.
- **FPS del juego ≠ FPS del stream**: el stream va a 30 FPS en CRF; el juego puede correr
  más rápido por dentro y aun así verse entrecortado si la CPU se satura.
- Para gaming real se necesita una máquina con GPU (no este runner gratuito).

## 📁 Archivos del repositorio

| Archivo | Uso |
| --- | --- |
| `.github/workflows/maquinaV8.yml` | Toda la implementación (único archivo de código) |
| `wallpaper.png` | Fondo del escritorio |
| `previe.jpg` | Vista previa del escritorio para este README |
| `README.md` | Esta documentación |

## ⚠️ Límites conocidos

- GitHub Actions es para CI/builds: usar un runner como escritorio remoto puede ir contra
  la política de uso de GitHub si se usa de forma abusiva o permanente.
- La sesión es efímera: todo lo que guardes se pierde al terminar.
- Sin GPU: la fluidez del stream depende de la CPU compartida del runner.
# 🖥️ maquinaV8

**Linux Cloud Desktop — Openbox + Selkies + OpenCode**

![Linux](https://img.shields.io/badge/Linux-Ubuntu%2026.04-E95420?logo=ubuntu&logoColor=white)
![Openbox](https://img.shields.io/badge/Escritorio-Openbox-2E8B57)
![Selkies](https://img.shields.io/badge/Stream-Selkies%202.x-4B6BFB)
![GitHub Actions](https://img.shields.io/badge/GitHub-Actions-2088FF?logo=githubactions&logoColor=white)

Escritorio Linux en la nube que se crea solo con ejecutar el workflow
[`.github/workflows/maquinaV8.yml`](.github/workflows/maquinaV8.yml) en GitHub Actions.
Usa el runner **Ubuntu** de GitHub, sin GPU y sin instalar nada en tu PC.
Se controla desde el navegador con ratón, teclado y portapapeles.

## 🖼️ Vista previa

Así se ve el escritorio al iniciar (fondo `wallpaper.png`, menú Whisker arriba y panel tint2 abajo):

![Vista previa del escritorio maquinaV8](previe.jpg)

## ⚙️ Qué instala y configura

- **Sistema**: Ubuntu 26.04.1 LTS (runner `ubuntu-latest`, se borra al terminar).
- **Escritorio**: Xorg virtual (Xvfb 1280x720), Openbox, panel tint2 y tema/iconos Adwaita.
- **Fondo**: `wallpaper.png` del repositorio, aplicado con `feh`. Si otro usuario copia el
  workflow a su repo, se descarga la imagen del repo original.
- **Menú Whisker**: `xfce4-panel` + `xfce4-whiskermenu-plugin` en la barra superior
  ("Aplicaciones" o tecla Super). El menú de Openbox (clic derecho) también está disponible.
- **Archivos y terminal**: Thunar y xterm (entrada "Terminal" en el menú).
- **OpenCode**: instalador oficial (CLI y lanzador en terminal).
- **Freebuff**: CLI oficial de npm y Freebuff Desktop (`.deb` oficial).
- **Apps**: GNOME Software con Flatpak + Flathub y Google Chrome.
- **Stream**: Selkies 2.x (vídeo H.264 por CPU en modo CRF) detrás de un túnel HTTPS
  temporal de Cloudflare (`trycloudflare.com`).

## 🚀 Cómo se usa

1. Haz **fork** o copia el workflow en tu repositorio (o usa `JephMD/maquinaV8`).
2. Ve a **Actions → maquinaV8 → Run workflow**. Puedes ajustar `duracion_minutos` (1–350).
3. Espera ~9 minutos. La ejecución muestra en el resumen:
   - **URL del escritorio** (temporal, cambia en cada ejecución)
   - **Usuario**: `ubuntu`
   - **Contraseña**: aleatoria, de un solo uso (aparece en el resumen y en el log del paso 13)
4. Abre la URL en Chrome, inicia sesión y usa el escritorio.
5. Para apagarla antes de tiempo: **Actions → ejecución → Cancel workflow**.

> La URL y la sesión terminan cuando la ejecución termina o se cancela.
> La contraseña se enmascara en los logs y solo se muestra en el resumen del run.

## 🧪 Qué prueba en cada ejecución

El workflow ejecuta pruebas reales y escribe un resumen PASS/FAIL:

- Ubuntu arranca y Openbox está activo.
- Google Chrome, OpenCode (CLI y terminal), Freebuff Desktop y GNOME Software abren ventana.
- Flatpak/Flathub descubre aplicaciones.
- El menú de Openbox contiene Chrome, OpenCode, Freebuff, Software, Thunar y Terminal.
- El fondo de escritorio `maquinaV8` está aplicado y el menú Whisker está activo.
- Selkies responde en local y a través del túnel HTTPS.
- Rendimiento: OpenGL por software (llvmpipe), FPS de `glxgears` y CPU.

Las capturas, `resultados.txt`, `hardware.txt` y `rendimiento.txt` se guardan como
artefacto `maquinaV8-diagnostico` de cada ejecución.

## 🖥️ Hardware real del runner (medido)

| Dato | Valor |
| --- | --- |
| Sistema | Ubuntu 26.04.1 LTS (Resolute Raccoon) |
| CPU | AMD EPYC 7763 64-Core (vCPUs del runner de GitHub) |
| Memoria | ~15 GiB de RAM |
| GPU | Ninguna (`/dev/dri` no existe, VA-API no disponible) |
| Vídeo | OpenGL por software (llvmpipe); el stream codifica H.264 con x264 en CPU |

## 🎮 Gaming: evaluación honesta

- **No hay GPU.** El render es por software (llvmpipe) y la codificación del stream también
  usa CPU. `glxgears` da del orden de **~3.000 FPS** por software, pero eso no equivale a
  rendimiento de juego real.
- **Juegos 2D ligeros, emuladores antiguos o juegos web simples**: jugables a ratos, con
  latencia del túnel y del stream (~decenas de ms). Probados solo de forma indirecta.
- **Juegos 3D modernos (por ejemplo Minecraft en calidad normal)**: no es una experiencia
  usable. El render por software es demasiado lento y compite con el codificador del stream.
- **FPS del juego ≠ FPS del stream**: el stream va a 30 FPS en CRF; el juego puede correr
  más rápido por dentro y aun así verse entrecortado si la CPU se satura.
- Para gaming real se necesita una máquina con GPU (no este runner gratuito).

## 📁 Archivos del repositorio

| Archivo | Uso |
| --- | --- |
| `.github/workflows/maquinaV8.yml` | Toda la implementación (único archivo de código) |
| `wallpaper.png` | Fondo del escritorio |
| `previe.jpg` | Vista previa del escritorio para este README |
| `README.md` | Esta documentación |

## ⚠️ Límites conocidos

- GitHub Actions es para CI/builds: usar un runner como escritorio remoto puede ir contra
  la política de uso de GitHub si se usa de forma abusiva o permanente.
- La sesión es efímera: todo lo que guardes se pierde al terminar.
- Sin GPU: la fluidez del stream depende de la CPU compartida del runner.
