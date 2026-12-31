# Personal OS 2027 · Edición Crystal

Dos espacios en español dentro de una webapp estática preparada para Vercel.

## Incluye

### Mi vida
- Matriz mensual de hábitos con alta/baja de hábitos y marcas diarias.
- Resumen mensual, porcentaje de constancia y actividad semanal.
- Top 10 de hábitos, hábitos a reforzar, gráfico diario y mapa anual.
- Check-in de ánimo, sueño y energía.
- Diario personal con guardado automático.
- Exportación de copia JSON.

### Diario de trading
- Diario manual de operaciones de simulación (sin conexión a brókers, órdenes ni cotizaciones).
- Registro de fecha, mercado, activo, configuración, resultado, plan y revisión.
- Resultado neto, porcentaje de acierto, factor de beneficio, ganancia/pérdida media y expectativa descriptiva.
- Curva acumulada, ranking Top 10, operaciones a revisar y resultado por mercado.
- Historial filtrable visualmente y notas de aprendizaje.
- Exportación de copia JSON.

## Publicación en Vercel
1. Descomprime el ZIP y sube su contenido a un repositorio de GitHub.
2. En Vercel importa el repositorio.
3. Framework preset: **Other**. Build command vacío. Output directory `.`.
4. Pulsa Deploy. Accede a `/life` y `/trading`.

## Datos y privacidad
Los datos se guardan en localStorage del navegador y dispositivo. No se sincronizan automáticamente entre dispositivos, no existe inicio de sesión ni base de datos. Usa el botón de exportar copia para conservar una copia de seguridad.

## Nota sobre trading
El diario es exclusivamente una herramienta de registro y análisis educativo de operaciones simuladas. No ofrece señales, recomendaciones, conexión con brókers ni ejecución de operaciones. Las métricas describen únicamente los datos introducidos por el usuario.
