Actúa como un Ingeniero de Software e IoT Senior. Necesito iniciar la codificación real de la interfaz para el sistema de refrigeración de leche caprina en Tumbes, basándonos en el diseño premium dark mode que aprobamos. 

Considerando que el HTML/CSS/JS se servirá desde el LittleFS de un ESP32 y que el tiempo apremia (Feria en 1.5 días), genera la estructura base ultra-eficiente dividida en 3 archivos independientes. El código debe cumplir con estándares estrictos de semántica, accesibilidad (ARIA) y responsividad móvil.

Por favor, entrégame los siguientes archivos listos para producción:

1. index.html: 
   - Estructura semántica limpia (usando <nav> para la barra lateral, <main> para las tarjetas de monitoreo, y un contenedor semántico para la consola MQTT).
   - Sin estilos inline (style="") ni scripts embebidos (onclick=""). Usa identificadores id y clases claras.
   - Incluye las etiquetas meta esenciales para visualización correcta en celulares.

2. style.css:
   - Utiliza variables CSS (:root) para manejar los colores de los estados (Normal, Alerta Crítica, Desactivado) y el efecto "Neon Glow" de las tarjetas.
   - Todo el diseño debe cambiar de color (telones de fondo, textos numéricos del termómetro, bordes) respondiendo a una variable central `--status-color`.
   - Incluye un Media Query simple para que si un juez abre la interfaz desde su teléfono, las dos columnas principales se apilen verticalmente de forma fluida.

3. app.js:
   - Configura una estructura limpia usando constantes (const) y listeners de eventos (`addEventListener`) para los botones de Modo (Automático/Manual).
   - Implementa una función centralizada llamada `updateDashboard(data)` que reciba un objeto JSON simulado con los valores (temperatura, humedad, estado del compresor).
   - Añade la lógica para que si `data.temperature > 4.5`, la función cambie dinámicamente la variable `--status-color` a rojo, bloquee los botones manuales (`.disabled = true`), y actualice el badge superior a "HACCP DESVIADO".

Haz el código lo más limpio, compacto y libre de librerías externas pesadas para optimizar el rendimiento del ESP32.