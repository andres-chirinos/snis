# Variables

* [Tipo de caso o atención (`caso`)](caso.md) - Definición semántica Contract-First de la condición de atención o caso (nuevo, repetido, seguimiento o primera) tal como la registran los formularios del SNIS.
* [Grupo de edad (`edad_grupo`)](edad_grupo.md) - Definición semántica Contract-First de la etiqueta corta de banda etaria que acompaña a los límites numéricos [edad_desde, edad_hasta) en los datasets del SNIS.
* [Fecha de inicio del periodo (`fecha_inicio`)](fecha_inicio.md) - Definición semántica Contract-First de la fecha calendario correspondiente al primer día de la semana epidemiológica o del mes reportado.
* [Gestión (`gestion`)](gestion.md) - Definición semántica Contract-First del año calendario (gestión) del registro en los datasets del SNIS.
* [Lugar de la atención o evento (`lugar`)](lugar.md) - Definición semántica Contract-First del ámbito donde ocurrió la atención o el evento (dentro o fuera del establecimiento; servicio o domicilio) en los datasets del SNIS.
* [Mes (`mes`)](mes.md) - Definición semántica Contract-First del mes calendario de notificación (1 a 12) en los formularios mensuales del SNIS.
* [Código de municipio (`municipio_codigo`)](municipio_codigo.md) - Definición semántica Contract-First del código municipal de 6 dígitos del SNIS enlazada a la clasificación de referencia de municipios.
* [Semana epidemiológica (`semana`)](semana.md) - Definición semántica Contract-First de la semana epidemiológica de notificación (1 a 53, de domingo a sábado) en vigilancia epidemiológica del SNIS.
* [Sexo (`sexo`)](sexo.md) - Definición semántica Contract-First del sexo de la persona (o animal en rabia canina) reportado en los datasets del SNIS.

## Schema Index

| Resource | Column | Type | Local Variable | Relation |
| :--- | :--- | :--- | :--- | :--- |
| `datos` | `agente` | `string` | — | — |
| `datos` | `ambito` | `string` | — | — |
| `datos` | `cantidad` | `integer` | — | — |
| `datos` | `capitulo` | `string` | — | — |
| `datos` | `caso` | `string` | [caso.md](caso.md) | — |
| `datos` | `casos` | `integer` | — | — |
| `datos` | `causal` | `string` | — | — |
| `datos` | `clasificacion` | `string` | — | — |
| `datos` | `condicion` | `string` | — | — |
| `datos` | `defunciones` | `integer` | — | — |
| `datos` | `departamento` | `string` | — | — |
| `datos` | `departamento_codigo` | `string` | — | — |
| `datos` | `desenlace` | `string` | — | — |
| `datos` | `diagnostico` | `string` | — | — |
| `datos` | `dispositivo` | `string` | — | — |
| `datos` | `dosis` | `string` | — | — |
| `datos` | `edad_desde` | `number` | — | — |
| `datos` | `edad_grupo` | `string` | [edad_grupo.md](edad_grupo.md) | — |
| `datos` | `edad_hasta` | `number` | — | — |
| `datos` | `enfermedad` | `string` | — | — |
| `datos` | `especialidad` | `string` | — | — |
| `datos` | `especie` | `string` | — | — |
| `datos` | `esquema` | `string` | — | — |
| `datos` | `estadio` | `string` | — | — |
| `datos` | `evento` | `string` | — | — |
| `datos` | `fecha_inicio` | `date` | [fecha_inicio.md](fecha_inicio.md) | — |
| `datos` | `forma` | `string` | — | — |
| `datos` | `forma_clinica` | `string` | — | — |
| `datos` | `gestion` | `integer` | [gestion.md](gestion.md) | — |
| `datos` | `gravedad` | `string` | — | — |
| `datos` | `grupo` | `string` | — | — |
| `datos` | `lugar` | `string` | [lugar.md](lugar.md) | — |
| `datos` | `medida` | `string` | — | — |
| `datos` | `mes` | `integer` | [mes.md](mes.md) | — |
| `datos` | `metodo` | `string` | — | — |
| `datos` | `momento` | `string` | — | — |
| `datos` | `movimiento` | `string` | — | — |
| `datos` | `municipio` | `string` | — | — |
| `datos` | `municipio_codigo` | `string` | [municipio_codigo.md](municipio_codigo.md) | `dct:conformsTo` -> `/referencias/municipios/readme.md`; `skos:exactMatch` -> `/referencias/municipios/readme.md` |
| `datos` | `participante` | `string` | — | — |
| `datos` | `personas` | `integer` | — | — |
| `datos` | `provincia_codigo` | `string` | — | — |
| `datos` | `resultado` | `string` | — | — |
| `datos` | `semana` | `integer` | [semana.md](semana.md) | — |
| `datos` | `servicio` | `string` | — | — |
| `datos` | `sexo` | `string` | [sexo.md](sexo.md) | — |
| `datos` | `sustancia` | `string` | — | — |
| `datos` | `tipo` | `string` | — | — |
| `datos` | `transmision` | `string` | — | — |
| `datos` | `tratamiento` | `string` | — | — |
| `datos` | `trimestre` | `string` | — | — |
| `datos` | `usuaria` | `string` | — | — |
| `datos` | `via` | `string` | — | — |
