# Handoff · Mejoras futuras del agente RAG

## Contexto

El Proyecto Final implementa un agente RAG para consultar el PRD
del escenario "Historial de Transacciones LegacyPay".

Actualmente el agente utiliza un retriever lexical basado en búsqueda
de términos dentro del PRD. Esta solución es suficiente para el scope
actual del proyecto, pero puede presentar limitaciones cuando la
consulta utiliza términos diferentes a los utilizados en el documento.

## Mejora propuesta

El próximo equipo debería mejorar el mecanismo de recuperación de
información para aumentar la capacidad del agente de encontrar
contenido relevante cuando existen sinónimos, diferentes formas de
redactar una consulta o preguntas más complejas.

Una posible evolución sería evaluar embeddings o un sistema híbrido
que combine búsqueda lexical con búsqueda semántica.

## Por qué es importante

Una recuperación incorrecta afecta directamente la respuesta final
del agente. Si el retriever no encuentra la regla correcta, el LLM
puede generar una respuesta incompleta o no responder correctamente,
aunque la información exista en el PRD.

## Criterios para considerar la mejora terminada

- Mantener las consultas actuales funcionando correctamente.
- Agregar nuevos casos al Eval Set.
- Comparar los resultados del retriever actual contra la nueva solución.
- Medir cuántas consultas recuperan correctamente la información esperada.
- Mantener el log auditable de las ejecuciones.
- No eliminar las barandas existentes del agente.

## Consideración para el próximo equipo

La implementación actual prioriza simplicidad, trazabilidad y
reproducibilidad. Antes de incorporar embeddings o una arquitectura
más compleja, se debería comprobar mediante el Eval Set que la mejora
realmente aumenta la calidad de recuperación y justifica la
complejidad adicional.
