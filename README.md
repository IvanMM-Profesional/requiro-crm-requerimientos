# Requiro · CRM de requerimientos

> *CRM de requerimientos que convierte correos, hojas de cálculo y actas de reunión en propuestas de requerimientos con reglas explicables; una persona revisa y acepta cada una.*
> *Funciona 100 % en el navegador: un único archivo HTML, sin servidor, sin cuentas, sin librerías externas y sin acceso a la red.*

---

**Demo en vivo:** https://ivanmm-profesional.github.io/requiro-crm-requerimientos/
**Archivos de ejemplo:** [Ejemplos_para_probar.zip](https://ivanmm-profesional.github.io/requiro-crm-requerimientos/ejemplos/Ejemplos_para_probar.zip)
**Vídeo:** [docs/video/Requiro_CRM_video_v2.mp4](docs/video/Requiro_CRM_video_v2.mp4)

## Resumen

Requiro es un CRM de requerimientos que cabe en un único archivo HTML.

**Qué hace:**
- Recibe los archivos tal como llegan: correos, Excel, actas o texto pegado.
- Propone los requerimientos con reglas explicables.
- Una persona revisa cada propuesta y la acepta al pipeline.

**Cómo trata los datos:** todo ocurre en el navegador. Los datos no salen del equipo.

## Problema

Los requerimientos de clientes y áreas internas llegan dispersos: por correo, en hojas de Excel y en actas de reunión. Alguien tiene que pasarlos a mano a una herramienta de seguimiento, y eso provoca varios problemas:
- se pierde tiempo copiando;
- se pierden datos por el camino: plazos, criterios de aceptación;
- aparecen duplicados;
- se pierde la trazabilidad con el mensaje original.

## Solución

Basta con arrastrar los archivos a la bandeja de entrada, sin prepararlos. Para cada petición, Requiro propone estos campos:

| Campo | Cómo lo obtiene |
|---|---|
| Título | Asunto del correo, título de la fila o acuerdo del acta. |
| Cliente | Dominio del remitente, mención en el texto o columna «Cliente»; si no lo conoce, propone un cliente nuevo a partir de la firma. |
| Prioridad | Expresiones como «urgente», «prioridad alta», «no es urgente» o «cuando podáis». |
| Tipo | Nueva funcionalidad, mejora, informe o dashboard, integración o incidencia, según palabras clave. |
| Plazo | Fechas explícitas («1 de febrero», «20/01») o relativas («final de mes», «la semana que viene»). |
| Criterios de aceptación | Viñetas y listas numeradas, o frases del tipo «debe…» o «tiene que…». |
| Duplicados | Aviso si el título coincide con un requerimiento o una propuesta existentes. |

**Cómo se explica cada campo:**
- Cada campo lleva una etiqueta **«detectado · motivo»**, por ejemplo «detectado · dominio logisticanordica.es» o «detectado · «20 de enero»».
- Si no hay base suficiente, la etiqueta es **«revisar»**.
- En el texto de origen se resaltan las expresiones que han decidido la prioridad y el plazo.

**Revisión y trazabilidad:**
- Una persona revisa la propuesta, corrige lo que haga falta y la acepta al pipeline.
- El requerimiento conserva el origen: archivo, remitente, fecha y texto del correo.

### Pantallas

| Pantalla | Para qué sirve |
|---|---|
| Panel | Indicadores, requerimientos por estado, prioridad alta pendiente, entrada semanal y carga por cliente. |
| Bandeja de entrada | Zona para arrastrar archivos o pegar texto, y propuestas pendientes de revisar. |
| Requerimientos | Tabla con filtros por estado, prioridad y cliente; exportación a CSV. |
| Pipeline | Kanban: Recibido → En análisis → Estimado → Aprobado → Entregado, con arrastrar y soltar. |
| Clientes | Ficha por cliente con totales, abiertos y prioridad alta. |
| Datos y privacidad | Copia de seguridad en JSON, exportación a CSV, restauración y almacenamiento usado. |
| Ficha de detalle | Necesidad, criterios de aceptación marcables, correo de origen e historial de cambios. |

### Formatos admitidos

- **Correo de Outlook `.msg`:** lector binario propio, sin librerías.
- **Correo `.eml`:** multiparte, base64 y quoted-printable.
- **Excel `.xlsx` y `.csv`:** reconoce las columnas por sus sinónimos.
- **Word `.docx`.**
- **Texto:** archivos `.txt` y texto pegado; si el texto trae cabeceras «De:» y «Asunto:», también las aprovecha.

Los `.xlsx` y los `.docx` se descomprimen con el descompresor nativo del navegador.

## Arquitectura

```mermaid
flowchart LR
    A[Archivos<br/>.msg .eml .xlsx .docx .csv .txt<br/>o texto pegado] --> L[Lectores<br/>en el navegador]
    L --> R[Reglas de extracción<br/>título, cliente, prioridad, tipo,<br/>plazo, criterios, duplicados]
    R --> P[Propuestas<br/>detectado · motivo / revisar]
    P --> H{Revisión humana}
    H -- aceptar --> K[Pipeline<br/>con correo de origen]
    H -- descartar --> X[Descartada]
    K --> S[(localStorage<br/>copia JSON / CSV)]
```

Todo ocurre dentro de [`index.html`](index.html): los lectores de formatos, las reglas de extracción, la interfaz y el almacenamiento. No hay servidor ni dependencias.

## Supervisión humana y control

- **Nada entra solo en el pipeline.** Las reglas solo proponen; una persona acepta o descarta cada propuesta, una a una o todas a la vez.
- **Reglas explicables, no un modelo opaco.** Cada campo dice por qué tiene ese valor, y los dudosos se marcan como «revisar».
- **Avisos de duplicado** antes de aceptar.
- **Trazabilidad:** el requerimiento guarda el correo o archivo de origen, y el historial registra cada cambio de estado y cada criterio validado.

## Privacidad

- **Todo en el navegador:** sin servidor, sin cuentas, sin librerías externas y sin IA en la nube.
- **Red bloqueada por la propia página**, con esta Content-Security-Policy:

  ```
  default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src data:; connect-src 'none'; form-action 'none'
  ```

  Comprobado con Playwright: al cargar la demo, arrastrar los ejemplos, pegar texto y aceptar las propuestas, la única petición es la carga de la propia página. **No hay ninguna petición de red adicional.**
- **Datos en el `localStorage` del navegador.** Se puede sacar una copia en JSON, restaurarla y exportar a CSV. Los archivos se generan en el propio equipo.
- **Datos de ejemplo ficticios.** Los dominios internos usan el dominio reservado `.example`.

## Qué necesita para funcionar

Solo un navegador moderno: Chrome, Edge, Firefox o Safari actuales. No hay nada que instalar.

Funciona desde la demo en vivo o descargando `index.html` y abriéndolo con doble clic, incluso sin conexión.

## Cómo probarlo

1. Abre la [demo en vivo](https://ivanmm-profesional.github.io/requiro-crm-requerimientos/).
2. [Descarga los archivos de ejemplo](https://ivanmm-profesional.github.io/requiro-crm-requerimientos/ejemplos/Ejemplos_para_probar.zip) y arrástralos a la bandeja de entrada. También están sueltos en [`ejemplos/`](ejemplos).
3. Revisa las propuestas: mira las etiquetas «detectado · motivo» y «revisar», corrige lo que haga falta y acéptalas al pipeline.
4. Abre la ficha de un requerimiento para ver el correo de origen y el historial.

Para empezar de cero: «Datos y privacidad» → «Restablecer datos de ejemplo».

## Calidad y pruebas

Prueba con Playwright: al arrastrar los 5 archivos de ejemplo a la bandeja de entrada salen **7 propuestas correctas**.

| Origen | Propuesta | Cliente detectado |
|---|---|---|
| `Urgente - devoluciones en el portal de clientes.msg` | Gestión de devoluciones en el portal de clientes · Alta · 20 de enero · 4 criterios | Logística Nórdica (dominio del remitente) |
| `RE Informe semanal de reservas.eml` | Informe semanal de reservas por canal · final de mes · 3 criterios | Grupo Hotelero Mar Azul (dominio del remitente) |
| `Consulta app de pedidos para tiendas.eml` | App de pedidos para nuestras tiendas · Baja · 3 criterios; el plazo queda en «revisar» | Cliente nuevo, Ferreterías García (firma) |
| `Acta reunion Clinica Sonrisa.docx` | Envío del presupuesto firmado digitalmente · Alta · 1 de febrero · 3 criterios | Clínica Dental Sonrisa (mención en el texto) |
| `Peticiones pendientes Operaciones.xlsx` (3 filas) | Cuadro de mando de incidencias · Alta de proveedores con validación de IBAN · Recordatorio de revisiones de flota | Área interna y Logística Nórdica (columna Cliente) |

**Otras comprobaciones:**
- Arrastrar un solo archivo también funciona.
- El reconocimiento por dominio funciona con los dominios `.example`.
- Al aceptar las propuestas pasan al pipeline con su origen guardado.
- No aparece ningún error en la consola.

## Tecnología

- HTML, CSS y JavaScript sin librerías ni marcos de trabajo, en un único archivo.
- APIs nativas del navegador: `DecompressionStream` (para leer ZIP, xlsx y docx), `DOMParser`, `TextDecoder`, `localStorage` y arrastrar y soltar.
- Publicación en GitHub Pages. Pruebas con Playwright.

## Estado

Versión funcional y publicada como demo.

**Pendiente:**
- lectura de PDF;
- adjuntos dentro de los correos;
- reglas de extracción en francés;
- fusión de duplicados, que hoy solo se avisan.

## Contacto

Iván Miura Márquez · Barcelona
[LinkedIn](https://www.linkedin.com/in/iv%C3%A1n-miura-m%C3%A1rquez-92314843b) · ivanmiuramarquez@gmail.com

Licencia: [MIT](LICENSE).
