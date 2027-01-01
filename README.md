# maquinaV8

Escritorio Linux en la nube sobre GitHub Actions, accesible desde el navegador y sin instalar nada en tu PC.

![Ubuntu](https://img.shields.io/badge/Ubuntu-26.04-E95420?logo=ubuntu&logoColor=white)
![Selkies](https://img.shields.io/badge/Selkies-2.x-4B6BFB)
![GitHub Actions](https://img.shields.io/badge/GitHub-Actions-2088FF?logo=githubactions&logoColor=white)

![Vista previa del escritorio](previe.jpg)

## Incluye

| Componente | Detalle |
| --- | --- |
| Escritorio | Openbox, tint2 y Whisker Menu sobre Xvfb (1280x720) |
| Herramientas | Thunar, xterm y Google Chrome |
| Agentes | OpenCode y Freebuff (CLI y escritorio) |
| Aplicaciones | GNOME Software con Flatpak y Flathub |
| Acceso remoto | Selkies 2.x (H.264) a través de un túnel HTTPS de Cloudflare |
| Almacenamiento | Segundo disco virtual `Disco2` (hasta 20 GB por defecto) |

## Uso

1. Haz un fork del repositorio.
2. Opcional, pero recomendado: crea el secret `ACCESS_PASSWORD` en **Settings → Secrets and variables → Actions**.
3. Ejecuta **Actions → maquinaV8 → Run workflow**.
4. Espera unos 9 minutos y abre el paso **09b - DATOS DE ACCESO**.
5. Entra a la URL con el usuario `ubuntu` y tu contraseña.

Para apagar la máquina, selecciona **Cancel workflow** en la ejecución.

### Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `duracion_minutos` | Duración de la sesión (1–350) | `300` |
| `disco2_gb` | Tamaño máximo del segundo disco en GB | `20` |

## Seguridad

Sin el secret `ACCESS_PASSWORD`, se genera una contraseña aleatoria que aparece en los logs. En un repositorio público, otras personas pueden verla y entrar a la sesión.

## Pruebas

Cada ejecución verifica el escritorio, las aplicaciones, Flathub, Selkies y el túnel. Las capturas y los resultados se guardan en el artefacto `maquinaV8-diagnostico`.

## Componentes

| Componente | Especificación |
| --- | --- |
| CPU | 4 vCPU |
| RAM | 16 GB |
| Disco 1 (sistema) | SSD del runner, 14 GB garantizados |
| Disco 2 (`Disco2`) | Virtual, hasta 20 GB según el espacio libre |
| GPU | No tiene |
| Duración | Hasta 5 h 50 min por sesión (límite de GitHub: 6 h por job) |
| Sistema | Ubuntu |

Valores de CPU, RAM y disco del runner estándar de GitHub para repositorios públicos.

## Limitaciones

- La sesión es temporal: todos los archivos, incluido `Disco2`, se borran al terminar.
- `Disco2` comparte el almacenamiento físico del runner.
- El gráfico y el vídeo se procesan por CPU. No es apto para juegos 3D modernos.
- Usar GitHub Actions como escritorio remoto puede incumplir sus condiciones de uso.
