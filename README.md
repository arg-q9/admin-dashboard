# 📊 Admin Dashboard Interface

Este proyecto es la maquetación de un panel de administración (Dashboard) moderno, enfocado en una arquitectura CSS limpia y escalable. Demuestra el control avanzado sobre la disposición espacial de los elementos en pantalla mediante CSS Grid.

##  Características del Proyecto
- **Layout Maestro con CSS Grid:** Estructura general manejada a través de `grid-template-areas` para una separación clara entre la barra lateral (Sidebar), la barra de navegación superior y el cuerpo del contenido.
- **Distribución de Contenido Híbrida:** Uso estratégico de **CSS Grid** para la macro-estructura y **Flexbox** para las micro-alineaciones (tarjetas de proyectos, listas de tendencias y anuncios).
- **Diseño de Interfaz Moderno:** - Tarjetas de proyectos con acento de color lateral.
  - Avatares de usuario con `object-fit: cover` y bordes redondeados exactos.
  - Scroll interno independiente (`overflow-y: auto`) para la sección de tendencias, manteniendo el layout principal estático.
- **Micro-interacciones:** Efectos de transición suaves (`translateY`, `scale` y `box-shadow`) en botones y elementos interactivos SVGs.

##  Tecnologías Utilizadas
- **HTML5:** Marcado semántico y estructuración por bloques lógicos.
- **CSS3 Vanilla:**
  - Variables de CSS (Custom Properties) para un fácil mantenimiento del tema.
  - CSS Grid Layout & Flexbox.
  - Implementación de iconos SVG directamente en el código para mejor rendimiento y escalabilidad sin depender de librerías externas.

##  Estructura Visual
El panel está dividido en tres áreas clave:
1. **Sidebar:** Navegación principal del sistema.
2. **Barra Superior:** Buscador dinámico y perfil de usuario.
3. **Cuerpo:** Grid de "Tus Proyectos" interactivos, junto a una columna lateral para "Anuncios" y "Tendencias".
