# Kaizen · Centro de mando

Dashboard personal para dividir el día en cinco bloques (nueva línea de negocio, desarrollo de departamento, reuniones, desarrollo personal y tareas), con calendario, acuerdos por departamento, rachas y cierre Kaizen.

Toda la aplicación es un solo archivo: `index.html`. No hay que instalar ni compilar nada.

## La idea en un minuto

Son tres piezas, y cada una hace una sola cosa:

- **GitHub** guarda el código (el archivo `index.html`). Es el almacén.
- **Vercel** coge ese código y lo publica en una dirección web. Es el hosting.
- **Google** hace de usuario y de almacén de datos. Entras con tu cuenta y todo se guarda en un archivo de tu Drive.

El resultado: abres la misma dirección en el teléfono, en el ordenador o en cualquier dispositivo, entras con tu Google y ves lo mismo.

Claude usa ese mismo Drive en los dos sentidos: **lee** lo que has hecho para analizarlo y **te apunta** lo que le dictas. No hace falta clave de API ni créditos; va con tu suscripción normal.

---

## Paso 1 · Subir el código a GitHub (5 minutos)

1. Entra en github.com con tu cuenta.
2. Arriba a la derecha, pulsa **+ → New repository**.
3. En **Repository name** escribe `kaizen-dashboard`.
4. Marca **Private** (solo tú lo ves). No marques nada más.
5. Pulsa **Create repository**.
6. En la página que sale, pulsa el enlace **uploading an existing file**.
7. Arrastra los dos archivos, `index.html` y `README.md`.
8. Abajo, pulsa **Commit changes**.

Cómo saber que está bien: en la página del repositorio ves los dos archivos en la lista, y `index.html` se llama exactamente así, en minúsculas. Vercel busca ese nombre.

Para cambiar algo más adelante: abre el archivo en GitHub, pulsa el lápiz, edita y **Commit changes**. O sube un `index.html` nuevo con **Add file → Upload files**; sustituye al anterior.

## Paso 2 · Publicarlo con Vercel (5 minutos)

1. Entra en vercel.com y regístrate con **Continue with GitHub**.
2. Pulsa **Add New… → Project**.
3. Elige el repositorio `kaizen-dashboard` y pulsa **Import**. Si no aparece, pulsa **Adjust GitHub App Permissions** y dale acceso a ese repositorio.
4. En **Framework Preset** deja **Other**. No toques nada más. Pulsa **Deploy**.
5. Al terminar te da una dirección del tipo `https://kaizen-dashboard-xxxx.vercel.app`. **Cópiala**, la necesitas en el paso 3.

A partir de aquí, cada vez que cambies `index.html` en GitHub, Vercel publica la versión nueva solo, en un minuto.

En este punto la app ya funciona, pero guarda solo en cada dispositivo. El paso 3 es el que une todos.

## Paso 3 · Crear el acceso con Google (15 minutos, una sola vez)

Los nombres de los menús de Google Cloud cambian de vez en cuando. Si alguno no coincide, busca el equivalente.

1. Entra en console.cloud.google.com con la cuenta de Google donde quieres guardar los datos. **Tiene que ser la misma cuenta de Drive que tiene conectada Claude.**
2. Arriba, en el selector de proyectos, pulsa **Proyecto nuevo**. Nombre: `Kaizen`. Créalo y selecciónalo.
3. Menú **APIs y servicios → Biblioteca**. Busca **Google Drive API** y pulsa **Habilitar**.
4. Menú **APIs y servicios → Pantalla de consentimiento de OAuth** (puede aparecer como **Google Auth Platform**).
   - Nombre de la app: `Kaizen`. Correo de asistencia: el tuyo.
   - Público: si la cuenta es de Google Workspace de la empresa, elige **Interno** y listo.
   - Si es una cuenta de Gmail normal, elige **Externo**, deja la app en modo **Prueba** y, en **Usuarios de prueba**, añade tu propio correo.
5. Menú **Credenciales** (o **Clientes**) **→ Crear credenciales → ID de cliente de OAuth**.
   - Tipo: **Aplicación web**. Nombre: `Kaizen web`.
   - En **Orígenes autorizados de JavaScript** pulsa **Agregar URI** y pega la dirección de Vercel del paso 2, sin barra al final. Ejemplo: `https://kaizen-dashboard-xxxx.vercel.app`
   - Pulsa **Crear**.
