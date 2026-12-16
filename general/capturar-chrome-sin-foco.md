# Ver Chrome sin robarle el foco al usuario

Fecha: 2026-12-16

Mientras el usuario está en Duo, AppActivate/SetForegroundWindow no traen Chrome al frente y la captura de pantalla sale con Duo. Lo que funcionó: `ShowWindowAsync(h, 4)` (restaurar sin activar, si está minimizado) y después `PrintWindow(h, hdc, 2)` sobre la ventana de Chrome.
