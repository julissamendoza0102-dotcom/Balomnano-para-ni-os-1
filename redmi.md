# 🤾‍♂️ ¡Aprende Balonmano! — Infografía Interactiva PWA

¡Una herramienta didáctica, interactiva y moderna diseñada especialmente para niños y niñas de **8 a 12 años** (Educación Primaria)! Esta aplicación web condensa los aspectos más importantes del balonmano de una manera visualmente atractiva, estructurada y lúdica.

Desarrollada bajo estándares técnicos rigurosos, funciona de forma **100% autónoma y offline** como una **PWA (Progressive Web App)** integrada en un único archivo modular.

---

## 🎯 Enfoque Pedagógico (Principios de Mayer)

El diseño y la disposición de la información siguen estrictamente los principios de **Diseño Instruccional de Richard Mayer** para optimizar el aprendizaje multimedia en entornos infantiles:

* **Principio de Coherencia:** Se eliminó cualquier tipo de texto excesivo o decoración innecesaria. Cada elemento visual tiene un propósito estrictamente didáctico.
* **Idea Central Unificada:** Toda la experiencia gira en torno a un concepto clave: *El objetivo principal del balonmano es meter un gol con las manos*.
* **Personalización y Narrativa:** Una mascota animada (**Leo el León**) actúa como agente guía de la interfaz, utilizando un tono conversacional, lúdico y accesible.
* **Segmentación Lineal:** La lectura de la infografía es vertical y continua (de arriba hacia abajo), evitando menús complejos que puedan distraer o sobrecargar cognitivamente al estudiante.

---

## ✨ Efectos Visuales Avanzados e Interactividad

La aplicación integra animaciones modernas mediante CSS nativo para incentivar la exploración táctil y visual de los niños sin comprometer la limpieza de la interfaz:

1.  **Holographic Card (Tarjeta Holográfica):** Aplicada en la caja de la *Idea Central*. Genera un brillo dinámico de gradiente y un escalado suave (`transform: scale(1.03)`) al pasar el cursor o interactuar.
2.  **Liquid Morph (Morfosis Líquida):** Implementada en el botón de acción para instalar la aplicación. Utiliza un `conic-gradient` rotativo interno que cambia de forma orgánica al interactuar, invitando al clic.
3.  **Explosive Text Effect (Texto Explosivo):** Las letras de la palabra **¡GOL!** reaccionan de manera independiente, aumentando su tamaño y rotando de forma elástica cuando el usuario pasa el cursor sobre ellas.
4.  **Trivia Evaluativa:** Un mini-cuestionario interactivo con retroalimentación inmediata (colores verde/rojo para aciertos y errores) y rotación continua de preguntas, ideal para dinámicas en el aula.

---

## 🛠️ Especificaciones Técnicas

* **Arquitectura Monolítica:** Todo el sistema (HTML5, CSS3, JavaScript Vanilla y elementos multimedia SVG) está contenido dentro de un único archivo `balonmano-ninos.html`. No requiere conexiones externas ni instalaciones de servidor intermedias.
* **Soporte Offline Robusto:** Cuenta con un *Service Worker* nativo incrustado en memoria a través de una URL de objeto BLOB. La app se almacena en el caché local del navegador tras la primera carga.
* **PWA Instalable:** Incluye un archivo *Web App Manifest* embebido mediante codificación en Base64 (`Data URI`). Esto permite capturar el evento `beforeinstallprompt` y mostrar un banner nativo para agregar la aplicación directamente a la pantalla de inicio en teléfonos, tabletas o computadoras.
* **Estilo Responsivo y Accesible:** Diseñado sobre la rejilla móvil de Bootstrap 5. Utiliza tipografías altamente legibles (`Baloo 2` y `Nunito`) con tamaños mínimos de 20px y áreas táctiles optimizadas (mínimo 44px).
* **Respeto a la Accesibilidad:** Incluye atributos `aria-label`, estados dinámicos `aria-live="polite"` para la trivia, y detiene de forma automática todas las animaciones y transformaciones de pantalla si el dispositivo del usuario tiene activa la directiva de accesibilidad `@media (prefers-reduced-motion: reduce)`.

---

## 📚 Fuentes Informativas y Bibliográficas

El contenido técnico, las reglas del juego y la información histórica integrada en la infografía se basan estrictamente en fuentes de alta confiabilidad:

1.  **Stanford University Open Virtual Assistant Lab (STORM):** Datos técnicos, históricos y evolutivos del balonmano desde sus orígenes en la antigua Grecia hasta su consolidación competitiva moderna. [Consulta la fuente oficial](https://storm.genie.stanford.edu/article/1594149).
2.  **Diario El Mundo (Material de Iniciación Deportiva Escolar):** Estructuración de las dimensiones del campo, reglas del área de 6 metros, línea de penalti de 7 metros y técnicas de lanzamiento (Apoyo, Cadera y Suspensión). *Coordinación de F.A. Anguis y Textos de Carolina G. Miranda.*

---

## ✍️ Créditos del Proyecto

* **Autora:** Amelia Mendoza Melgarejo
* **Año de Elaboración:** 2026
* **Área:** Iniciación Deportiva / Diseño de Materiales Educativos Digitales