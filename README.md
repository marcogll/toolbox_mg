<p align="center">
  <a href="https://soul23.mx">
    <picture>
      <source
        media="(prefers-color-scheme: dark)"
        srcset="https://raw.githubusercontent.com/marcogll/mg_data_storage/refs/heads/main/soul23/logo/soul23_logo_wh.png">
      <source
        media="(prefers-color-scheme: light)"
        srcset="https://raw.githubusercontent.com/marcogll/mg_data_storage/refs/heads/main/soul23/logo/soul23_logo_blk.png">
      <img
        src="https://raw.githubusercontent.com/marcogll/mg_data_storage/refs/heads/main/soul23/logo/soul23_logo_blk.png"
        width="110"
        alt="Soul:23">
    </picture>
  </a>
</p>

<h1 align="center">Toolbox Mg</h1>


[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/LICENSE)

<p align="center">
  Caja de herramientas para operaciones: generador de QR, conversor de video a audio y más.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/FastAPI-3a3a3a?style=flat-square&logo=fastapi&logoColor=white">
  <img src="https://img.shields.io/badge/OpenAI-3a3a3a?style=flat-square&logo=openai&logoColor=white">
  <img src="https://img.shields.io/badge/Python-3a3a3a?style=flat-square&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Telegram-3a3a3a?style=flat-square&logo=telegram&logoColor=white">
</p>

---

## Description

Caja de herramientas para operaciones del servidor: Round QR Generator y Video to Audio Converter, entre otras utilidades, servidas vía FastAPI con Python.

## Herramientas

### [Round QR Generator](./round_qr_gen/)
Generador de códigos QR con diseño redondeado (estilo "blob") que produce archivos SVG. Incluye una interfaz TUI interactiva construida con Textual.

**Características:**
- QR codes con módulos redondeados
- Ojos de posicionamiento estilizados
- Salida en formato SVG vectorial
- Interfaz interactiva en terminal

### [Video to Audio Converter](./video%20to%20audio%20converter/)
Herramienta para convertir videos a audio y transcribir el contenido usando APIs de reconocimiento de voz.

**Características:**
- Convierte múltiples formatos de video a MP3
- Transcripción automática con timestamps usando OpenAI Whisper o OpenRouter
- Procesamiento por lotes de videos en carpeta
- Soporte para múltiples idiomas

## Requisitos

Cada herramienta tiene sus propias dependencias. Consulta los README individuales y archivos `requirements.txt` para más detalles.

## Uso

Cada herramienta es independiente. Navega a la carpeta correspondiente y sigue las instrucciones en su README.




