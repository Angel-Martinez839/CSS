## Hallazgos: Arquitectura Total con Flexbox

1. **Control del Pie de Página (Sticky Footer):** 
   Al aplicar `min-height: 100vh` junto con `flex-direction: column` en el `.app-layout`, obligamos al contenedor principal a medir como mínimo el 100% del alto de la ventana visible. Combinado con `flex: 1` en el `.main-wrapper`, el contenido central absorbe todo el espacio sobrante, empujando el `<footer>` siempre hacia el fondo sin importar si hay pocos productos en pantalla.

2. **Uso de `gap` en lugar de márgenes laterales:** 
   La propiedad `gap` controlada mediante Custom Properties (`var(--espaciado-medio)`) elimina la necesidad de usar `margin-right` o selectores complejos como `:last-child` para limpiar bordes. Garantiza espacios simétricos únicamente *entre* los elementos de navegación, manteniendo el código CSS más limpio y fácil de escalar.

3. **Tarjetas resistentes al contenido dinámico (BEM + Variables + Flexbox):** 
   La metodología BEM aisló las responsabilidades de cada bloque de la tarjeta, mientras que las Custom Properties estandarizaron los espaciados internos. Al usar `flex-direction: column` y asignar `flex-grow: 1` al cuerpo de texto (`.card__body`), este actúa como un resorte elástico: si un producto tiene una descripción corta y otro una larga, el botón de compra (`.card__button`) siempre queda alineado milimétricamente en el borde inferior.
