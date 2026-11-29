<img src="assets/icon.svg" width="64" height="64" alt="">

# Simulador Multi-Materia — Física (F1025B), Cálculo (MA1054) y Programación (Python)

Simulador interactivo **100% autocontenido en un solo archivo HTML** ([`index.html`](index.html)), sin descargas ni instalaciones adicionales.

## Materias y Contenido

### 1. Física (F1025B)
- **5 Exámenes de Práctica** (11 problemas c/u = 55 problemas): Vectores, MRUA, Tiro Parabólico, Dinámica (plano inclinado, fricción, poleas, sistemas $2\times 2$), Trabajo y Energía (gráfica $F_x$ vs $x$ y fuerzas constantes), Momento Lineal/Colisiones 1D e Impulso.
- **4 Exámenes de Simulación Cronometrada** (6 problemas c/u = 24 problemas, sugerido 60 min).
- **Diagramas SVG** en cada problema y **diagramas explicativos adicionales** al activar el botón **"💡 ¿Cómo llegar a la solución?"** cuando fallas un inciso.
- **Formulario Oficial F1025B** integrado.

### 2. Cálculo (MA1054)
- **5 Exámenes de Práctica** (20 problemas c/u = 100 problemas): Diferenciales y propagación de errores, Teorema Fundamental del Cálculo (Partes 1 y 2), sustitución algebraica, integración por partes, integrales trigonométricas, sustitución trigonométrica, fracciones parciales y área entre curvas.
- **3 Exámenes de Simulación Cronometrada** (12 problemas c/u = 36 problemas, configurados para **1 h 30 min / 90 min**).
- **Pestaña lateral desplegable del Formulario MA1054 AD2026** (con recuadro informativo indicando que esas fórmulas son las que se pueden ver durante el examen real).
- Evaluador algebraico integrado (acepta expresiones equivalentes, $+C$, `pi/8`, `ln|x|`, etc.).

### 3. Programación (Python)
- **Explicaciones Interactivas** (6 módulos ejecutables en vivo con mini-retos): Variables y E/S, `if/elif/else`, ciclos `for`/`while`, listas y matrices, funciones (`def`/`return`) y librería `csv` (lectura y creación de documentos).
- **5 Prácticas Integradoras** (inspiradas en la práctica de monitoreo de consumo eléctrico con CSV, matrices, menús `while` y exportación de reportes CSV): editor de código en el navegador, prueba automática y guía paso a paso por partes.
- **3 Exámenes de Simulación Cronometrada** (sugerido 75 min) con **rúbrica automática de 100 pts** (lectura CSV 20 pts, modularización y control de flujo 20 pts, 3 casos de prueba funcionales 45 pts y cumplimiento de restricciones sin `sum`/`max`/`min`/`pandas`/`numpy` 15 pts).

## Botón de Explicación Guiada al Fallar
En **todas las materias**, cuando calificas un examen o entregas una simulación y fallas algún inciso o criterio, aparece automáticamente el botón **"💡 ¿Cómo llegar a la solución? (Explicación guiada)"** con la estrategia de resolución (y diagrama explicativo en Física).

## Cómo compartir con tus compañeros
El archivo [`index.html`](index.html) funciona directamente en cualquier navegador sin instalar Python ni descargar nada:
1. **Envío directo:** comparte `index.html` por WhatsApp, Telegram, correo o Drive, o usa **"Compartir con Compañeros" → "Descargar HTML para compartir"** dentro de la app.
2. **Enlace web:** súbelo a **GitHub Pages** o **Netlify Drop** (`app.netlify.com/drop`).
