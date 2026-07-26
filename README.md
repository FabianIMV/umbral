# Umbral

Herramienta de inducción de estados hipnagógicos y de consciencia liminal mediante
métodos con base experimental documentada. Sitio estático, en español, mobile-first,
diseñada para usarse a oscuras y con auriculares.

**No promete visiones, contacto ni fenómenos. Crea condiciones.** Todo su valor está
en tres mecanismos verificados: privación sensorial homogénea, regulación respiratoria
y captura del estado hipnagógico. La estética es mínima y oscura a propósito: cualquier
sugestión visual contamina el registro.

## Módulos

| Módulo | Qué hace |
| --- | --- |
| **Ganzfeld** | Campo visual plano y sin estructura (rojo tenue, ámbar o blanco) a brillo bajo y constante, con ruido rosa generado por Web Audio API. 10 / 20 / 30 min. Sin ningún estímulo cambiante durante la sesión: sin cuenta atrás visible, sin variación de brillo, sin eventos sonoros. Campana suave al terminar y paso inmediato al registro. |
| **Respiración pausada** | Círculo que se expande y contrae, sin texto ni voz. Presets: coherencia 5-5 (~6 resp/min), calma profunda 4-8, previo al sueño 4-7-8, y cadencia personalizada. |
| **Umbral hipnagógico** | (a) Captura hipnagógica: temporizador de 5–20 min con alarma muy suave, el objeto en la mano de Dalí y Edison digitalizado. (b) Wake Back To Bed: alarma programable a ~5 h con la fase de vigilia breve del protocolo. (c) Chequeos de realidad aleatorios durante el día. |
| **Bitácora** | Registro obligatorio al terminar cada sesión, verificación posterior, estadísticas crudas y exportación a Markdown y JSON. |

## Decisiones de diseño no negociables

- **Sin estimulación lumínica intermitente.** No hay flicker ni estroboscopia en
  ninguna parte de la aplicación. La luz parpadeante en el rango 5–30 Hz puede
  desencadenar crisis en personas con epilepsia fotosensible, incluso sin diagnóstico
  previo. El brillo del campo Ganzfeld es constante y bajo por construcción.
- **Sin hiperventilación ni retenciones prolongadas.** Son las técnicas con riesgo
  real —síncope, y muerte por desmayo en el agua— y quedan fuera del alcance. La
  retención admitida está limitada a 7 s.
- **Registro obligatorio.** Ninguna sesión se cierra sin pasar por la bitácora.
  «Nada» está a un toque: registrar la sesión vacía es tan importante como la fértil.
- **Placeholder vacío.** El campo de contenido no sugiere nada, ni con ejemplos ni
  con texto de ayuda. Un placeholder sugerente contamina el reporte.
- **Estadísticas honestas.** Ratio de sesiones con contenido frente a vacías, y de
  verificaciones confirmadas frente a no confirmadas. Sin gamificación, sin rachas,
  sin felicitaciones. El número crudo.

## Técnica

- Sitio estático sin backend. Sin analítica, sin telemetría, sin cuentas, sin
  peticiones a terceros: la única URL externa del proyecto es el namespace XML del SVG.
- Persistencia en `localStorage`, solo en el dispositivo. Exportación e importación
  en JSON para hacer copias.
- Wake Lock durante las sesiones para que la pantalla no se apague.
- Service worker con estrategia cache-first: funciona sin conexión.
- Rutas relativas en todo el proyecto, así que funciona igual en la raíz de un dominio
  que en un subdirectorio de GitHub Pages.

### Archivos

```
index.html            aplicación completa (interfaz, lógica y estilos)
sw.js                 service worker para uso sin conexión
manifest.webmanifest  instalable como aplicación
icon.svg              icono
.nojekyll             evita el procesado de Jekyll en GitHub Pages
```

## Despliegue en GitHub Pages

En **Settings → Pages**, elige *Deploy from a branch*, selecciona la rama y la
carpeta `/ (root)`. No hay build: los archivos se sirven tal cual.

Para probarlo en local hace falta servirlo por HTTP —el service worker y el Wake Lock
no funcionan sobre `file://`:

```sh
python3 -m http.server 8000
```

## Limitaciones conocidas

- **WBTB y chequeos de realidad dependen de que la pestaña siga abierta.** Una página
  web no puede despertarte con fiabilidad: si el navegador se cierra o se suspende, la
  alarma no suena. La app lo advierte en pantalla y recomienda programar además la
  alarma del teléfono. Es una limitación de la plataforma, no un ajuste pendiente.
- El navegador puede denegar el Wake Lock; en ese caso la pantalla se apagará según
  los ajustes del sistema.
- Los datos viven solo en este dispositivo. Si se borran los datos del navegador, se
  pierden. Conviene exportar con regularidad.

## Aviso

Esta aplicación crea condiciones para estados de consciencia liminales. No es un
tratamiento ni un sustituto de atención de salud. No la uses si tienes epilepsia
fotosensible, psicosis, trastorno disociativo o si estás atravesando una crisis; los
estados de disolución perceptiva pueden agravar esas condiciones. Interrumpe cualquier
sesión que genere angustia. No la uses conduciendo ni en el agua.
