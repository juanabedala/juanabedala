# Hola, soy Juan Abedala 👋

### Ingeniero Agrónomo | Posgrado en Robótica e Inteligencia Artificial

Desarrollo soluciones tecnológicas aplicadas al agro (**AgTech / Agricultura y Viticultura de Precisión**), combinando **hardware IoT**, **posicionamiento satelital GNSS/RTK**, **fotogrametría con drones**, **Sistemas de Información Geográfica (SIG)** y **visión artificial** para resolver problemas reales en campo.

Mi enfoque une el rigor agronómico con la ingeniería aplicada: transformar datos de campo en decisiones precisas sobre monitoreo de plagas, trazabilidad de maquinaria, fertilización y manejo sitio-específico.

---

## 🛠️ Stack Tecnológico y Especialidades

* **Inteligencia Artificial & Visión Artificial:** Python, YOLOv8 (detección y segmentación), OpenCV, Edge AI (Raspberry Pi).
* **Hardware, IoT & GNSS:** ESP32 Mini, u-blox M9N, u-blox ZED-F9P (RTK / NTRIP), integración eléctrica en maquinaria agrícola, diseño 3D y conectividad 4G.
* **Drones, Fotogrametría & GIS:** OpenDroneMap (ODM), QGIS, generación de DTM/DEM/CHM, manejo de archivos KML y georreferenciación de precisión centimétrica.
* **Desarrollo Web & Automatización:** Node.js, Python, plataformas online de monitoreo y asistentes conversacionales (WhatsApp).

---

## 🚀 Portafolio de Proyectos Destacados

### 1. 🍇 Viticultura de Precisión con Drones: Altura Vegetativa y Plantas Faltantes
Flujo geoespacial y de visión artificial sobre imágenes de drones en **viñedos** para estimar la **altura de vegetación por zona** (resta de capas DEM − DTM en **QGIS** a partir de **OpenDroneMap**) y detectar **plantas faltantes** mediante un modelo de segmentación entrenado en **YOLOv8**. Orientado a definir **fertilización diferenciada y prácticas de manejo** en viticultura de precisión.
* **Stack:** `Drones` · `OpenDroneMap` · `QGIS` · `YOLOv8`
* **Estado:** Proyecto Showcase (propiedad intelectual protegida).

### 2. 🛰️ Sistema GPS RTK de Precisión Centimétrica (u-blox ZED-F9P)
Receptor GNSS RTK validado **en producción** con software de conexión a estaciones base geodésicas (ej. **Instituto Geográfico Militar**). Permite relevar puntos de control en tierra (*GCP / banderas*) con precisión centimétrica para ajustar vuelos de **drones sin RTK** en **OpenDroneMap**.
* **Stack:** `u-blox ZED-F9P` · `RTK` · `OpenDroneMap` · `Fotogrametría`
* **Estado:** **En producción** (Showcase).

### 3. 🚜 Sistema GPS para Seguimiento de Activos y Maquinaria Agrícola
Dispositivo IoT embarcado con **u-blox M9N** y **ESP32 Mini**, alimentado directamente desde el sistema eléctrico del tractor (se enciende y apaga con el contacto), conectado a una **plataforma online** para monitoreo y trazabilidad de **aplicaciones fitosanitarias y siembra** en viñedos y montes frutales.
* **Stack:** `ESP32 Mini` · `u-blox M9N` · `IoT` · `Plataforma Web`
* **Estado:** **En producción** (Showcase).

### 4. 📸 Trampa Inteligente IoT 4G para *Cryptoblabes gnidiella*
Prototipo impreso en 3D con cámara, feromona atrayente y conectividad 4G que envía una fotografía por hora desde el viñedo hacia un servidor con un modelo de IA entrenado para el conteo automático de adultos de *Cryptoblabes gnidiella*, apoyando la toma de decisiones en **Manejo Integrado de Plagas (MIP)**.
* **Stack:** `IoT 4G` · `Impresión 3D` · `Visión Artificial` · `MIP`
* **Estado:** Prototipo validado en campo (Showcase)[cite: 6].

### 5. 🐜 Detección Georreferenciada de Hormigas Cortadoras en Viñedos
Sistema de visión artificial en el borde (**Edge AI**) sobre **Raspberry Pi** con **YOLOv8** que captura imágenes con coordenadas GPS, detecta focos de hormigas cortadoras y genera mapas **KML** para manejo sitio-específico en Google Earth/SIG. Incluye un **banco de imágenes de acceso abierto** publicado en [Mendeley Data](https://data.mendeley.com/datasets/b243r463d2/1)[cite: 7].
* **Stack:** `Python` · `YOLOv8` · `Raspberry Pi` · `OpenCV` · `KML`
* **Dataset:** [Ver en Mendeley Data](https://data.mendeley.com/datasets/b243r463d2/1)[cite: 7]

### 6. 💬 Asistente Virtual WhatsApp - Neuro.uy
Sistema de atención automatizada para **[Neuro.uy](https://neuro.uy)** a través de WhatsApp, con arquitectura híbrida: **Node.js** para la gestión de eventos y conexión de mensajería, y **Python** para el motor lógico e inteligencia detrás de las respuestas[cite: 7].
* **Stack:** `Node.js` · `Python` · `WhatsApp` · `Automatización`[cite: 7]

---

## 🔒 Nota sobre Propiedad Intelectual
Varios de los proyectos presentados se encuentran en uso productivo o comercial. Por motivos de propiedad intelectual, sus códigos fuente, diseños electrónicos, datasets privados y pesos de modelos entrenados se mantienen en repositorios privados. Disponible para demostraciones técnicas bajo solicitud[cite: 6].

---

## 📫 Contacto

* 🌐 **Web:** [neuro.uy](https://neuro.uy)
* 💻 **GitHub:** [@Juanabedala](https://github.com/Juanabedala)
* *(Puedes agregar aquí tu enlace de LinkedIn o correo profesional)*
