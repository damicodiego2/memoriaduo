# Cerebro MEDICO: limpieza y módulos que faltan (2026-12-22)

- El usuario decidió: primero borrar las fuentes repetidas, después cargar lo que falta paso a paso.
- HECHO el 22/12/2026: se borraron 43 repetidas con autorización del usuario; quedaron 27 (guía M00_3 + 26 módulos). Próximo paso: M13.
- Respaldo previo: C:\Users\ADMIN\Documents\Respaldo cerebro MEDICO 2026-12-22 (70 fuentes).json
- Cómo se hizo: por la ventana de Duo con UI Automation de PowerShell (navCerebros → ficha MEDICO → Abrir → botones "Quitar <título>" → confirmar "Quitar"). No editar cerebros/*.json: Duo los pisa. La pantalla vuelve sola al chat, así que hay que navegar y actuar en el mismo script.
- Orden propuesto de lo que falta: M13 imágenes, M14 laboratorio, M27 cirugía, M34 ginecología, M28 traumatología, M37 medicina familiar, M36 legal y toxicología, M46 evidencia. Después: M26, M29, M30, M31, M32, M23, M39, M40; M41, M43, M44, M45; M09, M0A-M0D, T1, T4.
- T3 es un examen de prueba: no se carga.
- Formato de cada módulo: objetivos, núcleo conceptual, correlaciones clínicas, errores frecuentes, autoevaluación, bibliografía. Uso educativo, sin dosis.
