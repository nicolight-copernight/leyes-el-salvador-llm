# Plan — Leyes de El Salvador LLM

## Objetivo

Responder preguntas sobre derecho salvadoreño, en español, citando el artículo exacto y verificable. No inventar artículos, decretos ni jurisprudencia.

## Principio

- **RAG para los hechos, fine-tune para la forma.**
- El modelo no debe memorizar las leyes. Las leyes viven en el corpus, con fuente y vigencia.
- Una cita inventada es un fallo. Una respuesta que dice "no está en el corpus" es un acierto cuando es verdad.

## Fases

### Fase 0 — Andamio (esta)

Repo público, licencia AGPLv3 para el código, README, plan y reglas del corpus. Sin modelo y sin corpus todavía.

### Fase 1 — Corpus

- Descargar textos oficiales: Constitución, Código Penal, Código Procesal Penal.
- Limpiar y dividir por artículo. Cada fragmento lleva: ley, decreto, artículo, texto, fuente, fecha de publicación y reformas conocidas.
- Guardar la ficha de cada ley en `data/`. No subir PDFs sin ficha.
- Incluir también resoluciones de la Sala de lo Constitucional, decretos del Ejecutivo y acuerdos del Consejo de Ministros, cada uno con su fuente, fecha y estado de vigencia.

### Fase 2 — RAG

- Búsqueda híbrida: palabras clave + embeddings en español.
- Re-ranking de los artículos recuperados.
- Prompt que exige citar y que prohíbe responder sin fuente.
- Verificación posterior de cada cita contra el corpus.

### Fase 3 — Evaluación

- 100 preguntas iniciales con respuesta y cita verificadas por una persona.
- Métricas: citas verificadas, citas correctas, negativas correctas, citas inventadas (debe ser 0 en el set de evaluación).
- Publicar los resultados en `benchmarks/`, con fecha y versión del corpus.

### Fase 4 — Fine-tune QLoRA

- Modelo base pequeño en español, 3B–8B, con licencia que permita el uso previsto.
- Entrenar solo el formato: citar, resumir el artículo, decir que no sabe.
- Entrenamiento en Colab con T4 gratis, o en GPU dedicada si se consigue (se está buscando una A100 80GB para este proyecto).
- Publicar el adaptador con su ficha: base, datos, hiperparámetros y evaluación.
- Objetivo de acceso: publicar también una versión cuantizada en 4 bits (1B–3B) que corra con 4 GB de VRAM, en GPU de 2014 en adelante, con respaldo por CPU. Solo texto.

### Fase 5 — Skills de documentos

- El modelo genera texto con su cita; las skills lo convierten en PDF, documento de texto, presentación u hoja de cálculo, con plantillas.
- Son código e instrucciones, no peso del  modelo, y corren en CPU. No generan imágenes.

## Hardware

- Desarrollo y RAG: ZimaBoard 2 1664 (Intel N150, 16 GB RAM, 2 TB) y nico-work.
- Entrenamiento: no en la ZimaBoard (sin GPU). Colab T4 gratis para modelos de 3B–8B con QLoRA, o GPU dedicada.
