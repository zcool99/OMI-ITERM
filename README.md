# Omi Dev Air 2.0

**Un entorno de desarrollo web en español para iTerm2 y Zsh en macOS.**

¿En qué me quedé ayer? En `tienda-demo`, el catálogo ya está listo y falta probar la compra. La bienvenida muestra el primer pendiente y avisa que MySQL está inactivo antes de abrir el navegador.

**Todas las capturas usan datos ficticios**, desde el equipo y las versiones hasta las rutas, las tareas y el estado de los servicios.

![Demostración de Omi Workbench con MySQL inactivo y el primer pendiente de tienda-demo](capturas/inicio.png)

**90 acciones** en **14 categorías** · **9 temas** · [Ver el catálogo](#catálogo-de-comandos) · [Proponer una idea](https://github.com/zcool99/OMI-ITERM/issues)

> **¿Lo puedo instalar?** Esta guía muestra cómo funciona Omi Dev Air. Los ejemplos requieren el perfil Omi Dev Air. Los archivos de instalación todavía no están publicados en este repositorio.

## Un menú para encontrar el comando

Escribe `omi` y busca por nombre, categoría o descripción. Por ejemplo, al escribir `web studio` aparecen las ocho herramientas para trabajar con sitios locales. Usa <kbd>↑</kbd> y <kbd>↓</kbd> para moverte, <kbd>Enter</kbd> para abrir y <kbd>Esc</kbd> para salir.

![El buscador de Omi muestra ocho resultados para web studio, con xampp seleccionado](capturas/menu.png)

Si ya sabes qué quieres hacer, escribe el comando directamente. Con `atajos` puedes consultar las teclas del perfil y con `ayuda todo` ver ejemplos de cada acción.

## Volver al proyecto sin perder el hilo

Desde `dashboard` elijo el proyecto. Dentro de su carpeta guardo una nota, apunto lo que falta y consulto el resumen del día.

```zsh
notas agregar "El catálogo está listo para la prueba de compra."
tareas agregar hoy Probar el carrito con un pedido ficticio
tareas agregar hoy Ajustar el botón de pago en móvil
hoy
```

![Omi Daily con dos tareas pendientes, la última nota, la rama de prueba y el estado de los servicios](capturas/diario.png)

Antes de salir, `pausa Revisar el total del pedido` guarda la carpeta, la rama y una nota. Al volver, `retomar` abre esa carpeta y compara la rama actual con la que dejé. Si son distintas, puedo decidir en cuál seguir trabajando.

## Revisar el entorno web

`xampp estado` consulta Apache, MySQL y PHP. Luego `compatibilidad` compara las versiones locales de Node, npm y PHP con los requisitos de `package.json` y `composer.json`.

![Diagnóstico de XAMPP y comprobación de versiones de Node, npm y PHP con el tema Cyberpunk Air](capturas/web.png)

| Cuando quiero… | Uso |
| --- | --- |
| Abrir el editor y el sitio local | `modo web` |
| Comprobar el estado HTTP y el tiempo de respuesta | `sitio 5173` |
| Ver los errores de Apache y PHP en vivo | `logsweb ambos` |
| Probar una ruta local | `endpoints GET http://localhost/api/demo` |
| Detectar paquetes que faltan | `dependencias` |

El puerto y la ruta son ejemplos. El servicio debe estar en ejecución. Para salir de los registros en vivo, pulsa <kbd>Ctrl</kbd> + <kbd>C</kbd>.

## Trabajar con batería

`bateria` muestra la carga y `termica` consulta el estado térmico que informa macOS. Con `modo viaje` el prompt deja de consultar Git, ejecutar Starship y mostrar sugerencias. Los ajustes de energía de macOS se mantienen intactos.

![La sesión pasa del prompt de colores al modo viaje y vuelve al estado normal](capturas/viaje.png)

En el ejemplo, `termica` ya indica que el ahorro de energía del sistema está activo. `modo viaje` simplifica la terminal de forma independiente. Usa `normal` cuando quieras volver a ver la rama de Git.

## Elegir los colores

`tema` abre el selector y guarda la paleta para las siguientes ventanas. Para recuperar el fondo violeta de la primera captura, usa `tema workbench`. Para el fondo oscuro y el acento rosa de Web Studio, usa `tema cyberair`.

![Selector de nueve temas de Omi, con una paleta de equipo ficticia](capturas/temas.png)

## Catálogo de comandos

<details>
<summary><strong>Ver las 90 acciones por categoría, con ejemplos</strong></summary>

Los ejemplos con `<equipo>` representan dos atajos personalizados. Sustituye ese marcador por el nombre configurado en tu perfil.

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
| `xampp estado` | Consultar Apache, MySQL y PHP |
| `logsweb ambos` | Seguir los registros de errores locales |
| `sitio 5173` | Consultar el estado HTTP y los tiempos locales |
| `endpoints GET http://localhost/api/demo` | Hacer una petición HTTP local |
| `dependencias` | Revisar paquetes instalados |
| `compatibilidad` | Revisar requisitos de Node, npm y PHP |
| `favicon logo.png` | Generar ICO y PNG para web |
| `optimizar demo.jpg` | Guardar una copia en WebP |

### Desarrollo web

| Ejemplo | Función |
| --- | --- |
| `correr` | Seleccionar script o servidor local |
| `abrir 5173` | Abrir sitio local o puerto |
| `qr 8000` | QR para la red local |
| `puertos` | Puertos y procesos visibles |
| `buscar texto carrito` | Buscar por nombre o contenido |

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
| `ver index.php` | Leer un archivo con bat |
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

Las seis capturas se generaron con un perfil aislado de Zsh, xterm.js y la fuente JetBrains Mono Nerd Font Mono. El perfil simula una tienda, sus archivos y un equipo de desarrollo. Los valores son ilustrativos. En iTerm2, la barra inferior añade gráficos de CPU, memoria y red, además de la batería y la hora.

Si compartes tu pantalla, `diario desactivar` oculta el resumen de próximas ventanas. Revisa también las rutas, los registros y la salida de tus comandos antes de publicar una captura.

## ¿Qué le agregarías?

¿Qué comando repites todos los días y te gustaría tener en el menú de Omi? [Comparte tu idea en un issue](https://github.com/zcool99/OMI-ITERM/issues/new) y cuéntame qué haces hoy, qué te gustaría escribir y qué resultado esperas ver.

[zcool99/OMI-ITERM](https://github.com/zcool99/OMI-ITERM) · [Licencia MIT](https://github.com/zcool99/OMI-ITERM/blob/main/LICENSE)
