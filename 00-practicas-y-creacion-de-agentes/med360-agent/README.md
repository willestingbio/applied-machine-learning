# med360-agent · Dr. Medici

**Práctica: creación de agentes con RAG**  
Agente de IA para [Medicamentum360](https://medicamentum360.com), plataforma SaaS de e-learning médico en Colombia. Desarrollado para el **Challenge Alura Agente** del programa **Oracle Next Education (ONE)** de **Alura Latam**.

[Repositorio del proyecto →](https://github.com/willestingbio/med360-agent)

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-Llama_3.3_70B-F55036)
![Gradio](https://img.shields.io/badge/Gradio-6-FF7C00?logo=gradio&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![OCI](https://img.shields.io/badge/Deploy-Oracle_Cloud-F80000?logo=oracle&logoColor=white)

---

## Qué resuelve

`medicalMen` (Dr. Medici) es un chatbot especializado que responde preguntas sobre la plataforma Medicamentum360. Combina un **LLM vía Groq** con una **base de conocimiento local** construida a partir de documentación oficial, para responder con contexto específico del producto en lugar de conocimiento genérico del modelo.

## Arquitectura

```text
Usuario
   │
   ▼
Nginx (reverse proxy + caché, WebSocket para Gradio)
   │
   ▼
Docker container
   ├── Gradio UI
   └── Chat engine
         ├── Respuestas directas (saludos / identidad)
         ├── Groq · Llama 3.3 70B  (motor principal)
         └── KB TF-IDF local        (fallback)
```

Despliegue en Oracle Cloud (OCI, free tier) con Docker + Nginx.

## Pipeline de respuesta

1. El usuario escribe una pregunta.
2. Si es saludo o consulta de identidad → respuesta directa predefinida.
3. Búsqueda TF-IDF sobre la base de conocimiento local (237 chunks, 5 documentos Markdown, 1.525 líneas).
4. Groq (Llama 3.3 70B) recibe el system prompt + contexto recuperado + pregunta.
5. Si el LLM falla → respuesta desde la base de conocimiento o mensaje de ayuda.

## Stack

| Capa | Tecnología |
|---|---|
| Lenguaje | Python 3.12 |
| LLM | Groq · Llama 3.3 70B |
| Recuperación | TF-IDF sobre base de conocimiento local |
| Interfaz | Gradio 6 (tema oscuro) |
| Infraestructura | Docker · Nginx · Oracle Cloud (OCI) |
| Licencia | MIT |

## Qué demuestra esta práctica

- Diseño de un agente de dominio con **RAG ligero** y degradación controlada cuando el LLM no está disponible.
- Separación entre interfaz, motor de chat y recuperación dentro de un mismo contenedor.
- Empaquetado y despliegue real: Docker, reverse proxy y nube.
- Comunicación técnica: documentación de arquitectura, flujo de consulta y decisiones.

## Notas

- Esta ficha resume el proyecto; el código, la configuración y las instrucciones de ejecución están en el [repositorio original](https://github.com/willestingbio/med360-agent).
- Es una práctica de formación (Challenge Alura Agente), no un producto clínico: no sustituye valoración médica profesional.

---

**Autor:** William Francisco Ospino López · [@willestingbio](https://github.com/willestingbio)
