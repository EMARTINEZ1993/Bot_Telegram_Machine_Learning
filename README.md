# 🤖 Chat Analyzer Bot

**Chat Analyzer Bot** es un bot de Telegram que utiliza Inteligencia Artificial y Procesamiento de Lenguaje Natural (NLP) para analizar mensajes de texto en español. El bot detecta emociones, toxicidad, intención comunicativa, nivel de ghosting y riesgo de conflicto, **ofreciendo sugerencias sobre cómo responder** a cada mensaje.

---

## 📋 Tabla de Contenidos

- [Características](#-características)
- [Tecnologías Utilizadas](#-tecnologías-utilizadas)
- [Arquitectura del Proyecto](#-arquitectura-del-proyecto)
- [Instalación](#-instalación)
- [Configuración](#-configuración)
- [Uso](#-uso)
- [Ejemplos de Mensajes](#-ejemplos-de-mensajes)
- [Estructura del Proyecto](#-estructura-del-proyecto)
- [Posibles Mejoras](#-posibles-mejoras)
- [Licencia](#-licencia)
- [Contacto](#-contacto)

---

## ✨ Características

| Característica | Descripción |
|----------------|-------------|
| 🎭 **Análisis Emocional** | Detecta 7 emociones: positivo, tristeza, enojo, sorpresa, disgusto, miedo, neutral |
| 🚫 **Detección de Toxicidad** | Identifica lenguaje ofensivo, agresivo o dañino |
| 🧠 **Clasificación de Intención** | Reconoce 12 intenciones: afecto, reclamo, celos, agresión, ruptura, manipulación, control, desinterés, inseguridad, curiosidad, tristeza, normal |
| 💔 **Métrica de Ghosting** | Calcula probabilidad de desinterés o distanciamiento (0-95%) |
| 🔥 **Evaluación de Riesgo** | 3 niveles: 🔴 Alto, 🟡 Medio, 🟢 Bajo |
| 💬 **Sugerencias de Respuesta** | Te dice **cómo responder** al mensaje que recibiste |
| 📊 **Interfaz Amigable** | Respuestas formateadas con emojis y barras de progreso |

---

## 🛠️ Tecnologías Utilizadas

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| **Python** | 3.11+ | Lenguaje principal |
| **pysentimiento** | 0.7.3 | NLP para español (emociones y hate speech) |
| **Transformers** | 4.6.1+ | Modelos BERT para análisis de texto |
| **PyTorch** | 2.0+ | Deep learning |
| **python-telegram-bot** | 20.7 | Framework del bot |
| **scikit-learn** | - | Utilidades de ML |

---

## 🏗️ Arquitectura del Proyecto
