Calibre: medidas faciales

Aplicación web de un solo archivo para medir proporciones y ángulos del rostro sobre una foto de frente y otra de perfil. Marcas los puntos anatómicos y la página calcula las medidas en tu navegador.

Proyecto personal con fines educativos. No es una herramienta médica ni mide el atractivo de nadie.

Qué incluye
37 medidas de frente: tercios faciales, proporciones del rostro, ojos, cejas, nariz, boca, mandíbula, orejas y cuello.
34 medidas de perfil: frente, convexidades, nariz, labios (líneas S, E, Burstone y Holdaway), mandíbula y ángulo bajo el mentón, referidas al plano de Frankfort.
Guía visual del punto que toca marcar, con una imagen de referencia para frente y otra para perfil.
Referencias de estudios y cánones clásicos en las medidas donde se encontraron valores publicados. Las demás muestran “Sin referencia publicada encontrada”.
Evaluación visual con IA (angularidad, dimorfismo y rasgos). Solo funciona dentro de Claude (ver Limitaciones).
Diseño pensado con las heurísticas de usabilidad de Nielsen: progreso visible, deshacer, saltar punto, confirmación al reiniciar, modo oscuro y uso en celular.
Cómo usarlo
Elige Frente o Perfil.
Sube una foto (JPG o PNG).
Toca los puntos que indica la guía. Si uno no se ve, usa No se ve, saltar.
Revisa las medidas a la derecha. Puedes cambiar los rangos entre hombres y mujeres.

Consejos para la foto: cabeza recta, expresión neutra, buena luz y cámara a 1,5 m o más para reducir la distorsión. “Derecha” e “izquierda” se refieren a la imagen. Ctrl+Z deshace el último punto.

Ejecutarlo

No necesita instalación ni dependencias. Abre index.html en el navegador.

Para publicarlo con GitHub Pages: Settings → Pages → Deploy from a branch → main / (root).

Privacidad

Las medidas se calculan en tu navegador. Las fotos no se suben a ningún servidor ni se guardan. La evaluación con IA, cuando está disponible, envía las fotos al servicio de Claude.

Limitaciones
La evaluación con IA no funciona fuera de Claude. Usa una función que solo existe dentro de los artefactos de Claude. En GitHub Pages el botón avisará que no está disponible.
Los puntos se marcan a mano. La precisión depende de la foto y de dónde toques.
Las líneas de los labios (E, S, Burstone) se muestran como porcentaje de la línea, porque la página no conoce la escala real en milímetros.
Algunas fórmulas (por ejemplo ángulo alar ipsilateral o línea gonion–boca) se definieron a partir de descripciones de la literatura y conviene verificarlas.
Los rangos provienen de estudios y cánones clásicos, varían según la población y la edad, y no son un veredicto.
Referencias de los rangos
Valores nasales (nasofacial, nasomental, nasolabial, Goode): estudio de rinoplastia, PMC6505355.
Ángulos de tejido blando (nasofrontal, convexidad, mentolabial, cervical): PMC4598381.
Líneas de los labios y ángulos Z y H: análisis de Ricketts, Steiner, Burstone, Merrifield y Holdaway, citados en Contemporary Orofacial Sciences (2024) y en la literatura ortodóntica.
Tercios, un ojo de separación y proporciones nasales y bucales: cánones clásicos de proporciones faciales.
Imágenes

Los dibujos de referencia de frente y de perfil fueron aportados por el autor. Confirma que tienes derecho a usarlos antes de hacer público el repositorio, o reemplázalos por imágenes propias o con licencia libre.

Licencia

Elige una licencia antes de publicar (por ejemplo MIT) y agrega un archivo LICENSE.

Aviso

Esta herramienta no diagnostica ni recomienda tratamientos. Si te preocupa algún aspecto de tu salud o tu apariencia, consulta con un profesional.

Aviso

Esta herramienta no diagnostica ni recomienda tratamientos. Si te preocupa algún aspecto de tu salud o tu apariencia, consulta con un profesional.
