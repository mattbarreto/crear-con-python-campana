# 🐍 Crear con Python — Polo Tecnológico Educativo Campana

Bienvenidos y bienvenidas al repositorio oficial del taller **"Crear con Python: De Cero a Hero"**, dictado en el **Polo Tecnológico Educativo de la Ciudad de Campana (2026)**.

Este espacio está diseñado para aprender a programar en Python desde cero absoluto, no mediante teorías abstractas, sino construyendo aplicaciones web interactivas y herramientas con Inteligencia Artificial utilizando **Gradio**.

---

## ✦ Información del Autor y de la Sesión

* **Facilitador:** Matías Barreto (Especialista en Interactividad y Nuevos Medios)
* **Contacto:** [matiasbarreto@gmail.com](mailto:matiasbarreto@gmail.com)
* **Web:** [www.matiasbarreto.com](https://www.matiasbarreto.com)
* **Institución:** Polo Tecnológico Educativo, Campana — 2026

---

## ◈ Mapa de Ruta del Aprendizaje

El taller está dividido en módulos progresivos e independientes. Cada cuaderno incluye analogías cotidianas, explicaciones paso a paso sin elipsis cognitivas, y consignas de reflexión.

| # | Cuaderno / Proyecto | Descripción | Lanzamiento en Colab |
|---|---------------------|-------------|:--------------------:|
| **00** | **✦ Bienvenida a la Programación** | Configuración inicial, el Zen de Python y primer contacto con el código. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mattbarreto/crear-con-python-campana/blob/main/00_bienvenida.ipynb) |
| **01** | **✦ App de Saludo** | Concepto de variables, funciones y el flujo básico de interfaz con Gradio. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mattbarreto/crear-con-python-campana/blob/main/01_app_saludo.ipynb) |
| **02** | **✦ App de Generación QR** | Importación de librerías externas y manipulación de datos para crear códigos QR. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mattbarreto/crear-con-python-campana/blob/main/02_app_qr.ipynb) |
| **03** | **✦ App de Filtros de Imagen** | Procesamiento digital de imágenes con OpenCV y lógica condicional. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mattbarreto/crear-con-python-campana/blob/main/03_app_filtros_imagen.ipynb) |
| **04** | **✦ Extractor de Datos de CVs** | Introducción a los Modelos de Lenguaje (NLP) y extracción de información con Hugging Face. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mattbarreto/crear-con-python-campana/blob/main/04_app_extractor_cv.ipynb) |
| **05** | **✦ Próximos Pasos** | Guía de cierre, instalación de VS Code local, conceptos de git y despliegue gratuito. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mattbarreto/crear-con-python-campana/blob/main/05_proximo_paso.ipynb) |
| **Bonus** | **✦ Transcripción con Whisper** | Autogestionado: desgrabación de audios usando redes neuronales profundas (Requiere GPU). | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mattbarreto/crear-con-python-campana/blob/main/bonus/app_desgrabacion_whisper.ipynb) |

> [!NOTE]
> **Vinculación con Google Colab activa:** Los botones de lanzamiento rápido de la tabla superior están configurados con tu repositorio de GitHub para que los estudiantes abran cada cuaderno directamente en Colab.

---

## ⬢ Cómo Utilizar Estos Materiales

### Método A: Desde la Nube (Google Colab) — Recomendado para el Taller
Este enfoque no requiere ninguna configuración previa en tu computadora personal:

1. Hacé clic en cualquiera de las insignias **"Open in Colab"** en la tabla de arriba.
2. Una vez que se abra el cuaderno en Colab, andá al menú superior y seleccioná **Archivo -> Guardar una copia en Drive**.
3. ¡Listo! Ya podés editar, ejecutar y modificar el código sin alterar el archivo original.

---

### Método B: Ejecución Local (VS Code) — Para continuar explorando en casa
Si querés ejecutar estos cuadernos localmente en tu computadora:

#### 1. Clonar el repositorio
Abrí la terminal de tu sistema y cloná los materiales:
```bash
git clone https://github.com/TU_USUARIO/TU_REPO.git
cd TU_REPO
```

#### 2. Crear y activar un entorno virtual
Para mantener tus librerías aisladas y evitar conflictos:
* **En macOS/Linux:**
  ```bash
  python3 -m venv .venv
  source .venv/bin/activate
  ```
* **En Windows (Command Prompt):**
  ```cmd
  python -m venv .venv
  .venv\Scripts\activate
  ```

#### 3. Instalar las dependencias
Instalá todas las librerías necesarias con un solo comando:
```bash
pip install -r requirements.txt
```

#### 4. Ejecutar el Servidor de Notebooks
Abrí la carpeta del proyecto en **Visual Studio Code** e instalá la extensión oficial de **Jupyter**. Luego, abrí cualquiera de los archivos `.ipynb` y seleccioná el kernel `.venv` creado en los pasos anteriores para ejecutar las celdas.

---

## ✧ Filosofía y Estilo Didáctico
Todos los materiales en este repositorio fueron construidos siguiendo la **Guía Maestra de Estilo para Educación No Formal**, garantizando:
* **Código explicable:** Sin construcciones ultra-complejas de una sola línea (*elipsis cognitiva*).
* **Grounding conceptual:** Cada concepto técnico abstracto es precedido por una analogía de la vida cotidiana.
* ** prints pedagógicos:** Mensajes claros de confirmación en la consola para saber exactamente qué está sucediendo tras bambalinas.
* **Consignas ✎ Para pensar:** Preguntas estratégicas al final de cada bloque para fomentar la reflexión y evitar la ejecución ciega de celdas.
