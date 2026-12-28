# Cerebro MEDICO: estado, pendientes y método (2026-12-22)

## Estado
- HECHO el 22/12/2026: 56 fuentes, TODOS los módulos de la guía M00_3 están cargados (incluidas las notas M38B, que corrige a M38, y M40B; M30 en versión 1.1). El usuario dijo que el cerebro "anda perfecto".
- T3 es un examen de prueba: no se carga.

## Pendiente
- Revisión por un médico.
- Revisar M44 cuando salga la convocatoria 2027 de residencias (el Examen Único fue derogado por la Res. 555/2026: Examen Integrado; sólo Nación, FF. AA. y privados adheridos).
- Revisar M09/M11/T4 si Diputados sanciona la reforma de Salud Mental.

## Contenido y fuentes
- Antes de escribir un módulo, leer qué pide la guía M00_3 para ese código.
- Formato de cada módulo: objetivos, núcleo conceptual, correlaciones clínicas, errores frecuentes, autoevaluación, bibliografía. Uso educativo, sin dosis.
- Leyes: verificar siempre en el texto oficial antes de escribir. La Ley 27.802 (B.O. 6/3/2026) cambió el certificado médico laboral (art. 210 LCT: diagnóstico, tratamiento, días y firma digital); está en M40. argentina.gob.ar/normativa se lee bien con Invoke-WebRequest; usar la página /actualizacion, porque /texto trae la versión original.
- Fuente oficial usada: Calendario Nacional de Vacunación 2026 (PDF de argentina.gob.ar, 23/12/2025). El resto está escrito con conocimiento general, sin revisión médica.

## Método (carpeta C:\Users\ADMIN\Documents\Cerebro MEDICO)
- Escribir el .md; herramientas\md_a_html.js + Edge para el PDF de lectura; herramientas\md_para_cerebro.js genera para_cargar\*.md; herramientas\cargar_en_medico.ps1 -Archivo ... -Codigo Mxx lo sube. Cargar SOLO el .md de para_cargar, nunca además el PDF.
- Por qué: Duo parte los .md en los renglones vacíos; md_para_cerebro.js pega módulo y sección a cada bloque. Probado: 143 filas de tabla enteras, ningún título suelto.
- Trampa: no usar "# Parte A" (título de nivel 1) dentro de un módulo: md_para_cerebro.js lo toma como título del módulo y los fragmentos pierden el código Mxx.
- Trampa: duo_ui.ps1 usa $A, $T y $src; PowerShell no distingue mayúsculas, no usar $a ni $t en el script que lo llama. Al buscar botones, filtrar por ControlType Button (el texto del chat también coincide).
- PDF en C:\Users\ADMIN\Documents\Cerebro MEDICO; el HTML de origen (plantilla de estilo para los próximos) en la subcarpeta fuentes. Se pasa a PDF con Edge --headless=new --print-to-pdf.
- Cómo cargar un PDF: UI Automation, cbAgregar → cbSubir → selector de Windows (#32770). El campo del nombre no aparece en UI Automation: usar Win32 GetDlgItem 1148 → ComboBox → Edit con WM_SETTEXT y después WM_COMMAND 1. Verificar en el .json que sume una sola fuente.
- Cómo quitar fuentes: por la ventana de Duo con UI Automation de PowerShell (navCerebros → ficha MEDICO → Abrir → botones "Quitar <título>" → confirmar "Quitar"). No editar cerebros/*.json: Duo los pisa. La pantalla vuelve sola al chat, así que hay que navegar y actuar en el mismo script.
- Respaldo previo a la limpieza: C:\Users\ADMIN\Documents\Respaldo cerebro MEDICO 2026-12-22 (70 fuentes).json
