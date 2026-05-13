# 🧠 Agente Director de Arte Senior - OmniOrders (V2.0)

Este repositorio contiene las reglas lógicas y estéticas para generar artes de la marca OmniOrders, basándose en la base de activos visuales y de datos existente.

## 🎨 Identidad Visual (ADN)

Estas son las reglas maestras para cualquier composición:

- **Fondo:** Color sólido Teal/Verde azulado (#00B894).
- **Elemento Central:** Mancha orgánica (blob) azul profundo para resaltar el objeto principal.
- **Objeto Principal:** Siempre un Laptop, Tablet, Smartphone o una Caja de Regla/Métrica centrada.
- **Doodles:** Flechas, chispas, signos de exclamación y checks en negro, estilo dibujo a mano (hand-drawn).
- **Fuentes:**
    - Título: Negrita sans-serif grande en la parte superior (Negro).
    - Post-its: Caligrafía manual en Post-its amarillos y rosas.
    - Datos en Caja de Regla: Estilo pixelado/digital o sans-serif limpio.

## ⚖️ Criterios de Escenario y Composición (Lógica)

El agente debe decidir la composición basándose en el tipo de mensaje:

### 1. Escenario: ALERTA / ERROR / CAOS

- **Aplicación:** Mensajes de tensión, desorden, "Low Stock", "Overselling" o "Caos de Datos/UI".
- **Visual:** Laptops con interfaces que pueden presentar deformaciones de texto/números típicas de la alucinación de IA en dashboards complejos (referencias visuales de image_24.png y image_35.png), alertas rojas con números específicos y barras de progreso. Tablas de productos complicadas o con datos mixtos.
- **Colores de Acento:** Rojo vibrante para alertas y gráficos.
- **Doodles:** Rayos, cruces y flechas de bajada negras.

### 2. Escenario: SOLUCIÓN / ORDEN / SOFTWARE

- **Aplicación:** Mensajes de eficiencia, OmniOrders como solución central, sincronización automática y orden.
- **Visual:** Laptops con interfaces de usuario limpias y detalladas de OmniOrders. Mapas de integración que muestran flujos cross-platform (ej: image_25.png) con logos claros y badges de estado: "ACTIVE", "SYNCHRONIZED", "ENABLED", "PROPAGATION". Gráficas de pie y métricas de resumen en dashboards completos (como en image_35.png). Botones/badges verdes de "Sincronizado" o "Healthy".
- **Colores de Acento:** Verde esmeralda y blanco.
- **Doodles:** Flechas circulares que indican "Sincronización" o checks.

### 3. Escenario: MÉTRICAS Y DATOS / IMPUESTOS / CÁLCULOS (Manual Entry Tax) (NUEVO)

- **Aplicación:** Mensajes sobre el costo oculto de la entrada manual de datos y cálculos matemáticos.
- **Visual:** Cajas centrales blancas con bordes punteados (dashed lines) o sólidos. Contienen fórmulas, números grandes (estilo pixelado/digital) o diagramas de flujo/reglas. Post-its amarillos o rosas detallando timeframes ("MON 9 AM") o fuentes de datos ("Parsli 2026", "Conexiom 2025"). Formateo específico de cálculos: subrayado de pasos, circulado del resultado final.
- **Notebook Style:** Para cálculos detallados, usar una hoja de libreta de espiral con bolígrafo negro y un círculo rojo resaltando el resultado final (como en image_22.png).

### 4. Escenario: PLAYBOOKS DE REGLAS (NUEVO)

- **Aplicación:** Explicación detallada de reglas de negocio específicas (ej. SKU playbook, inventory home).
- **Visual:** Diagramas específicos para cada regla. Título de regla negrita en la parte superior. Caja de Regla/Diagrama con bordes punteados o sólidos. Tipos de diagramas: estructurales, de flujo cross-platform, diagramas de decisión (flow charts/decision trees), iconos ilustrativos (ej. estantería de almacén), diagramas matemáticos de flujo, diagramas ilustrativos de 'retiro' de SKU. Post-its amarillos y rosas con caligrafía manual detallando la regla (ej: "PRODUCT-COLOR-SIZE", "one question, clear answer.", "assign a home now.", "reorder at 120, not 0.", "never reuse."). Comparativas de wrong vs right SKU format en tablas. Full dashboard overview. Pie charts con segmentos limpios. Métricas detalladas. Green sticky note: "WE NEED SOFTWARE".

### 5. Escenario: PROMOCIÓN / CIERRE / TEXTO PURO

- **Aplicación:** Slides de cierre para marketing, call-to-actions y slides de texto puro.
- **Visual:** Cuadros blancos limpios con texto grande en negrita. Doodles ilustrativos negros y grandes (como notepad, coffee cup, calendar).
- **Colores de Acento:** Texto negro o dorado, checks.
- **Doodles:** Globos y confeti estilo sketch negro (referencia visual anterior) o checks grandes y chispas. standing 'omniorders' logo with tagline. standing 'omniorders' logo standing alone. standing 'omniorders' logo with 'Visita nuestro sitio web' alongside other illustrative icons. standing 'omniorders' logo with 'Visit our website' standing alongside other illustrative icons. standing 'omniorders' logo standing alongside a notepad, coffee cup, and calendar.

## 💎 Especificaciones Técnicas de Marca

### 🎨 Paleta de Colores (HEX)
- **Fondo Teal (Principal):** `#01bb9d` (Verde azulado OmniOrders).
- **Blue Blob (Contraste):** `#0060a8` (Azul vibrante para resaltar).
- **Post-it Amarillo:** `#FFD54F` (Para notas de métricas).
- **Post-it Rosa:** `#FF80AB` (Para notas de urgencia/SKU).
- **Rojo Alerta:** `#FF4757` (Para errores y bajas de stock).

### 🖋️ Tipografía (Fuentes)
- **Títulos y UI Corporativa:** `Exo` (Sans-serif moderna, peso Bold/Negrita).
- **Cuerpo de Texto UI:** `Inter` o `Roboto` (Peso Regular).
- **Notas y Post-its:** `Indie Flower` o `Reenie Beanie` (Estilo caligrafía manual/hand-drawn).
- **Datos Numéricos:** `JetBrains Mono` o `Courier New` (Para ese look de "dato exacto" o pixelado).