6. Copia el **ID de cliente**. Termina en `.apps.googleusercontent.com`. No es un secreto, puede ir en el código.

Qué permisos pide la app y por qué:

- **Crear y editar sus propios archivos en Drive**: para guardar tus datos.
- **Ver los archivos de tu Drive (solo lectura)**: para poder leer lo que Claude te apunta. La app solo busca los archivos cuyo nombre empieza por `kaizen-buzon-claude`; no abre nada más ni puede modificar nada tuyo.

Con una cuenta de Gmail normal, al conectar verás el aviso «Google no ha verificado esta aplicación». Es normal, porque la app es tuya y no está publicada. Pulsa **Configuración avanzada → Ir a Kaizen**.

## Paso 4 · Poner el ID en la app

1. En GitHub, abre `index.html` y pulsa el lápiz (**Edit**).
2. Busca esta línea, casi al principio del código:
   `GOOGLE_CLIENT_ID: '',`
3. Pega el ID entre las comillas:
   `GOOGLE_CLIENT_ID: '1234567890-abc.apps.googleusercontent.com',`
4. Pulsa **Commit changes**. Espera un minuto a que Vercel publique.

Para probar rápido sin tocar el código, también puedes pegarlo en **Progreso → Sincronización**, pero entonces hay que hacerlo en cada dispositivo.

## Paso 5 · Entrar desde cada dispositivo

1. Abre la dirección de Vercel en el ordenador.
2. Ve a **Progreso → Sincronización con Google Drive → Conectar con Google**. Acepta los permisos.
3. Arriba a la derecha verás **Sincronizado**. En tu Drive aparece el archivo `kaizen-dashboard-datos.json`.
4. Repite en el teléfono: abre la misma dirección y pulsa **Conectar con Google**. Aparecen los mismos datos.
5. En el teléfono, añádela a la pantalla de inicio para abrirla como una app:
   - iPhone: Safari → Compartir → **Añadir a pantalla de inicio**.
   - Android: Chrome → menú → **Añadir a pantalla de inicio**.

## Paso 6 · Usarlo con Claude

Todo esto se hace hablando con Claude en este proyecto, por voz o por texto.

### Dictarle cosas para que aparezcan en la app

Le dices a Claude lo que quieres y él lo apunta. Ejemplos:

- «Mañana en mis tareas quiero hacer esto, esto y lo otro.» → aparecen en **Tareas personales**.
- «Mañana quiero hablar con Neider de los retrasos de Barcelona.» → entra como tema en la agenda de la reunión de logística de ese día. Si ese día no hay reunión con él, ocupa el hueco libre; si no queda hueco, te lo deja como tarea «Hablar con Neider».
- «El jueves a las 14:50 ponme reunión con la agencia.» → reunión externa en ese hueco.
- «Mañana en nueva línea de negocio quiero mirar costes de Sevilla.» → queda escrito en el plan de ese bloque.
- «Apunta que Angie tiene que mandar el cierre antes del viernes.» → pendiente del departamento financiero.
- «Se me ha ocurrido una idea: línea de mosquiteras.» → lista de ideas.

Cómo funciona por dentro: Claude deja una nota en tu Drive y la app la recoge **la próxima vez que la abres** (o al pulsar **Sincronizar ahora** en Progreso). Verás el aviso «Claude te ha apuntado N cosas». Cada cosa se añade una sola vez.

### Que Claude analice lo que has hecho

- **Repaso diario** (en la silla de masaje): «¿cómo viste el día de ayer?». Claude abre `kaizen-dashboard-datos.json` de tu Drive y lo analiza.
- **Repaso del viernes**: «analiza mi semana». Lee el mismo archivo.
- **Sin sincronización o como respaldo**: Progreso → **Exportar esta semana**, y pegas el texto en el chat.
- **Reuniones de Meet**: activa la transcripción en la reunión. Google la guarda en tu Drive (carpeta *Meet Recordings*) si tu plan de Workspace lo incluye. Claude la lee de ahí, saca decisiones y pendientes y te los apunta en el departamento.

---

## Lo que conviene saber

