# Ver y manejar Chrome desde PowerShell (sin extensión ni conector)

Fecha: 2026-12-17

- Capturar sin robarle el foco al usuario: mientras está en Duo, AppActivate/SetForegroundWindow no traen Chrome al frente y la captura de pantalla sale con Duo. Lo que funcionó: `ShowWindowAsync(h, 4)` (restaurar sin activar, si está minimizado) y después `PrintWindow(h, hdc, 2)` sobre la ventana de Chrome.
- Abrir un link: `Start-Process chrome <url>`. Chrome abre primero en el selector de perfiles.
- Manejarlo: %TEMP%\tmsp_tools\real6.ps1 (acciones front/click/key/scroll/shot). Usa el truco Alt solo si Chrome no está en primer plano; si no, el Alt manda el foco a la barra de Chrome y se lo quita al campo.
- Ctrl+L + URL + Enter navega, ^1..^8 cambia de pestaña, rueda del mouse para scroll. Para escribir: clic en el campo y pegar el texto desde el portapapeles (^v).
