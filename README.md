# Planificador-ssta

Aplicativo para planificación de actividades y accidentes laborales — Coordinación de
Seguridad (SST).

Es un solo archivo (`index.html`) sin dependencias externas: se abre en cualquier
navegador, se instala como app en el celular y funciona también sin conexión.

**Sitio:** https://jbra1990.github.io/Planificador-ssta/ *(disponible al activar GitHub
Pages — ver más abajo)*

## Qué hace

**Actividades**
- Registro con tipo, estatus, prioridad, responsable, involucrados y notas.
- Fechas de registro, cierre tentativo y **fecha de cumplimiento** (el plazo comprometido).
- Estatus **Atrasada** automático al pasar el plazo sin completar, con alerta.
- Subactividades (checklist) con barra de progreso por actividad.
- Tablero agrupado **por categoría**, y dentro por **prioridad** y **vencimiento más próximo**.
- Pestaña de completadas, tablero por estatus y análisis con porcentajes por tipo y estatus.

**Plan anual**
- Matriz con una fila por actividad del programa anual de SST y una columna por mes:
  se programa cada actividad en sus meses (P) y luego se marca lo ejecutado.
- Al crear una actividad se elige su frecuencia (mensual, bimestral, trimestral,
  cuatrimestral, semestral, anual) y sus meses se programan solos; se ajustan a mano.
- Indicadores: cumplimiento a la fecha (ejecutadas / programadas en los meses ya
  cerrados, meta 90 %), avance anual, actividades atrasadas y cumplimiento de cada mes.
- El Planner muestra el **plan del mes** para marcar lo ejecutado sin ir a la matriz.
- Navegación por años, copia del plan al año siguiente y exportación a CSV para Excel.
- **Importar desde Excel o CSV** (botón *Importar Excel* en Plan anual, o en Ajustes): carga
  las actividades con sus meses (P programado, E ejecutado, N no ejecutado) y las acciones
  correctivas, que quedan como proyectos del programa *Acciones correctivas de eventos*, un
  proyecto por evento y una etapa por acción. El archivo se lee en el dispositivo y no se
  sube a ningún lado; lo que ya existe con el mismo nombre se actualiza sin duplicarse.
- La vista anterior del tablero por estatus sigue disponible en la misma pantalla.

**Accidentes laborales**
- Nombre del accidentado, fecha, sede (Matriz / Regional Norte), área y clasificación en
  orden jerárquico: EAI, ETM, EPA, Itinere, En otro centro de trabajo, En desplazamiento,
  Incidente.
- **Fecha máxima de reporte**: 10 días laborables contando el día del accidente,
  descontando sábados, domingos y feriados nacionales de Ecuador. Los feriados móviles
  (Carnaval y Viernes Santo) se calculan a partir del domingo de Pascua, así que el cálculo
  sirve para cualquier año. La app muestra qué feriados descontó.
- Orden por proximidad de vencimiento y **alerta cuando faltan 3 días hábiles o menos**.
- Cada evento puede marcarse **Reportado** o **No se reporta** (cuando se decide que no
  sigue el trámite): en ambos casos deja de contar el plazo y se archiva fuera de la
  vista por defecto, disponible filtrando por estado.

**Proyectos**
- Proyectos con etapas, responsable, presupuesto y evidencias (fotos, PDF y notas por etapa).
  Los PDF (por ejemplo proformas de proveedores) se abren en un visor integrado con solo
  tocarlos, sin salir de la app.
- Avance (etapas completadas) y cumplimiento (etapas cerradas dentro de plazo) se miden por
  separado, porque un proyecto puede llegar al 100 % de avance habiendo incumplido todas
  las fechas.
- Semáforo de riesgo (rojo/ámbar/verde) por proyecto y vista **agrupada por área**, con
  progreso agregado — un tablero ejecutivo de portafolio, no sólo una lista.
- Panel de **próximos vencimientos** y **presupuesto estimado del programa**, con filtros
  por área, prioridad y estado. Exportación a CSV para reportar a dirección.
- Programas: proyectos relacionados se agrupan bajo un mismo nombre de programa (por
  ejemplo, un levantamiento de riesgos con muchos puntos de instalación, o los planes de
  acción que salen de investigar un evento) para verlos y reportarlos en conjunto.
- **Análisis** trae también un resumen ejecutivo de Proyectos: semáforo RAG, distribución
  por estado, avance por área y próximos vencimientos de todo el portafolio, además de lo
  ya existente para Actividades.

## Activar el sitio (GitHub Pages)

1. En este repositorio: **Settings → Pages**.
2. En *Source* elegir **Deploy from a branch**.
3. Branch: **main**, carpeta **/ (root)**. **Save**.
4. A los 1–2 minutos queda publicado en
   https://jbra1990.github.io/Planificador-ssta/

## Instalarla en el iPhone

1. Abrir el sitio en **Safari**.
2. Botón **Compartir** → **Añadir a pantalla de inicio**.
3. Queda con su ícono propio y se abre a pantalla completa, sin barra del navegador.

> En iOS, la app añadida a la pantalla de inicio puede guardar sus datos por separado de
> las pestañas normales de Safari. Conviene usar siempre la misma vía (o el ícono, o
> Safari) para no dividir los registros.

## Dónde viven los datos

En el navegador del dispositivo (`localStorage`). Para tenerlos en el celular y en la
computadora a la vez se activa la **sincronización cifrada de extremo a extremo**: los
datos se cifran en el equipo con una contraseña propia antes de subir, así que el servidor
solo almacena texto ilegible. Ver **[SINCRONIZACION.md](SINCRONIZACION.md)**.

Sin sincronización, los datos se trasladan con *Ajustes → Respaldo cifrado* y luego
*Importar respaldo*.

## Estructura

| Archivo | Para qué |
|---|---|
| `index.html` | La aplicación completa: estructura, estilos y lógica. |
| `sw.js` | Service worker: permite usarla sin conexión una vez publicada. |
| `build.sh` | Arma el `index.html` del sitio a partir del fragmento fuente. |
| `SINCRONIZACION.md` | Guía para activar la sincronización entre dispositivos. |

`index.html` se genera; no conviene editarlo a mano:

```sh
./build.sh ruta/al/fragmento.html
```

El fragmento trae título, metas, estilos y marcado, sin el envoltorio del
documento, para poder publicarlo también como artifact. El script le añade
`<!doctype html>`, `<html lang="es">` y el `<meta charset>`, necesarios para que
el navegador use el modo estándar y el diseño coincida con el probado.
