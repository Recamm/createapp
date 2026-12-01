# CreateApp 0.2.3

Configurá skills y reglas en un **proyecto existente** desde un menú de terminal. También incluye una interfaz opcional de navegador.

Los ejecutables contienen su propio runtime. **No necesitás instalar Python, Node.js, npm ni Git para abrir CreateApp.** Las herramientas opcionales que use un asistente pueden tener sus propios requisitos.

## Estado de distribución

GitHub Actions ejecuta pruebas y builds nativos para Windows x64, Linux x64/ARM64 y macOS Intel/Apple Silicon. Cuando los cinco builds pasan, prepara una release en borrador para la versión de `runtime.py`. Revisá [Actions](https://github.com/Recamm/createapp/actions) para ver el resultado de cada plataforma.

Los comandos de descarga siguientes **requieren una release pública publicada**. Un borrador todavía no habilita las descargas públicas. Las releases existentes nunca se reemplazan automáticamente.

Reinstalar descarga la última release publicada, no el código de `main`. Para distribuir un catálogo nuevo hay que incrementar `runtime.VERSION`, esperar los builds y publicar el nuevo borrador. Si la versión no cambia, reinstalar vuelve a descargar el binario anterior aunque el repositorio ya contenga nuevas skills.

## Instalación con un comando

Windows x64, desde PowerShell dentro de tu proyecto:

```powershell
irm https://github.com/Recamm/createapp/releases/latest/download/install.ps1 | iex
```

Linux o macOS, desde una terminal dentro de tu proyecto:

```sh
curl -fsSL https://github.com/Recamm/createapp/releases/latest/download/install.sh | sh
```

El instalador selecciona el sistema/arquitectura, descarga el archivo de la release y comprueba su SHA-256. Instala en tu usuario, sin administrador ni sudo, y abre el configurador cuando hay una terminal interactiva.

- Windows: `%LOCALAPPDATA%\CreateApp\bin\createapp.exe`, con PATH de usuario.
- Linux/macOS: `~/.local/bin/createapp`. Si esa carpeta no está en PATH, se muestra el comando con su ruta completa; el instalador no edita tus archivos de shell.
- Las licencias se conservan en la carpeta de datos de CreateApp del usuario.
- El checksum comprueba integridad respecto de la release; no sustituye una firma de código independiente.

También podés descargar un archivo de release y extraerlo manualmente. No hay instalación permanente obligatoria: el ejecutable se puede usar desde esa carpeta.

## Actualizaciones

Cada ejecución de CreateApp comprueba si hay una release pública estable más nueva de `Recamm/createapp`, antes de procesar cualquier comando. Incluye `--help`, `--version`, `--doctor`, `--preview`, `--apply`, `--prefetch`, `--ux-search`, el menú y `--ui`. No usa caché: consulta de nuevo en la siguiente ejecución aunque se haya rechazado una actualización.

Primero comprueba si puede conectar con GitHub o el proxy HTTPS configurado, con timeout de conexión de 1 segundo. Si falla, no consulta releases ni muestra avisos. Si hay conexión, consulta la API con timeout de red de 2 segundos. Los fallos, límites de la API y ausencia de una versión nueva son silenciosos; continúa el comando original. No se envía el contenido del proyecto.

Cuando hay una versión nueva, muestra el aviso y pregunta en la terminal `Actualizar la instalacion de usuario ahora? [s/N]`. Enter o una respuesta negativa continúa con el comando original. Ctrl+C cancela el comando completo. Solo una respuesta afirmativa autoriza descargar y ejecutar el instalador de la versión ofrecida; ese instalador verifica el SHA-256 del paquete antes de reemplazarlo.

En Windows abre un actualizador en otra ventana que espera a que termine el proceso actual, para no reemplazar un ejecutable en uso. Cerrá también otras instancias de CreateApp. En Linux/macOS ejecuta el instalador y espera su resultado. Tras actualizar, volvé a ejecutar el comando original. Si la descarga o el inicio del instalador falla, continúa con la versión actual e informa el problema; en Windows, los errores posteriores se muestran en la ventana del actualizador.

Los avisos y la confirmación van a stderr para conservar la salida JSON de los comandos. Sin entrada interactiva, avisa si hay una versión nueva, pero no pregunta, no consume stdin ni instala: continúa el comando original. Para consultar y, si corresponde, ofrecer la actualización sin ejecutar otra operación:

```sh
createapp --check-updates
```

Sin actualización o conexión, este comando no imprime nada. No hay opciones ni variables de entorno para omitir el verificador. La instalación actualiza la ubicación de usuario del instalador, no el checkout del código fuente ni copias portables en otras carpetas. También se puede repetir manualmente el comando de instalación de cada sistema.

El aviso requiere que la nueva versión esté publicada, no en borrador; actualizar el ejecutable no modifica las configuraciones `.createapp` de proyectos existentes. Los dispositivos con un ejecutable anterior al verificador necesitan una primera actualización manual.

## Uso

Terminal, preguntando la carpeta:

```sh
createapp
```

Terminal, en el proyecto actual o indicando una carpeta:

```sh
createapp .
createapp /ruta/a/mi-proyecto
```

Interfaz opcional de navegador:

```sh
createapp . --ui
```

El servidor solo escucha en la computadora local y utiliza una autorización por sesión. No hay cuenta ni backend alojado. Mantené abierta la terminal mientras usás el navegador.

Otros comandos:

```sh
createapp --help
createapp --version
createapp . --doctor
createapp . --preview configuracion.json
createapp . --apply configuracion.json
```

La interfaz web permite exportar la selección. `--preview` no modifica el proyecto; `--apply` aplica explícitamente el JSON indicado.

## Selección recomendada

El menú utiliza flechas, Espacio para marcar y Enter para continuar. Los paquetes recomendados ya están seleccionados.

| Componente | Estado inicial y responsabilidad |
| --- | --- |
| Superpowers | Activo: único coordinador del proceso |
| Ponytail | Activo: simplicidad y revisión dentro del proceso elegido |
| UI UX Pro Max | Activo: usabilidad, responsive y accesibilidad |
| Anthropic Skills | Activo: frontend-design y webapp-testing |
| Addy Osmani Agent Skills | Activo: documentación oficial, seguridad y rendimiento |
| Matt Pocock Skills | Opcional, desmarcado: handoff y diseño de módulos, o coordinador alternativo |
| Graphify | Opcional, desmarcado: mapa consultable, solo bajo pedido |
| Impeccable | Opcional, desmarcado: refinamiento y auditoría visual, solo bajo pedido |
| Find Skills | Opcional, desmarcado: descubrir y evaluar skills, sin instalarlas automáticamente |
| Modern Web Guidance | Opcional, desmarcado y solo web: APIs nativas, compatibilidad y fallbacks; guías locales sin Node |
| Vercel React Best Practices | Recomendado para React/Next.js |
| Web Design Guidelines | Recomendado para web |
| Composition Patterns | Opcional, bajo pedido |
| Next Best Practices | Referencia solo cuando se elige Next.js |
| Supabase Postgres Best Practices | Referencia solo cuando se elige Postgres |

Podés elegir varios asistentes: Copilot, Codex, Claude Code, Cursor y OpenCode. Todos reciben el mismo contrato, con un asistente principal y un coordinador único. Seleccionar un asistente instala sus archivos de configuración; no instala ese producto ni contrata un modelo.

Las opciones avanzadas permiten elegir skills individuales dentro de los paquetes seleccionados. Las opciones incompatibles con el stack se omiten. Para quitar la skill del coordinador, primero elegí Proceso simple.

El preset inicial es **Equilibrado**: acordar el enfoque y ejecutar lo acordado; pruebas que reproduzcan lógica y bugs; comprobaciones adecuadas para cambios visuales/configuración. Subagentes desactivados y diseño existente conservado. Ágil aumenta autonomía; Riguroso exige TDD para cambios de comportamiento y revisión por hitos.

Impeccable queda desmarcado porque sus revisiones y recomendaciones visuales se solapan con Anthropic, UI UX Pro Max y Web Design Guidelines. Conviene activarlo para pedir refinamientos concretos, como pulir una pantalla o auditar una interfaz, sin añadir otra revisión automática ni reemplazar el diseño aprobado.

Find Skills queda desmarcado porque descubrir nuevas capacidades es una tarea puntual, no un paso obligatorio de cada proyecto. Conviene activarlo para buscar y comparar skills bajo pedido; instalarlas o actualizarlas requiere autorización explícita sobre su origen y alcance local/global.

Modern Web Guidance queda desmarcado porque complementa tareas web concretas, no coordina el proyecto ni obliga a modernizarlo. Al activarlo se consultan guías locales pertinentes para HTML, CSS y JavaScript del navegador, respetando los navegadores objetivo y los componentes existentes. Se omite en Python/backend.

## Reglas compartidas

`.createapp/POLICY.md` expresa las excepciones configuradas a los procesos originales:

- Un coordinador. Si elegís Matt, reemplaza el flujo de Superpowers.
- Un plan por funcionalidad y una revisión final consolidada.
- Una política común de pruebas y autonomía, sin entrevistas ni aprobaciones duplicadas.
- Un sistema visual: UI UX orienta usabilidad, Anthropic aporta identidad y Vercel revisa.
- Las reglas de Next.js no se aplican a Vite; los patrones dependen de la versión instalada.
- Ponytail simplifica sin recortar requisitos, seguridad o accesibilidad.
- Los especialistas no abren otros procesos de coordinación recursivamente.
- Graphify no inicia análisis, watchers, servicios o llamadas a modelos automáticamente.
- Impeccable se consulta bajo pedido, sin motor, hooks ni catálogo remoto automático; respeta DESIGN.md y la revisión consolidada.
- Find Skills no instala ni actualiza otras skills automáticamente, ni convierte los resultados remotos en fuentes revisadas del catálogo.
- Modern Web Guidance prioriza sus guías locales, sin búsquedas CLI obligatorias ni escaneos automáticos; no fuerza APIs sin soporte, casts inseguros ni cambios de build.

Se generan **perfiles locales adaptados `ca-*`**. Los originales se conservan sin modificar como referencias fijadas por commit, fuera de las carpetas que descubren skills. No se instalan los plugins oficiales completos, sus hooks, dashboards ni comandos nativos.

Estas instrucciones reducen solapamientos; no garantizan obediencia de un LLM ni neutralizan plugins globales. Si un plugin global contradice el contrato, desactivalo en esa sesión o aplicá las excepciones mediante el mecanismo de tu asistente. CreateApp no modifica instalaciones globales.

## Qué cambia en tu proyecto

- `.createapp/`: selección, contrato, guía de uso y fuentes originales verificadas.
- `.agents/skills/ca-*/` para los asistentes que comparten esa convención.
- `.claude/skills/ca-*/` si seleccionaste Claude.
- Una referencia al contrato en AGENTS.md y en el archivo propio de los asistentes seleccionados.
- `.gitignore`: agrega únicamente la carpeta de herramientas opcionales de CreateApp.

Las instrucciones existentes se conservan y se les agrega el bloque CreateApp. El código de tu app, package.json, dependencias, README y guía propia no se modifican. Los archivos de configuración en conflicto detienen la operación.

### Agregar skills sin reinstalar

Volvé a ejecutar `createapp` dentro de un proyecto ya configurado. Detecta los perfiles `ca-*` instalados y muestra **solo las skills faltantes compatibles** con el stack y coordinador actuales, incluidas las incorporadas al catálogo y las que antes dejaste sin seleccionar. Ninguna viene marcada: elegí las que quieras agregar y confirmá la vista previa. `createapp --ui` ofrece el mismo modo en el navegador.

También podés indicar skills individuales por su identificador, sin el prefijo `ca-`:

```sh
createapp . --add-skills impeccable find-skills --dry-run
createapp . --add-skills impeccable find-skills
```

El segundo comando autoriza directamente el agregado. Las skills ya instaladas se omiten; repetirlo no las reinstala. Sin selección o al cancelar, no se escribe nada.

Se conservan los perfiles existentes, instrucciones propias, fuentes fijadas y decisiones de coordinación, autonomía y diseño. Solo se actualiza el registro de selección y se agrega al contrato la lista de nuevos perfiles. Sus fuentes quedan aisladas en `.createapp/additions/` para no superponer versiones de un mismo proveedor. Un fallo de preparación no deja una instalación parcial.

Este modo **no actualiza ni elimina skills instaladas**, no cambia el stack/coordinador y no migra plugins ajenos a CreateApp. No repara automáticamente copias faltantes para otro asistente si el perfil ya existe en alguno de los asistentes configurados. Editar config.json por sí solo tampoco reinstala perfiles. `--apply` y `--preview CONFIG.json` siguen reservados para la primera configuración; actualizar el ejecutable permite descubrir el catálogo nuevo sin modificar por sí solo los proyectos.

## Funciones sin Python externo y herramientas opcionales

El ejecutable incluye Python y las fuentes seleccionadas. Puede ejecutar el buscador de UI UX Pro Max así:

```sh
createapp . --ux-search "minimal productivity app" --design-system
```

Este comando verifica los scripts contra el catálogo fijado antes de ejecutarlos. Los datos y referencias quedan junto al buscador. No necesita Python externo.

Graphify conserva una instalación separada y manual. Al seleccionarlo se prepara `.createapp/setup_graphify.py`, que necesita Python 3.10+ para crear su entorno local e instalar `graphifyy==0.9.95`. La referencia de Graphify está fijada por commit por separado; no se afirma identidad exacta con el paquete PyPI. No se ejecuta `graphify install`, para evitar registrar otro perfil.

Impeccable agrega el perfil adaptado `ca-impeccable` y sus guías originales de consulta, disponibles sin conexión. No instala su launcher, motor binario, detector, hooks ni comandos nativos; los modos live/generate tampoco están incluidos. El perfil lee PRODUCT.md y DESIGN.md existentes y usa las herramientas disponibles del asistente. Las funciones ejecutables oficiales requieren una instalación separada y autorización explícita.

Find Skills agrega `ca-find-skills` y su guía original fijada por commit. La guía se instala sin conexión; descubrir skills en skills.sh requiere acceso web. La búsqueda CLI con `npx skills find` necesita Node.js/npm y conexión, que CreateApp no instala. Se priorizan las herramientas web disponibles y se revisan contenido, scripts y licencia antes de recomendar una skill. No se habilita la instalación global ni se usa `-g -y` por defecto.

Modern Web Guidance agrega `ca-modern-web-guidance`, el SKILL.md original y 214 guías Markdown fijadas por commit. Se instalan y consultan sin Node ni conexión; no incluye el CLI, plugins, políticas TOML ni la skill de extensiones de Chrome. Los originales se conservan sin modificar, pero el perfil adaptado no aplica su activación obligatoria ni sus búsquedas automáticas con `@latest`.

Si se necesita el CLI, requiere una ejecución externa autorizada, Node.js 22+, npm y conexión: `npx modern-web-guidance@1.0.3 search "responsive data table"` (en Windows, `npx.cmd`). CreateApp no lo descarga ni ejecuta por sí solo. Los resultados remotos y la compatibilidad actual pueden diferir del snapshot local. `legacy-scan` se reserva para una modernización amplia pedida explícitamente: no es una auditoría completa y hay que verificar falsos positivos.

Las pruebas Python/Playwright de Anthropic también necesitan sus herramientas si se ejecutan literalmente. El asistente debe reutilizar su herramienta de navegador disponible cuando corresponda. `--doctor` informa requisitos; no los instala ni afirma que estén comprobados por encontrar un nombre en PATH.

## Fuentes y skills.sh

Catálogo base revisado el 24 de octubre de 2026; [Impeccable](https://github.com/pbakaus/impeccable) y [Find Skills](https://skills.sh/vercel-labs/skills/find-skills) incorporados el 1 de noviembre. Revisión de vigencia: 1 de diciembre de 2026. Se incorporó [Modern Web Guidance](https://github.com/GoogleChrome/modern-web-guidance) y se actualizó la selección de [Vercel](https://github.com/vercel-labs/agent-skills): Web Design Guidelines ahora incluye sus reglas fijadas para consulta sin red. React y Composition conservan el mismo contenido.

`source-cache/` incluye las fuentes revisadas para poder configurar sin conexión. `sources.lock.json` fija sus commits y hashes de blob Git. Las fuentes se preparan antes de escribir el proyecto y se verifica su contenido; no se ejecutan scripts al instalarlas.

Las consultas adicionales a documentación remota se tratan como referencias y no quedan fijadas por el hash del pack. El snapshot local de Modern Web Guidance no garantiza que sus datos de compatibilidad sigan vigentes.

La revisión de vigencia no reemplaza todos los proveedores por su último commit: Superpowers, Impeccable, UI UX Pro Max, Addy, Matt y Graphify tienen cambios upstream que requieren una migración revisada por separado. Se conservaron sus snapshots existentes. Find Skills, Ponytail y Anthropic no muestran cambios en los archivos seleccionados; Supabase y Next conservan el commit vigente al revisar. Questionary 2.1.1 y PyInstaller 6.22.3 siguen siendo las versiones publicadas actuales.

Graphify se conserva en `graphifyy==0.9.95`: la versión 0.9.124 exige Python 3.11.5+ y no es una actualización compatible con el requisito anterior de Python 3.10+. ECC no se instala como paquete ni añade otro coordinador.

## Desarrollo y publicación

Para trabajar sobre el código fuente sí necesitás Python; esto no afecta al usuario del ejecutable:

```sh
python -m pip install -r requirements-build.txt
python -m unittest discover -s tests -v
python createapp.py .
python createapp.py . --ui
python scripts/build.py
```

PyInstaller compila para el sistema donde se ejecuta. El workflow `.github/workflows/release.yml` prepara Linux x64/arm64, Windows x64 y macOS Intel/Apple Silicon en runners nativos. Cada build verifica el ejecutable con PATH vacío, configura un proyecto de prueba y ejecuta el buscador UI/UX con su runtime incluido.

Al subir un tag `v*`, el workflow construye todas las variantes y crea una **release en borrador** con assets, instaladores y SHA256SUMS. Se publica después de revisar los resultados. `workflow_dispatch` permite generar artifacts sin crear una release. Ver [docs/RELEASE.md](docs/RELEASE.md).

No hay firma de código ni notarización de Apple configuradas. Windows/macOS y las arquitecturas ARM no están validados por el build local Linux. Linux depende de glibc: la release de CI usa Ubuntu 22.04; el ejecutable local incluido se construyó en glibc 2.39 y no acredita soporte para distribuciones anteriores o Alpine/musl.

## Verificación y licencia

Ver [docs/VALIDATION.md](docs/VALIDATION.md) para resultados y límites. El código propio es MIT; las fuentes y runtimes conservan sus licencias, incluidas en la distribución.
