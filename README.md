# Proyecto · Clase 4: Orden de bandeja de correos y respuestas base (Tienda Pino Real)

**Rol:** Leo (Atención a Clientes)  
**Tema:** IA generativa para distintos problemas  
**Fecha de referencia del caso:** Lunes 19 de octubre

## ¿De qué trata este proyecto?
Se diseñó un proceso apoyado en IA generativa para ayudar a Leo a dejar de contestar correos uno por uno desde cero. A partir de 10 correos ficticios y las políticas de **Tienda Pino Real**, se organizó la bandeja de entrada, se crearon plantillas reutilizables y se identificaron los casos que requieren atención humana directa.

## Proceso seguido
1. **Extraer:** Sacar los datos clave de cada correo (nombre, pedido, fechas, ciudad, adjuntos y solicitud).
2. **Clasificar:** Ordenar los 10 correos en 5 categorías propias con nivel de urgencia y detectar casos híbridos.
3. **Redactar:** Crear respuestas base con un tono cercano y profesional, dejando entre corchetes (`[ ]`) los datos que cambian.
4. **Revisar y verificar:** Comparar los borradores contra las políticas de la tienda y corregir errores o promesas indebidas.

## Archivo incluido
* `Proyecto_Clase4_Tienda_Pino_Real_Leo.docx` — Documento completo con el proceso, la tabla de clasificación de los 10 correos, las respuestas base por categoría, los casos que no se resuelven con plantilla (correos 5 y 10, además del criterio de revisión del correo 9) y la revisión final contra políticas.

## Categorías definidas
1. Envíos y Preventa
2. Cambios, Devoluciones y Cancelaciones
3. Producto Dañado o Incompleto
4. Facturas y Cobros
5. Escalamiento / Atención Personalizada

## Correcciones aplicadas en la revisión
* Se eliminó la solicitud de datos de tarjeta en cobros duplicados para respetar la política de seguridad (nunca pedir números completos ni códigos).
* Se ajustaron los tiempos de reembolso en cancelaciones y devoluciones (de 5 a 7 días hábiles después de que el producto regresa al almacén)[cite: 1].
