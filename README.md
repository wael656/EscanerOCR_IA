# HotelMar — Prototipos de Automatización y Pricing

Prototipos funcionales desarrollados en Python con **Gradio** orientados a agilizar procesos operativos y de gestión comercial en un entorno hotelero:

1. **Escáner Inteligente de Check-in (OCR de DNI):** lectura automática de documentos de identidad y extracción de datos clave para reducir el registro manual en recepción.
2. **HotelMar Smart Pricing:** simulación de precios dinámicos por habitación en función de la ocupación, temporada, día de la semana, eventos locales, competencia y antelación de reserva.

---

## Cómo probar y ejecutar el proyecto (paso a paso en Google Colab)

No necesitas instalar nada en tu ordenador ni configurar Python en local. Puedes abrir y ejecutar el proyecto directamente en el navegador siguiendo estos pasos:

1. **Abre el archivo del cuaderno:** en este repositorio, haz clic sobre el archivo **`Prototip.ipynb`** *(cambia este nombre si lo guardaste con otro)*.
2. **Ábrelo en Google Colab:**
   - Si aparece el botón azul **"Open in Colab"** arriba del archivo, púlsalo directamente.
   - Si no aparece, entra en [colab.research.google.com](https://colab.research.google.com), ve a la pestaña **GitHub**, pega la URL de este repositorio y selecciona el archivo `.ipynb`.
3. **Conecta el entorno:** una vez dentro de Google Colab, pulsa el botón **"Conectar"** en la esquina superior derecha y espera unos segundos hasta que aparezca un check verde.
4. **Ejecuta todas las celdas:** en el menú superior, haz clic en **Entorno de ejecución > Ejecutar todas** (o pulsa `Ctrl + F9`).
   - *Nota:* La primera celda instalará automáticamente las librerías necesarias (`gradio` y `easyocr`), por lo que tardará alrededor de 30–60 segundos la primera vez.
5. **Usa la aplicación interactiva:** baja hasta el final de las celdas ejecutadas; aparecerá la interfaz visual de **Gradio** integrada en la pantalla (junto con un enlace público temporal `gradio.live`) donde podrás subir una imagen de prueba para el escáner OCR o mover los deslizadores del simulador de precios.

---

## Módulos incluidos

### 1. Escáner de Check-in con OCR
- **Tecnologías:** `Python`, `EasyOCR`, `Gradio`, `re` (expresiones regulares).
- **Funcionamiento:**
  - Recibe una imagen de un documento de identidad mediante una interfaz web interactiva.
  - Aplica reconocimiento óptico de caracteres (OCR) en español (`easyocr.Reader(['es'])`).
  - Localiza patrones de DNI (`8 dígitos + letra`) y filtra palabras genéricas/ruido para proponer nombre y apellidos en un resumen tipo pantalla PMS.

### 2. Sistema de Precios Dinámicos (`HotelMar Smart Pricing`)
- **Tecnologías:** `Python`, `Gradio`.
- **Funcionamiento:**
  - Calcula un precio recomendado (€) y un nivel de demanda (`Baja`, `Media`, `Alta`, `Muy alta`) a partir de variables como:
    - Ocupación del hotel (`%`)
    - Temporada (`Baja`, `Media`, `Alta`)
    - Día de la semana y antelación de reserva (días)
    - Eventos locales (ej. eventos en Sitges) y clima
    - Precio medio de la competencia (ponderación mixta con precio mínimo de suelo)
  - Devuelve el importe ajustado, el nivel de demanda y una recomendación comercial breve.

---

## Contexto del proyecto

Prototipo académico colaborativo desarrollado en el marco del CFGS de **Desarrollo de Aplicaciones Multiplataforma (DAM)** en el Institut TIC de Barcelona, enfocado en validación rápida de flujos y automatización de tareas.
