[README (1).md](https://github.com/user-attachments/files/36731100/README.1.md)
<div align="center">

# 📐 Calibre

**Mide las proporciones de tu rostro sobre una foto, paso a paso.**

![HTML](https://img.shields.io/badge/HTML%20%2B%20JS-sin%20dependencias-3b7a74)
![Licencia](https://img.shields.io/badge/licencia-MIT-blue)
![Estado](https://img.shields.io/badge/estado-prototipo-orange)

[Ver demo](https://TU-USUARIO.github.io/TU-REPOSITORIO) · [Reportar un problema](../../issues)

</div>

> Proyecto personal con fines educativos. No es una herramienta médica, no diagnostica y no mide el atractivo de nadie.

![Captura de la aplicación](docs/captura.png)

## Contenido

- [Características](#características)
- [Cómo usarlo](#cómo-usarlo)
- [Medidas incluidas](#medidas-incluidas)
- [Ejecutarlo y publicarlo](#ejecutarlo-y-publicarlo)
- [Privacidad](#privacidad)
- [Limitaciones](#limitaciones)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Hoja de ruta](#hoja-de-ruta)
- [Referencias](#referencias)
- [Contribuir](#contribuir)
- [Licencia](#licencia)

## Características

- **71 medidas**: 37 de frente y 34 de perfil, calculadas en tu navegador.
- **Guía visual** del punto que toca marcar, con una imagen de referencia para cada vista.
- **Rangos de referencia** de estudios y cánones clásicos, con etiqueta “Dentro” o “Fuera del rango”. Donde no se encontró un valor publicado, la página lo dice.
- **Una sola página**: un archivo `index.html`, sin instalación ni dependencias.
- **Pensada para usarse bien**: barra de progreso, deshacer (también con Ctrl+Z), saltar puntos que no se ven, confirmación al reiniciar, modo oscuro y diseño para celular.
- **Evaluación visual con IA** de angularidad, dimorfismo y rasgos (solo disponible dentro de Claude, ver [Limitaciones](#limitaciones)).

## Cómo usarlo

1. Elige **Frente** o **Perfil**.
2. Sube una foto (JPG o PNG).
3. Toca los puntos que indica la guía. Si uno no se ve, usa **No se ve, saltar**.
4. Revisa las medidas. Puedes alternar los rangos entre hombres y mujeres.

**Para una buena foto:** cabeza recta, expresión neutra, buena luz, sin filtros y cámara a 1,5 m o más para reducir la distorsión. “Derecha” e “izquierda” se refieren a la imagen. Si tu foto de perfil mira a la izquierda, usa las mismas zonas en espejo.

## Medidas incluidas

| Vista | Grupos |
|---|---|
| **Frente (37)** | Tercios faciales, proporciones del rostro, ojos, cejas, nariz, boca, mandíbula, orejas, cuello |
| **Perfil (34)** | Frente y arco superciliar, convexidades, profundidad facial, nariz, labios (líneas S, E, Burstone y Holdaway), mandíbula, ángulo bajo el mentón |

El perfil se mide respecto al **plano de Frankfort** (del trago al borde inferior de la órbita).

## Ejecutarlo y publicarlo

No necesita instalación. Descarga el repositorio y abre `index.html` en el navegador.

Para publicarlo con GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / `(root)`**. En uno o dos minutos tendrás tu enlace.

## Privacidad

Las medidas se calculan en tu navegador. Las fotos no se suben a ningún servidor ni se guardan. La evaluación con IA, cuando está disponible, envía las fotos al servicio de Claude.

## Limitaciones

- **La evaluación con IA no funciona fuera de Claude.** Usa una función que solo existe dentro de los artefactos de Claude. En GitHub Pages, el botón avisará que no está disponible.
- **Los puntos se marcan a mano.** La precisión depende de la foto y de dónde toques.
- **Los rangos son orientativos.** Vienen de estudios y cánones clásicos, varían según población y edad, y no son un veredicto.
- **Las líneas de los labios** (E, S, Burstone) se muestran como porcentaje de la línea, porque la página no conoce la escala real en milímetros.
- **Algunas fórmulas** (por ejemplo ángulo alar ipsilateral o línea gonion–boca) se definieron a partir de descripciones de la literatura y conviene verificarlas.
- **Sin referencia en algunas medidas.** Donde no se encontró un valor publicado, se muestra solo el resultado.

## Preguntas frecuentes

**¿Mis fotos se guardan?**  
No. Todo se procesa en tu navegador.

**¿Por qué una medida sale “Fuera del rango”?**  
Significa que se aleja del promedio del estudio citado, no que algo esté mal. Los rangos describen poblaciones concretas.

**¿Puedo usarlo para decisiones médicas o estéticas?**  
No. Es una herramienta educativa. Para cualquier decisión, consulta a un profesional.

**Mis puntos no dan resultados.**  
Cada pestaña tiene su propia foto, y las medidas aparecen a medida que marcas los puntos que cada una necesita.

## Hoja de ruta

- [ ] Zoom y puntos arrastrables para mayor precisión
- [ ] Detección automática de puntos
- [ ] Escala real en milímetros (por ejemplo con una referencia conocida)
- [ ] Más rangos de referencia por población
- [ ] Exportar resultados a PDF o CSV
- [ ] Evaluación de rasgos fuera de Claude

## Referencias

- Valores nasales (nasofacial, nasomental, nasolabial, Goode): [PMC6505355](https://pmc.ncbi.nlm.nih.gov/articles/PMC6505355).
- Ángulos de tejido blando (nasofrontal, convexidad, mentolabial, cervical): [PMC4598381](https://pmc.ncbi.nlm.nih.gov/articles/PMC4598381/table/T2).
- Líneas de los labios y ángulos Z y H: análisis de Ricketts, Steiner, Burstone, Merrifield y Holdaway, citados en [Contemporary Orofacial Sciences (2024)](https://sanad.iau.ir/ar/Journal/DownloadFile/904461).
- Tercios, un ojo de separación y proporciones nasales y bucales: cánones clásicos de proporciones faciales.

## Contribuir

Las ideas y correcciones son bienvenidas, sobre todo **rangos de referencia con fuente** para las medidas que hoy no tienen.

1. Abre un *issue* describiendo el cambio.
2. Haz un *fork* y crea una rama.
3. Envía un *pull request* indicando la fuente cuando agregues un rango.

## Imágenes

Los dibujos de referencia de frente y de perfil fueron aportados por el autor. **Confirma que tienes derecho a usarlos antes de hacer público el repositorio**, o reemplázalos por imágenes propias o con licencia libre.

## Licencia

Distribuido bajo la licencia [MIT](LICENSE). La licencia cubre el código, no las imágenes de referencia.

## Aviso

Esta herramienta no diagnostica ni recomienda tratamientos. Si te preocupa algún aspecto de tu salud o tu apariencia, consulta con un profesional.