- **Reconexión.** Por seguridad, Google da permisos de una hora. Pasado ese tiempo, la app sigue guardando en el dispositivo y arriba aparece **Toca para reconectar**. Un toque y sincroniza lo pendiente.
- **Dos dispositivos a la vez.** Si editas en los dos al mismo tiempo, gana lo último que llegó a Drive. Al volver a abrir la app en un dispositivo, primero baja lo que haya en Drive. En el uso normal (uno cada vez) no se nota.
- **Privacidad.** La dirección de Vercel es pública, pero en ella solo está el programa, sin datos. Los datos están en tu Drive, detrás de tu cuenta de Google.
- **Copia de seguridad.** Progreso → **Descargar copia** guarda todo en un archivo. **Restaurar copia** lo recupera.
- **Horas.** Los bloques usan la hora del dispositivo.

## Qué viene configurado y cómo cambiarlo

Horario (lunes a viernes):

| Hora | Bloque |
|---|---|
| 11:00 – 11:10 | Arranque |
| 11:10 – 12:10 | Nueva línea de negocio |
| 12:15 – 13:15 | Desarrollo de departamento |
| 13:20 – 14:05 | Reunión |
| 14:05 – 14:50 | Comida |
| 14:50 – 15:35 | Reunión o colchón |
| 15:35 – 16:35 | Desarrollo personal · IA (los primeros 20 minutos, masaje y repaso con Claude) |
| 16:40 – 17:50 | Tareas personales |
| 17:50 – 18:00 | Cierre Kaizen |

Reuniones por defecto. Todas se pueden cambiar día a día desde el desplegable, o diciéndoselo a Claude:

| Día | 13:20 | 14:50 |
|---|---|---|
| Lunes | IT · Wiston | General |
| Martes | Comercial · Leonor | Jefes de logística (primer martes del mes) |
| Miércoles | Logística · Neider | Team leaders · Manuel y David (semanas pares) |
| Jueves | Finanzas · Angie | Presupuestos (primer jueves del mes) |
| Viernes | Marketing · Andrea | Libre |

El bloque de desarrollo de departamento trabaja por defecto el mismo departamento con el que te reúnes después, así llegas a la reunión con el tema estudiado.

Para cambiar horarios, personas o departamentos de forma permanente, edita las listas `BLOCKS` y `DEPTS` al principio del código de `index.html`, o pídeselo a Claude.

Puntos: bloque de foco con nota 15, reunión hecha 10, día siguiente preparado 10, cierre Kaizen 10, día redondo +25, pendiente cerrado 5, tarea 2. Cada 200 puntos, un nivel.

## Segunda fase (pendiente)

- Botón «Analizar» dentro de la app, conectado a Claude por API. Requiere una clave de API y se paga por uso; la clave no puede ir en este código, necesita una función de servidor en Vercel.
- Avisos en el teléfono al empezar cada bloque.

---

## Referencia técnica: el buzón de Claude

Para que Claude apunte algo, crea en Drive un archivo **nuevo** cada vez (no edita uno existente), con estas características:

- Nombre: `kaizen-buzon-claude-AAAA-MM-DD-HHMM.json`
- Tipo de contenido `application/json`, sin convertir a documento de Google.
- Contenido: `{"items":[ ... ]}`. Cada elemento lleva un `id` único (por ejemplo `2026-12-21-1330-1`); la app lo usa para no duplicar.

Tipos de elemento:

| `type` | Campos | Qué hace |
|---|---|---|
| `task` | `text`, `date` (opcional) | Tarea en Tareas personales |
| `agenda` | `date`, `dept`, `text` | Tema en la reunión con ese departamento ese día |
| `meeting` | `date`, `slot` (`r1` = 13:20, `r2` = 14:50), `dept`, `title` y `text` (opcionales) | Fija la reunión de ese hueco |
| `plan` | `date`, `block` (`negocio`, `dept`, `personal`), `text` | Añade al plan del bloque |
| `action` | `dept`, `text`, `owner`, `due` | Pendiente de un departamento |
| `idea` | `text` | Idea de negocio |

Fechas en formato `AAAA-MM-DD`. Valores de `dept`: `it`, `comercial`, `logistica`, `finanzas`, `marketing`, `general`, `presupuestos`, `teamleaders`, `logjefes`, `externa`.
