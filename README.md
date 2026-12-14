# Verificador de carga

Sistema sencillo para verificar tarimas contra el plan de carga.

1. Sube el plan de carga en PDF (programación de carga). La página lee las
   líneas: pick up, lote, cliente, producto, empaque, cajas y tarimas.
2. Registra cada tarima eligiendo la línea del plan y las cajas que lleva.
3. La página dice si está bien (verde), si te pasas de cajas (rojo, no
   registra) o si la tarima quedó incompleta (amarillo).
4. Muestra el avance por línea y el total de cajas y tarimas registradas.

- Las tarimas rentarimadas se registran marcando «misma tarima anterior».
- Incluye el plan de ejemplo del folio 1328 para probar sin archivo.
- Si el PDF no se puede leer, las líneas se pueden agregar a mano.
- El plan y los registros se guardan en el navegador (localStorage).
