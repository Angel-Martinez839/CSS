## Hallazgos: Arquitectura Total con Flexbox

1. **Control del Pie de Página (Sticky Footer):** 
   Al aplicar `min-height: 100vh` junto con `flex-direction: column` en el `.app-layout`, obligamos al contenedor principal a medir como mínimo el 100% del alto de la ventana visible. Combinado con `flex: 1` en el `.main-wrapper`, el contenido central absorbe todo el espacio sobrante, empujando el `<footer>` siempre hacia el fondo sin importar si hay pocos productos en pantalla.

2. **Uso de `gap` en lugar de márgenes laterales:** 
   La propiedad `gap` controlada mediante Custom Properties (`var(--espaciado-medio)`) elimina la necesidad de usar `margin-right` o selectores complejos como `:last-child` para limpiar bordes. Garantiza espacios simétricos únicamente *entre* los elementos de navegación, manteniendo el código CSS más limpio y fácil de escalar.

3. **Tarjetas resistentes al contenido dinámico (BEM + Variables + Flexbox):** 
   La metodología BEM aisló las responsabilidades de cada bloque de la tarjeta, mientras que las Custom Properties estandarizaron los espaciados internos. Al usar `flex-direction: column` y asignar `flex-grow: 1` al cuerpo de texto (`.card__body`), este actúa como un resorte elástico: si un producto tiene una descripción corta y otro una larga, el botón de compra (`.card__button`) siempre queda alineado milimétricamente en el borde inferior.
## Hallazgos: Grid CSS Avanzado

1. **¿Por qué usar `grid-template-areas` hace que el código sea más legible para un humano?**
   Porque permite "dibujar" visualmente la distribución de la página directamente en el código usando nombres semánticos (como `header`, `sidebar`, `contenido` y `footer`). Esto facilita entender la estructura completa del proyecto de un solo vistazo sin tener que calcular números de filas o columnas.

2. **¿Qué magia matemática ocurre cuando combinas `auto-fit` con `minmax()` en una galería?**
   `minmax(280px, 1fr)` define que cada tarjeta mida como mínimo `280px` y pueda estirarse (`1fr`) si sobra espacio. Al combinarlo con `auto-fit`, el navegador calcula automáticamente cuántas columnas caben en el ancho actual de la pantalla y reparte cualquier espacio sobrante de forma equitativa entre las tarjetas visibles, creando un diseño responsivo sin necesidad de escribir *Media Queries*.

3. **¿Cuál es la regla de oro moderna para decidir cuándo usar Grid y cuándo usar Flexbox?**
   * **CSS Grid** se usa para la **macro-arquitectura** o estructura general bidimensional (controlar filas y columnas al mismo tiempo, como el layout principal o el catálogo).
   * **Flexbox** se usa para los **micro-layouts** unidimensionales (alinear elementos internos en una sola fila o columna, como los enlaces del menú o el botón al fondo de cada tarjeta).
