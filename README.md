# Documentación de Workflow - Pre-entrega
**Curso:** Automation IA Coderhouse  
**Alumno:** Axel Blanco  

---

## Nombre del caso elegido
> “Monitoreo automático de sentimiento en comentarios de clientes”

El workflow es disparado por un **Google Sheet**, el cual es alimentado por un **Google Form** de satisfacción del cliente.

---

## Descripción de los Nodos

1. **Google Sheet (Trigger):** Configurado para chequear cada 1 minuto si existe algún registro nuevo (polling).
2. **Edit Fields (Set):** Se renombran las variables de las columnas del formulario para simplificar el mapeo en los nodos siguientes.
3. **HTTP Request:** Llamado a la API de **Hugging Face (Modelo Beto)** para evaluación de sentimiento. Se migró a este modelo tras detectar que `sentim-api` se encuentra fuera de servicio.
4. **IF (Condicional):** Evalúa mediante un operador lógico **OR** si el sentimiento es negativo (`NEG`) o si la puntuación es igual o menor a `3`.
5. **Gmail (Notificación):** Se dispara únicamente por la rama `True` para enviar una alerta con los datos dinámicos del cliente insatisfecho.

---

## Buenas prácticas aplicadas

* **Gestión de Credenciales e Idempotencia:** Se utilizaron credenciales cifradas de n8n para las APIs, evitando la exposición de tokens en el código. Se configuró el trigger para procesar solo filas nuevas, garantizando que no haya duplicados.
* **Logs y Resiliencia:** Se aplicaron políticas de **Retry** en el nodo HTTP para mitigar fallos por *Cold Start* y se habilitó el registro de logs para auditoría de respuestas.
