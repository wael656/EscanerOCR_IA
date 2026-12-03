# HotelMar — Prototipos de Automatización y Pricing

Prototipos funcionales desarrollados en Python con **Gradio** orientados a agilizar procesos operativos y de gestión comercial en un entorno hotelero:

1. **Escáner Inteligente de Check-in (OCR de DNI):** lectura automática de documentos de identidad y extracción de datos clave para reducir el registro manual en recepción.
2. **HotelMar Smart Pricing:** simulación de precios dinámicos por habitación en función de la ocupación, temporada, día de la semana, eventos locales, competencia y antelación de reserva.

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

## Ejecución rápida

1. Instala las dependencias necesarias:
   ```bash
   pip install gradio easyocr
