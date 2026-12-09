# HelpMe · Descargas

Instaladores de HelpMe para Mac, Windows y Linux. Aquí solo se publican las versiones; el código vive en otro lugar.

**Descarga la última versión en [helpme-saturnus.web.app](https://helpme-saturnus.web.app/#descargas)** o elige un archivo en [Releases](https://github.com/MartinMenchaca/helpme-descargas/releases/latest).

| Sistema | Archivo |
| --- | --- |
| Mac con Apple Silicon (M1 en adelante) | `HelpMe-<versión>-mac-arm64.dmg` |
| Mac con Intel | `HelpMe-<versión>-mac-x64.dmg` |
| Windows 10 u 11, 64 bits | `HelpMe-<versión>-win-x64.exe` |
| Ubuntu, Debian y derivadas | `HelpMe-<versión>-linux-amd64.deb` |
| Otras distribuciones de Linux | `HelpMe-<versión>-linux-x86_64.AppImage` |

## Antes de abrir

- **Mac (macOS 13 o posterior).** Firmada con Developer ID y notarizada por Apple. Abre el `.dmg` y arrastra HelpMe a Aplicaciones. En la primera sesión te pide permiso para el micrófono y para grabar la pantalla y el audio.
- **Windows.** El instalador todavía no lleva firma de código, así que Windows puede mostrar «Windows protegió tu PC». Elige **Más información → Ejecutar de todas formas**.
- **Linux con `.deb`.** `sudo apt install ./HelpMe-<versión>-linux-amd64.deb`
- **Linux con AppImage.** Dale permiso de ejecución (`chmod +x HelpMe-*.AppImage`) y ábrelo. En Ubuntu de escritorio abre sin el aislamiento de Chromium; si tu distribución acepta el `.deb`, prefiérelo.

## Comprobar la descarga

Cada versión lista el SHA-256 de sus archivos. Compáralo con el de tu descarga:

- Mac y Linux: `shasum -a 256 <archivo>`
- Windows (PowerShell): `Get-FileHash <archivo>`

---

Hecho con amor por [Saturnus Lab](https://saturnuslab.com).
