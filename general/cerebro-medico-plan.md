# Cerebro MEDICO: limpieza y módulos que faltan (2026-12-22)

- El usuario decidió: primero borrar las fuentes repetidas, después cargar lo que falta paso a paso.
- HECHO el 22/12/2026: se borraron 43 repetidas con autorización del usuario; quedaron 27 (guía M00_3 + 26 módulos). 
- HECHO el 22/12/2026: M13 Diagnóstico por imágenes creado y cargado (28 fuentes).
- HECHO el 22/12/2026: M14 Laboratorio clínico cargado en Markdown (29 fuentes). 
- HECHO el 22/12/2026: M27, M28, M34, M36, M37 y M46 cargados en Markdown (35 fuentes). Prioritarios completos.
- HECHO el 22/12/2026: M26, M29, M30 y M31 cargados en Markdown (39 fuentes). El usuario pidió parar ahí y seguir después. Próximo paso, cuando lo pida: M32, M23, M39, M40.
- Fuente oficial usada: Calendario Nacional de Vacunación 2026 (PDF de argentina.gob.ar, 23/12/2025). El resto está escrito con conocimiento general, sin revisión médica.
- MÉTODO para los próximos (carpeta C:\Users\ADMIN\Documents\Cerebro MEDICO): escribir el .md; herramientas\md_a_html.js + Edge para el PDF de lectura; herramientas\md_para_cerebro.js genera para_cargar\*.md; herramientas\cargar_en_medico.ps1 -Archivo ... -Codigo Mxx lo sube. Cargar SOLO el .md de para_cargar, nunca además el PDF.
- Por qué: Duo parte los .md en los renglones vacíos; md_para_cerebro.js pega módulo y sección a cada bloque. Probado: 143 filas de tabla enteras, ningún título suelto.
- Trampa: duo_ui.ps1 usa $A, $T y $src; PowerShell no distingue mayúsculas, no usar $a ni $t en el script que lo llama. Al buscar botones, filtrar por ControlType Button (el texto del chat también coincide).
- PDF en C:\Users\ADMIN\Documents\Cerebro MEDICO; el HTML de origen (plantilla de estilo para los próximos) en la subcarpeta fuentes. Se pasa a PDF con Edge --headless=new --print-to-pdf.
- Cómo cargar un PDF: UI Automation, cbAgregar → cbSubir → selector de Windows (#32770). El campo del nombre no aparece en UI Automation: usar Win32 GetDlgItem 1148 → ComboBox → Edit con WM_SETTEXT y después WM_COMMAND 1. Verificar en el .json que sume una sola fuente.
- Respaldo previo: C:\Users\ADMIN\Documents\Respaldo cerebro MEDICO 2026-12-22 (70 fuentes).json
- Cómo se hizo: por la ventana de Duo con UI Automation de PowerShell (navCerebros → ficha MEDICO → Abrir → botones "Quitar <título>" → confirmar "Quitar"). No editar cerebros/*.json: Duo los pisa. La pantalla vuelve sola al chat, así que hay que navegar y actuar en el mismo script.
- Orden propuesto de lo que falta: M13 imágenes, M14 laboratorio, M27 cirugía, M34 ginecología, M28 traumatología, M37 medicina familiar, M36 legal y toxicología, M46 evidencia. Después: M26, M29, M30, M31, M32, M23, M39, M40; M41, M43, M44, M45; M09, M0A-M0D, T1, T4.
- T3 es un examen de prueba: no se carga.
- Formato de cada módulo: objetivos, núcleo conceptual, correlaciones clínicas, errores frecuentes, autoevaluación, bibliografía. Uso educativo, sin dosis.
