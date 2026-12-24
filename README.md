# Omi Dev Air 2.0

**Desarrollo con Python y TypeScript desde iTerm2 y Zsh en macOS.**

[Instalar con Codex](#instalar-con-codex) · [Personalizar](#personaliza-tu-instalación) · [Prompt completo](PROMPT.md)

Un carrito, dos carpetas y una misma rama. En `tienda-demo/api`, la API de Python calcula el total del pedido en centavos. En `tienda-demo/web`, la interfaz en TypeScript recibe ese total y lo muestra en la tienda. Al cambiar de carpeta, el prompt indica qué lenguaje estoy usando.

![Inicio de Omi Workbench con Python, TypeScript y los puertos de FastAPI y Vite](capturas/inicio.png)

**Todas las capturas usan datos de demostración.** El equipo, las versiones, los servicios y el proyecto son ficticios.

**90 ejemplos** en **14 categorías** · **9 temas en la demo** · [Ver el catálogo](#catálogo-de-comandos) · [Proponer una idea](https://github.com/zcool99/OMI-ITERM/issues)

## Instalar con Codex

Necesitas **macOS y una sesión local de Codex** que pueda trabajar en tu Mac. El prompt contempla Apple Silicon e Intel. Si ya tienes iTerm2 y Zsh, Codex los reutilizará. Si falta iTerm2, Codex te pedirá permiso para instalarlo. Las herramientas opcionales se pueden omitir.

1. Abre Codex en una carpeta de trabajo local. Si ya tienes una copia de este repositorio, abre su carpeta.
2. Pega el bloque en el **chat de Codex**. Puedes añadir al final las preferencias de la tabla.
3. Revisa el plan y los permisos solicitados. Cuando Codex termine, abre **Profiles → Omi Dev Air** en iTerm2 y escribe `omi`.

```text
Usa el bloque de instrucciones de PROMPT.md para configurar Omi Dev Air en esta Mac.
El archivo está en el repositorio https://github.com/zcool99/OMI-ITERM.
Si tienes el repositorio abierto, lee PROMPT.md y README.md de esa copia.
Si no, consulta https://raw.githubusercontent.com/zcool99/OMI-ITERM/main/PROMPT.md
y el README de la misma revisión. Si no puedes leer el prompt, pídeme el bloque.
Respeta las preferencias que añada a este mensaje y conserva los demás valores
predeterminados del prompt. Si solicito diagnóstico, haz solo consultas de lectura.
Si solicito ajustes, conserva el resto de mi configuración. En los demás casos,
instala el perfil aislado, prueba el resultado y explícame cómo revertirlo.
```

**También puedes [copiar el prompt completo](PROMPT.md)** y pegarlo directamente en Codex. Esa opción sirve si Codex no puede consultar GitHub. Para que tenga todas las referencias sin conexión, abre una copia local que incluya el README y `capturas/`.

El repositorio contiene la especificación y las referencias visuales. Codex **genera la configuración en cada Mac**. Las funciones disponibles dependen de las herramientas instaladas y de lo que autorices. Clonar el repositorio por sí solo no cambia tu terminal.

## Personaliza tu instalación

Puedes dejar que Codex detecte el entorno o añadir preferencias al mensaje anterior. Si pegas el prompt completo, reemplaza las líneas correspondientes en **MIS PREFERENCIAS**. Usa una opción por línea. Para una primera revisión sin cambios, añade `accion = diagnosticar`.

| Si trabajas con… | Añade esta línea | Resultado esperado |
| --- | --- | --- |
| Varios proyectos | `entorno = auto` | Detecta el lenguaje al cambiar de carpeta. |
| Python | `entorno = python` | Reconoce el intérprete y el entorno virtual. Distingue una API de un script. |
| TypeScript | `entorno = typescript` | Identifica el gestor del proyecto y sus scripts disponibles. |
| API y aplicación web | `entorno = mixto` | Distingue las dos carpetas y permite puertos independientes. |
| Archivos, Git o estudio | `entorno = general` | Muestra navegación y productividad sin asumir servidores. |
| Una Mac portátil o con poca memoria | `energia = ligero` | Reduce las consultas y el trabajo del prompt. |
| Una Mac de escritorio | `energia = auto` | Omite los indicadores de batería cuando no corresponden. |

Elige `alcance = esencial` si quieres empezar con el menú, los proyectos, los temas y las notas. El valor predeterminado, `alcance = completo`, pide también las acciones del [catálogo](#catálogo-de-comandos) que admita tu equipo. Con `paquetes = existentes` se aprovecha solo lo instalado. En ese caso ya debes tener iTerm2 y Zsh.

<details>
<summary><strong>Ejemplo completo para Python y TypeScript</strong></summary>

Añade estas preferencias al mensaje corto. Sustituye las rutas, el editor y los puertos por los de tu proyecto. Si no los conoces, deja `auto`.

```text
entorno = mixto
proyectos = ~/demo/tienda-demo
editor = Visual Studio Code
puerto_api = 8000
puerto_web = 5173
alias_visible = Alex
tema = cyberair
fuente = JetBrains Mono Nerd Font Mono, 15 pt
diario = privado
```

Para una API en Python, usa `entorno = python` y define `puerto_api`. Para una interfaz en TypeScript, usa `entorno = typescript` y `puerto_web`. En scripts o proyectos sin servidor puedes omitir los dos puertos. Un puerto configurado no significa que el servidor esté en ejecución.

</details>

<details>
<summary><strong>Ejemplo para una Mac compartida o con pocas dependencias</strong></summary>

```text
entorno = general
alcance = esencial
energia = ligero
paquetes = existentes
alias_visible = ninguno
diario = privado
predeterminado = no
flotante = no
```

Conservas el perfil habitual y eliges Omi desde el menú de perfiles. Puedes pedir un tamaño de letra mayor con `fuente = monoespaciada, 18 pt`.

</details>

<details>
<summary><strong>Equipo, colores, atajos y ajustes posteriores</strong></summary>

- **Equipo**. Indica un alias y una carpeta de prueba con `equipo = atlas, ~/demo/atlas`. Si quieres un tema propio, indica también los colores de fondo, texto y acento. Los atajos personalizados serían `modo atlas` y `tema atlas`.
- **Colores**. Usa `tema = workbench` para el violeta de la portada o `tema = cyberair` para el fondo oscuro de las pruebas. Después puedes cambiarlo con `tema`.
- **Inicio**. Activa el resumen con `diario = visible` si quieres que se vean la nota y los pendientes al abrir una ventana. Con `privado` los consultas mediante `hoy`.
- **Ventana flotante**. Añade `flotante = sí` e indica una combinación libre. Para abrir Omi por defecto, pide `predeterminado = sí`.
- **Idioma y saludo**. Con `idioma = es` y `alias_visible = ninguno`, recibirás un saludo neutro en español. Puedes elegir otro idioma y un apodo.
- **Ajustes posteriores**. Vuelve a pegar el mensaje corto y añade únicamente los cambios que quieras hacer. Por ejemplo, para que Omi use letra grande y evite mostrar notas al inicio, añade este bloque.

```text
accion = ajustar
fuente = monoespaciada, 18 pt
diario = privado
```

</details>

### Prueba y vuelta atrás

Después de instalar, prueba estos comandos en una ventana de Omi.

```zsh
doctor
bienvenida
omi
```

`doctor` debe informar qué herramientas están disponibles. `bienvenida` debe mostrar datos de tu equipo y `omi` debe abrir el menú. Pulsa <kbd>Esc</kbd> para salir.

Para volver a tu terminal habitual, abre el perfil anterior. Para retirar Omi, usa la guía de reversión que Codex haya creado en esa Mac. Pídele que compruebe el inventario y el respaldo antes de retirar archivos, y que conserve tus notas y copias. Evita publicar esa guía local, ya que puede contener rutas personales.

## Un menú para encontrar el comando

Escribe `omi` y busca por nombre, categoría o descripción. En la demo, al filtrar por `desarrollo web` aparecen cinco acciones para ejecutar el proyecto, abrirlo en el navegador, generar un QR, consultar puertos o buscar en el código. Usa <kbd>↑</kbd> y <kbd>↓</kbd> para moverte, <kbd>Enter</kbd> para abrir y <kbd>Esc</kbd> para salir.

![Menú de Omi en la carpeta TypeScript con cinco acciones de desarrollo web](capturas/menu.png)

Si ya sabes qué quieres hacer, escribe el comando directamente. Con `atajos` puedes consultar las teclas del perfil y con `ayuda todo` ver ejemplos de cada acción.

## Volver al proyecto sin perder el hilo

Desde `dashboard` elijo el proyecto. Dentro de su carpeta guardo una nota, apunto lo que falta y consulto el resumen del día.

```zsh
notas agregar "La API ya devuelve el total en centavos."
tareas agregar hoy Probar el cálculo del carrito en Python
tareas agregar hoy Validar el tipo Pedido en TypeScript
hoy
```

![Omi Daily en la rama feat/carrito con tareas para Python y TypeScript](capturas/diario.png)

Antes de salir, `pausa Revisar el total del pedido` guarda la carpeta, la rama y una nota. Al volver, `retomar` abre esa carpeta y compara la rama actual con la que dejé. Si son distintas, puedo decidir en cuál seguir trabajando.

## Del cálculo en Python a los tipos en TypeScript

Desde `api/` ejecuto `python3 -m unittest -q`. Las tres pruebas cubren el carrito vacío, la suma de varios artículos y el rechazo de cantidades inválidas. Después cambio a `web/` y ejecuto `npm run tipos`. En este ejemplo el script llama a `tsc --noEmit`, que comprueba los tipos sin generar archivos JavaScript.

![Tres pruebas de Python correctas y verificación de tipos en TypeScript tras cambiar de api a web](capturas/web.png)

Los comandos de prueba pertenecen al proyecto de ejemplo. Con los servicios locales en ejecución, estas acciones de Omi ayudan a revisar el recorrido completo del pedido.

| Cuando quiero… | Uso |
| --- | --- |
| Abrir el editor y el sitio local | `modo web` |
| Medir la respuesta de la interfaz de Vite | `sitio 5173` |
| Consultar la API de FastAPI | `endpoints GET http://localhost:8000/pedidos/1` |
| Buscar dónde se usa el total | `buscar texto totalCentavos` |
| Revisar los paquetes de la interfaz | `dependencias` |

Usa el puerto y la ruta de tu proyecto. Los ejemplos de esta guía corresponden a la tienda ficticia.

## Trabajar con batería

`bateria` muestra la carga y `termica` consulta el estado térmico que informa macOS. Con `modo viaje` el prompt deja de consultar Git, ejecutar Starship y mostrar sugerencias. Los ajustes de energía de macOS se mantienen intactos.

![El prompt de TypeScript cambia al modo viaje y vuelve a mostrar la rama feat/carrito](capturas/viaje.png)

En el ejemplo, `termica` ya indica que el ahorro de energía del sistema está activo. `modo viaje` simplifica la terminal de forma independiente. Usa `normal` cuando quieras volver a ver la rama de Git.

## Elegir los colores

`tema` abre el selector y guarda la paleta para las siguientes ventanas. Para recuperar el fondo violeta de la primera captura, usa `tema workbench`. Para el fondo oscuro y el acento rosa de las pruebas, usa `tema cyberair`.

![Selector de nueve temas de Omi abierto en la carpeta de Python](capturas/temas.png)

## Catálogo de comandos

<details>
<summary><strong>Ver 90 ejemplos por categoría</strong></summary>

Esta selección incluye 88 ejemplos de Omi y 2 comandos del proyecto de demostración. Si elegiste el alcance esencial, consulta `ayuda todo` para ver las acciones instaladas. El marcador `<equipo>` representa el nombre que cada equipo configura para sus atajos.

### Omi Daily

| Ejemplo | Función |
| --- | --- |
| `hoy` | Tu proyecto, nota, pendientes y copia |
| `diario desactivar` | Ocultar el resumen en ventanas nuevas |
| `calendario` | Explorar el calendario por mes |
| `atajos` | Guía de teclado |

### Proyectos

| Ejemplo | Función |
| --- | --- |
| `dashboard` | Panel con estado Git y acciones |
| `proyectos` | Elegir una carpeta |
| `favorito` | Marcar o desmarcar el proyecto actual |
| `dev` | Abrir en VS Code y entrar |
| `trabajar` | Editor, estado y ejecución opcional |
| `nuevo` | Crear un proyecto web |

### Modos

| Ejemplo | Función |
| --- | --- |
| `modo` | Elegir entorno de trabajo |
| `modo web` | VS Code, navegador y proyecto |
| `modo <equipo>` | Abrir un proyecto con la configuración del equipo |
| `modo estudio 25` | Documentos, navegador y temporizador |
| `modo viaje` | Simplificar el prompt y ocultar la barra de estado |
| `modo reunion` | Simplificar la vista al compartir pantalla |

### Web Studio

| Ejemplo | Función |
| --- | --- |
| `python3 -m unittest -q` | Ejecutar las pruebas del proyecto en Python |
| `npm run tipos` | Ejecutar el script de TypeScript del proyecto |
| `sitio 5173` | Consultar el estado HTTP y los tiempos locales |
| `endpoints GET http://localhost:8000/pedidos/1` | Hacer una petición HTTP local |
| `dependencias` | Revisar paquetes instalados |
| `compatibilidad` | Revisar requisitos de Node y npm |
| `favicon logo.png` | Generar ICO y PNG para web |
| `optimizar demo.jpg` | Guardar una copia en WebP |

### Desarrollo web

| Ejemplo | Función |
| --- | --- |
| `correr` | Seleccionar script o servidor local |
| `abrir 5173` | Abrir sitio local o puerto |
| `qr 8000` | QR para la red local |
| `puertos` | Puertos y procesos visibles |
| `buscar texto totalCentavos` | Buscar por nombre o contenido |

### Git

| Ejemplo | Función |
| --- | --- |
| `repos` | Resumen de repositorios |
| `lazygit` | Interfaz visual de Git |
| `estado` | Rama y cambios del proyecto |
| `cambios` | Diferencias con Delta |

### Air Control

| Ejemplo | Función |
| --- | --- |
| `aire` | Ver la batería, la memoria y los procesos |
| `salud` | Ciclos, capacidad y estado |
| `consumo` | Procesos con más CPU y memoria |
| `autonomia` | Carga y tiempo estimado por macOS |
| `termica` | Estado térmico y ahorro de macOS |
| `ligero` | Simplificar el prompt de Zsh |
| `disco ~/demo/archivos` | Espacio asignado por carpeta |

### Archivos

| Ejemplo | Función |
| --- | --- |
| `yazi` | Explorador de archivos |
| `lista` | Listar archivos con iconos |
| `arbol` | Árbol de dos niveles |
| `ver carrito.ts` | Leer un archivo con bat |
| `markdown README.md` | Ver un documento Markdown |
| `marcar` | Guardar carpeta para saltos rápidos |
| `z tienda-demo` | Saltar a una carpeta guardada |
| `pesados ~/demo/archivos` | Los 20 archivos más grandes |
| `duplicados ~/demo/archivos` | Detectar duplicados por contenido |
| `capturas --ver` | Previsualizar la organización de capturas por mes |
| `convertir clip.mov` | Convertir imagen, audio o video |
| `pdfunir carta.pdf precios.pdf` | Combinar archivos PDF en el orden indicado |

### Sistema y batería

| Ejemplo | Función |
| --- | --- |
| `bateria` | Carga y estado de energía |
| `espacio` | Espacio disponible |
| `monitor` | Recursos en vivo con btop |
| `mantenimiento` | Revisión sin borrado |

### Productividad

| Ejemplo | Función |
| --- | --- |
| `pausa Revisar la vista` | Guardar contexto y nota |
| `retomar` | Volver sin cambiar de rama |
| `notas agregar Revisar el carrito` | Guardar una nota del proyecto |
| `tareas agregar hoy Probar el carrito` | Agregar una tarea para hoy |
| `pomodoro 25` | Iniciar el temporizador en minutos |

### Respaldos

| Ejemplo | Función |
| --- | --- |
| `snapshot` | Crear una copia selectiva del proyecto |
| `historial` | Consultar versiones guardadas |
| `restaurar` | Recuperar un archivo con confirmación |

### Personalización

| Ejemplo | Función |
| --- | --- |
| `bienvenida` | Mostrar el panel OMI Workbench |
| `tema tokyo` | Activar y guardar la paleta Tokyo Night |
| `focus` | Reducir el prompt |
| `presentacion` | Ocultar datos del prompt y ampliar letra |
| `normal` | Volver al modo habitual |
| `animacion activar` | Animar el saludo al estar conectado a corriente |
| `tema cyberair` | Paleta Cyberpunk Air |
| `tema <equipo>` | Activar la paleta personalizada del equipo |

### Utilidades cotidianas

| Ejemplo | Función |
| --- | --- |
| `descargas` | Ir a Descargas |
| `escritorio` | Ir al Escritorio |
| `documentos` | Ir a Documentos |
| `finder` | Abrir la carpeta en Finder |
| `copiaruta` | Copiar la ruta actual |
| `miip` | IP privada de la conexión |
| `wifi` | Conexión Wi-Fi disponible |
| `clima` | Consultar el clima en wttr.in |
| `comprimir carpeta` | Crear ZIP sin sobrescribir |
| `extraer carpeta.zip` | Extraer ZIP o TAR en carpeta nueva |
| `reloj` | Reloj digital |
| `matrix` | Efecto bajo demanda |
| `portapapeles limpiar` | Transformar texto sin historial |
| `velocidad` | Medir la conexión a Internet |

### Configuración y ayuda

| Ejemplo | Función |
| --- | --- |
| `doctor` | Revisar herramientas y dependencias |
| `ayuda` | Guía de inicio y atajos |
| `manual` | Abrir el catálogo paginado |
| `configuracion` | Ver archivos de Omi en Finder |

</details>

## Sobre las capturas

Las seis capturas se generaron con un perfil aislado de Zsh, xterm.js y la fuente JetBrains Mono Nerd Font Mono. La demo muestra cómo se vería el perfil adaptado a FastAPI y Vite. Las pruebas se ejecutaron con archivos de ejemplo y los indicadores de los servicios son simulados. En iTerm2, la barra inferior añade gráficos de CPU, memoria y red, además de la batería y la hora.

Si compartes tu pantalla, `diario desactivar` oculta el resumen de próximas ventanas. Revisa también las rutas, los registros y la salida de tus comandos antes de publicar una captura.

## ¿Qué le agregarías?

¿Qué comando repites todos los días y te gustaría tener en el menú de Omi? [Comparte tu idea en un issue](https://github.com/zcool99/OMI-ITERM/issues/new) y cuéntame qué haces hoy, qué te gustaría escribir y qué resultado esperas ver.

[zcool99/OMI-ITERM](https://github.com/zcool99/OMI-ITERM) · [Licencia MIT](https://github.com/zcool99/OMI-ITERM/blob/main/LICENSE)
