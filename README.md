# Chatbot Ceferin

Chatbot tipo web desarrollado en un notebook de Google Colab para simular la atencion a clientes de CFE. El proyecto permite consultar informacion de clientes desde un archivo CSV, responder preguntas frecuentes y mostrar una interfaz HTML integrada dentro del notebook.

> Proyecto demostrativo/academico. No es un sistema oficial de CFE ni se conecta a servicios reales.

## Caracteristicas

- Consulta de saldo por numero de cliente o numero de servicio.
- Seguimiento de reportes mediante datos cargados desde CSV.
- Respuestas guiadas por intenciones y palabras clave configurables.
- Informacion sobre medios de pago, asesoria 071, reconexion, precio por obra, derechos, obligaciones, terminos y condiciones.
- Interfaz visual tipo chat ejecutada dentro de Google Colab.
- Botones de respuesta rapida para facilitar la navegacion.
- Aviso de privacidad editable desde el notebook.

## Estructura del proyecto

```text
.
+-- Chatbot_Ceferin.ipynb
+-- data/
|   +-- cfe_clientes_base.csv
+-- imgs/
    +-- MapadeIntegracionChatbpt.png
    +-- PruebaConsultasaldo.png
    +-- PruebaEjecucionTerminosC.png
```

## Requisitos

- Cuenta de Google para ejecutar el notebook en Google Colab.
- Navegador web moderno.
- Archivo `data/cfe_clientes_base.csv` incluido en el repositorio.

El notebook usa librerias disponibles en Colab, principalmente:

- `csv`
- `re`
- `os`
- `json`
- `datetime`
- `IPython.display`
- `google.colab.output`

No requiere API keys ni servicios externos para funcionar con los datos de prueba incluidos.

## Como ejecutar

1. Sube este proyecto a GitHub.
2. Abre `Chatbot_Ceferin.ipynb` en Google Colab.
3. Verifica que el archivo CSV exista en la ruta:

   ```python
   CLIENTES_CSV = "data/cfe_clientes_base.csv"
   ```

4. En Colab, ejecuta:

   ```text
   Runtime -> Restart runtime
   ```

5. Ejecuta las celdas en orden hasta registrar el backend:

   ```python
   output.register_callback('ceferin.handle', handle_message_safe)
   ```

6. Ejecuta la ultima celda de interfaz HTML.
7. Usa el chat para consultar saldo, reportes o informacion general.

## Datos de prueba

El archivo `data/cfe_clientes_base.csv` contiene 50 registros de clientes simulados. Las columnas disponibles son:

| Columna | Descripcion |
| --- | --- |
| `numero_cliente` | Identificador del cliente |
| `nombre` | Nombre del cliente |
| `numero_servicio` | Identificador del servicio electrico |
| `saldo_mxn` | Saldo actual en pesos mexicanos |
| `pagos_pendientes` | Numero de pagos pendientes |
| `estatus_pago` | Estado del pago |
| `fecha_limite_pago` | Fecha limite de pago |
| `tarifa` | Tarifa asignada |
| `direccion` | Direccion del servicio |
| `numero_reporte` | Folio de reporte, si existe |
| `estatus_reporte` | Estado del reporte |
| `fecha_reporte` | Fecha de registro del reporte |

Ejemplo de consulta valida:

```text
Quiero consultar mi saldo
C7877893
```

Tambien puede consultarse con numero de servicio:

```text
S2879217421
```

## Intenciones soportadas

El chatbot identifica mensajes relacionados con:

- `saldo`: consulta de adeudos, recibos, pagos pendientes o estado de cuenta.
- `reporte`: seguimiento de reportes, fallas, quejas o tickets.
- `info`: preguntas informativas sobre servicios.
- `sucursales`: ubicacion de oficinas o consulta en mapas.
- `ayuda`: listado de opciones disponibles.
- `salir`: cierre de conversacion.

Las palabras clave se pueden modificar en la seccion de configuracion rapida del notebook, dentro de `INTENT_KEYWORDS` e `INFO_TOPIC_KEYWORDS`.

## Capturas

### Mapa de integracion

![Mapa de integracion del chatbot](imgs/MapadeIntegracionChatbpt.png)

### Consulta de saldo

![Prueba de consulta de saldo](imgs/PruebaConsultasaldo.png)

### Terminos y condiciones

![Prueba de ejecucion de terminos y condiciones](imgs/PruebaEjecucionTerminosC.png)

## Personalizacion

Para adaptar el chatbot puedes modificar:

- `CLIENTES_CSV`: ruta del archivo de clientes.
- `PRIVACY_NOTICE`: texto del aviso de privacidad.
- `INTENT_KEYWORDS`: palabras clave para detectar intenciones.
- `INFO_TOPIC_KEYWORDS`: palabras clave por tema informativo.
- `INFO_CONTENT`: contenido mostrado en las respuestas informativas.
- La ultima celda HTML/CSS: estilos visuales de la interfaz.

## Notas tecnicas

- La interfaz depende de `google.colab.output`, por lo que esta pensada para ejecutarse en Google Colab.
- Si se abre en Jupyter local, la logica de Python puede revisarse, pero la comunicacion entre JavaScript y Python debe adaptarse.
- El CSV incluido contiene datos simulados y no debe reemplazar una base de datos real en produccion.

## Licencia

Este repositorio no incluye una licencia explicita. Si se va a publicar en GitHub, agrega un archivo `LICENSE` de acuerdo con el uso previsto del proyecto.
