# Cerebro MEDICO: limpieza y módulos que faltan (2026-12-22)

- El usuario decidió: primero borrar las fuentes repetidas, después cargar lo que falta paso a paso.
- HECHO el 22/12/2026: se borraron 43 repetidas con autorización del usuario; quedaron 27 (guía M00_3 + 26 módulos). 
- HECHO el 22/12/2026: M13 Diagnóstico por imágenes creado y cargado (28 fuentes). Próximo paso: M14 Laboratorio clínico.
- PDF en C:\Users\ADMIN\Documents\Cerebro MEDICO; el HTML de origen (plantilla de estilo para los próximos) en la subcarpeta fuentes. Se pasa a PDF con Edge --headless=new --print-to-pdf.
- Cómo cargar un PDF: UI Automation, cbAgregar → cbSubir → selector de Windows (#32770). El campo del nombre no aparece en UI Automation: usar Win32 GetDlgItem 1148 → ComboBox → Edit con WM_SETTEXT y después WM_COMMAND 1. Verificar en el .json que sume una sola fuente.
- Respaldo previo: C:\Users\ADMIN\Documents\Respaldo cerebro MEDICO 2026-12-22 (70 fuentes).json
- Cómo se hizo: por la ventana de Duo con UI Automation de PowerShell (navCerebros → ficha MEDICO → Abrir → botones "Quitar <título>" → confirmar "Quitar"). No editar cerebros/*.json: Duo los pisa. La pantalla vuelve sola al chat, así que hay que navegar y actuar en el mismo script.
- Orden propuesto de lo que falta: M13 imágenes, M14 laboratorio, M27 cirugía, M34 ginecología, M28 traumatología, M37 medicina familiar, M36 legal y toxicología, M46 evidencia. Después: M26, M29, M30, M31, M32, M23, M39, M40; M41, M43, M44, M45; M09, M0A-M0D, T1, T4.
- T3 es un examen de prueba: no se carga.
- Formato de cada módulo: objetivos, núcleo conceptual, correlaciones clínicas, errores frecuentes, autoevaluación, bibliografía. Uso educativo, sin dosis.
