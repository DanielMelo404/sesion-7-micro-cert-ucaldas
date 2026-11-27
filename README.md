# Sesión 7 · Microcertificación IA local (Universidad de Caldas)

Ejercicios de la sesión. Cada cuaderno se abre directo en Google Colab.

En Colab elige **Entorno de ejecución → Cambiar tipo de entorno → GPU T4** antes de correr la primera celda.

## Ejercicios

### A · El mismo modelo en 4 y 8 bits

Corre **Gemma 4 E2B** en tres cuantizaciones (Q8_0, Q4_0 y Q4_K_M) y compara velocidad (tokens por segundo), memoria (GB) y aciertos en 10 preguntas cortas. Tiempo estimado: 30 minutos.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DanielMelo404/sesion-7-micro-cert-ucaldas/blob/main/A_mismo_modelo_4_y_8_bits.ipynb)

### B · Un agente mínimo, sin framework

Construye un agente en Python que usa una herramienta por la API local de Ollama (`http://localhost:11434`) y deja una tabla de calidad, memoria y latencia con Q8_0, Q4_0 y Q4_K_M.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DanielMelo404/sesion-7-micro-cert-ucaldas/blob/main/B_agente_minimo_sin_framework.ipynb)

### C · Tu modelo de la S5 en GGUF, servido con Ollama

Profundización opcional: descarga el modelo, fusiona LoRA si aplica, convierte a GGUF y pruébalo en Ollama.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DanielMelo404/sesion-7-micro-cert-ucaldas/blob/main/C_modelo_S5_a_GGUF_con_Ollama.ipynb)
