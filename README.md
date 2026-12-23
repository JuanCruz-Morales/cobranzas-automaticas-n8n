# Cobranzas automáticas con n8n

Flujo en n8n que automatiza el envío de recordatorios de pago a partir de una planilla de deudores. Proyecto de práctica: todos los datos son inventados.

![Flujo en n8n](captura-flujo.png)

## Qué hace

1. **Leer deudores:** lee una planilla de Google Sheets.
2. **Quitar duplicados:** elimina registros repetidos según el `id`.
3. **Descartar sin email o al día:** deja afuera a quienes no tienen email o no tienen atraso.
4. **Calcular segmento:** clasifica según los días de atraso:
   - 1 a 30 días: Recordatorio
   - 31 a 60 días: Aviso de mora
   - más de 60 días: Último aviso
5. **Enviar email:** manda un mail por Gmail, con asunto y datos de la deuda.
6. **Registrar envío OK / Registrar error en envío:** anota cada resultado en otra pestaña de la planilla. Si un mail falla, el flujo sigue con el resto y deja registrado el error.

## Herramientas

n8n, Google Sheets y Gmail.

## Archivos

| Archivo | Descripción |
|---|---|
| `flujo-cobranzas.json` | El flujo de n8n, sin datos personales |
| `deudores_prueba.csv` | 50 filas inventadas, con duplicados, emails vacíos y personas al día para probar la limpieza |

## Cómo probarlo

### 1. Preparar la planilla
1. En Google Sheets, importá `deudores_prueba.csv` (Archivo → Importar → Subir).
2. En el CSV, los emails figuran como `TUMAIL+deudor01@gmail.com`. Reemplazá `TUMAIL` por tu usuario de Gmail (la parte antes del `@`). Gmail ignora lo que va después del `+`, así que todos los mails de prueba te llegan a vos.
3. Creá una segunda pestaña llamada **Registro**, con estas columnas en la fila 1 (en minúscula y escritas igual):

   `id` · `nombre` · `segmento` · `fecha_envio` · `estado`

### 2. Importar el flujo
1. En n8n, creá un workflow nuevo.
2. Menú **⋯ → Import from File…** y elegí `flujo-cobranzas.json`.
3. Los nodos de Google y Gmail aparecen con una advertencia. Es normal: el archivo no trae credenciales ni datos de ninguna cuenta.

### 3. Reconectar los nodos
Seguí este orden en cada nodo. Es importante, porque **volver a elegir el documento borra los valores de las columnas** (ver el paso 4).

| Nodo | Qué elegir |
|---|---|
| Leer deudores | Tu cuenta de Google, tu planilla y la pestaña con los deudores |
| Enviar email | Tu cuenta de Gmail |
| Registrar envío OK | Tu cuenta de Google, tu planilla y la pestaña **Registro** |
| Registrar error en envío | Tu cuenta de Google, tu planilla y la pestaña **Registro** |

### 4. Cargar las columnas de los nodos de registro
Hacelo **después** de elegir el documento y la pestaña.

1. Abrí el nodo y en **Mapping Column Mode** elegí **Map Each Column Manually**.
2. Si no aparecen las 5 columnas, tocá el ícono de refrescar al lado de las columnas.
3. Completá cada una (las que llevan `{{ }}` van en modo **Expression**):

| Columna | Valor |
|---|---|
| `id` | `{{ $('Calcular segmento').item.json.id }}` |
| `nombre` | `{{ $('Calcular segmento').item.json.nombre }}` |
| `segmento` | `{{ $('Calcular segmento').item.json.segmento }}` |
| `fecha_envio` | `{{ $now }}` |
| `estado` | `enviado` en "Registrar envío OK", `error` en "Registrar error en envío" |

Si renombrás "Calcular segmento", cambiá también el nombre dentro de las expresiones.

### 5. Ejecutar
Tocá **Execute workflow**. Tendrían que llegarte unos 43 mails y la pestaña **Registro** se llena con una fila por envío.

Para probar el manejo de errores, dejá vacío el email de una fila (o poné uno inválido) y volvé a ejecutar: esa persona debería figurar con `error`.

## Problemas comunes

| Síntoma | Qué revisar |
|---|---|
| "The resource you are requesting could not be found" | El documento o la pestaña del nodo no existen en tu cuenta. Volvé a elegirlos desde la lista |
| Las columnas quedan vacías | Volvé a cargar los valores del paso 4 |
| No llegan mails | Reemplazaste `TUMAIL` en el CSV y reconectaste Gmail |
| "Registro" no se llena | Los nombres de las columnas tienen que ser exactamente los del paso 1 |
| Error de permisos de Google | Reconectá la cuenta en el nodo y aceptá todos los permisos |
