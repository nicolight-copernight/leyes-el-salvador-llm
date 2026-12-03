# Leyes de El Salvador — LLM

Un modelo de lenguaje abierto, en español, experto en las leyes de El Salvador.

> **Aviso importante:** esto es una herramienta de investigación, no asesoría legal. No sustituye a un abogado. Cada respuesta debe citar su fuente y verificarse contra el texto vigente, con su decreto, artículo, fecha y reformas.

*An open Spanish LLM for Salvadoran law, with verified article-level citations. Research tool, not legal advice.*

## Qué es

Un sistema RAG + fine-tune para responder preguntas sobre derecho salvadoreño citando el artículo exacto:

1. **Corpus legal** — textos oficiales, divididos por artículo, con metadatos: ley, decreto, artículo, fecha y reforma vigente.
2. **RAG por artículo** — la respuesta se genera a partir de los fragmentos recuperados, no de memoria. Si algo no está en el corpus, el modelo debe decirlo.
3. **Fine-tune QLoRA** — un modelo pequeño en español (3B–8B) entrenado solo para el formato: responder en español, citar, y no inventar artículos.
4. **Modelo cuantizado** — versión en 4 bits (1B–3B) para correr con 4 GB de VRAM, en GPU de 2014 en adelante, con respaldo por CPU. Solo texto: el modelo genera la respuesta con su cita, no imágenes.

Entrenar desde cero no es el plan. Memorizar leyes en los pesos es la forma más segura de inventar citas. Por eso: **RAG para los hechos, fine-tune para la forma.**

## Estado

**Fase 0 — andamio.** Repositorio creado para publicar el plan, el corpus y los benchmarks. Todavía no hay modelo entrenado ni corpus descargado.

Próximos pasos:

- [ ] Armar el corpus inicial: Constitución, Código Penal, Código Procesal Penal
- [ ] Definir el esquema de fragmentos por artículo
- [ ] Armar 100 preguntas de evaluación con respuesta y cita verificadas
- [ ] Probar el RAG con un modelo base en español
- [ ] Fine-tune QLoRA en Colab (T4 gratis) o en GPU dedicada, si se consigue

## Corpus previsto

| Ley | Fuente para verificar |
| --- | --- |
| Constitución de la República | Asamblea Legislativa / Diario Oficial |
| Código Penal | Asamblea Legislativa |
| Código Procesal Penal | Asamblea Legislativa |
| Código Civil | Asamblea Legislativa |
| Código de Trabajo | Asamblea Legislativa |
| Ley de Procedimientos Administrativos | Asamblea Legislativa |
| Ley de Fomento a la Inteligencia Artificial y Tecnologías (D.L. 234, 2025) | Asamblea Legislativa |
| Resoluciones de la Sala de lo Constitucional | Sala de lo Constitucional / Corte Suprema de Justicia |
| Decretos del Ejecutivo | Presidencia / Diario Oficial |
| Acuerdos del Consejo de Ministros | Consejo de Ministros / Diario Oficial |

Las leyes son textos oficiales. Cada archivo del corpus debe llevar su fuente, su fecha de publicación y su estado de vigencia. Nada se sube sin esa ficha.

Ver `data/README.md` para el plan del corpus y las reglas de limpieza.

## Arquitectura

```
Pregunta en español
  ↓
Búsqueda híbrida (palabras clave + embeddings en español)
  ↓
Re-ranking y selección de artículos
  ↓
Modelo (base en español + adaptador QLoRA)
  ↓
Respuesta con cita: ley, artículo, decreto y fecha
  + verificación de la cita contra el corpus
```

Evaluación: porcentaje de citas verificadas, respuestas con cita correcta, y respuestas que se niegan correctamente cuando el tema no está en el corpus. Un modelo que inventa un artículo es un fallo, no un acierto parcial.


## Documentos

El modelo genera texto con su cita. Las skills de documentos convierten ese texto en PDF, documento de texto, presentación u hoja de cálculo, con plantillas. Son código e instrucciones, no peso del modelo, y corren en CPU.


## Licencia

**Código, pipeline RAG y benchmarks: GNU Affero General Public License v3.0 (AGPLv3).** Ver `LICENSE`.

Los textos legales son oficiales y se citan con su fuente. Los pesos del modelo adaptado heredan la licencia del modelo base que se elija; eso se indicará en el repo cuando se publique el primer adaptador. No todo el proyecto es AGPL: el código sí, los pesos según su base.

## Donaciones en bitcoin

Si este proyecto te sirve y quieres apoyar su mantenimiento — corpus actualizado, evaluaciones y cómputo — puedes donar en bitcoin.

**Dirección BTC: pendiente de publicar.**

> La dirección se publicará aquí cuando esté generada en una cartera bajo control del autor. No dones a ninguna otra dirección que veas en otro lado a nombre de este proyecto.

## Autor

Nicolight Copernight — redactor, entusiasta tecnológico y amante de nuevas tecnologías, El Salvador.

- GitHub: https://github.com/nicolight-copernight
- Proyecto: leyes salvadoreñas, en español, abierto y verificable.

## Contribuir

Ver `CONTRIBUTING.md`. Lo más útil ahora no es código, es: leyes en texto con su fuente oficial, preguntas de evaluación con cita verificada, y revisión de respuestas por personas con conocimiento jurídico salvadoreño.
