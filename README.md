# Omi Dev Air 2.0

**Desarrollo con Python y TypeScript desde iTerm2 y Zsh en macOS.**

Un carrito, dos carpetas y una misma rama. En `tienda-demo/api`, la API de Python calcula el total del pedido en centavos. En `tienda-demo/web`, la interfaz en TypeScript recibe ese total y lo muestra en la tienda. Al cambiar de carpeta, el prompt indica qué lenguaje estoy usando.

![Inicio de Omi Workbench con Python, TypeScript y los puertos de FastAPI y Vite](capturas/inicio.png)

**Todas las capturas usan datos de demostración.** El equipo, las versiones, los servicios y el proyecto son ficticios.

**90 acciones** en **14 categorías** · **9 temas** · [Ver el catálogo](#catálogo-de-comandos) · [Proponer una idea](https://github.com/zcool99/OMI-ITERM/issues)

> **¿Lo puedo instalar?** Esta guía muestra cómo funciona Omi Dev Air. Los ejemplos requieren el perfil Omi Dev Air. Los archivos de instalación todavía no están publicados en este repositorio.

## Un menú para encontrar el comando

Escribe `omi` y busca por nombre, categoría o descripción. Al filtrar por `desarrollo web` aparecen cinco acciones para ejecutar el proyecto, abrirlo en el navegador, generar un QR, consultar puertos o buscar en el código. Usa <kbd>↑</kbd> y <kbd>↓</kbd> para moverte, <kbd>Enter</kbd> para abrir y <kbd>Esc</kbd> para salir.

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

Esta selección incluye 88 ejemplos de Omi y 2 comandos del proyecto de demostración. El marcador `<equipo>` representa el nombre que cada equipo configura para sus atajos.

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
