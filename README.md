# Kaizen · Centro de mando · versión 2

Dashboard personal para dividir el día en cinco bloques, con calendario, acuerdos por departamento, proyectos, metas, rachas y cierre Kaizen. Toda la aplicación es un solo archivo: `index.html`.

- **Dirección:** https://azrael-cqp.github.io/kaizen-dashboard/
- **Cuenta:** rafa@termprotect.es (acceso, datos en Drive y lo que apunta Claude)
- **Código:** este repositorio de GitHub; GitHub Pages lo publica solo.

## Cómo actualizar la app

1. En el repositorio, pulsa **Add file → Upload files**.
2. Arrastra el `index.html` nuevo (sustituye al anterior) y pulsa **Commit changes**.
3. Espera uno o dos minutos y recarga la app en el ordenador y en el teléfono. Abajo del todo, en **Progreso**, debe poner la versión nueva.

Los datos no se tocan al actualizar: están en tu Drive, no en el código.

## Qué hay de nuevo en la versión 2

| Qué | Dónde |
|---|---|
| Botón de sincronizar a un toque | Arriba a la derecha, en todas las pantallas |
| Agenda con un tema por línea, sin límite de tres | Bloque de reunión |
| Cuadros de texto que crecen solos | Todos |
| Lo que Claude reenvía sustituye a lo anterior, no se duplica | Planes, agendas y reuniones |
| Tareas con detalle en varias líneas | Lápiz junto a cada tarea |
| Tareas por fecha: cada día enseña las suyas y las atrasadas | Tareas personales |
| Tareas repetitivas (diarias, semanales, día fijo del mes) | Tareas personales → Tareas repetitivas |
| Mover o anular bloques y reuniones de un día | Botón **Horario** dentro de cada bloque |
| Proyectos: horas invertidas, último avance, siguiente paso, días parado | Progreso |
| Metas del trimestre con barra de avance | Progreso |
| Tiempo real frente a planificado, y tiempo por departamento | Progreso |
| Aviso «repasa esta reunión con Claude» al acabar una reunión | Hoy |
| Nota de cada reunión sobre 10, con su mejora | Bloque de reunión y Progreso |
| Historial de experimentos Kaizen | Progreso |

## Cómo se usa con Claude

Todo se hace hablando con Claude en el proyecto de Termprotect. La app recoge lo que Claude apunta al abrirse o al tocar el botón de sincronizar.

**Preparar el día siguiente.** Se lo cuentas bloque por bloque: qué miras en nueva línea de negocio, qué departamento trabajas, temas de cada reunión, qué aprendes y tus tareas. Claude lo coloca en su sitio, un punto por línea.

**Día corto o distinto.** «Mañana solo trabajo de 12 a 16». Lo habláis el día antes y Claude recoloca o anula los bloques que tú decidas.

**Tareas repetitivas.** «Cada lunes, revisar el cash flow» o «el día 5 de cada mes, cerrar pagos». La tarea aparece sola el día que toca. Si el día cae en fin de semana, pasa al lunes.

**Proyectos.** «Crea el proyecto Aplicación Termprotect». En el bloque eliges el proyecto en el que trabajas; el tiempo del temporizador se le suma y la nota de cierre queda como su último avance.

**Después de una reunión.** Marca «Reunión hecha». La app te avisa de repasarla. Envía la transcripción a Drive desde Tactiq y dile a Claude «repasa la reunión de…». Claude te propone tareas y pendientes, tú dices sí o no, y le pone nota.

**Repasos.** «¿Cómo viste el día de ayer?» o «analiza mi semana». Claude lee tus datos de Drive.

## Lo que conviene saber

- **Reconexión.** Google da permiso por una hora. Después el botón de arriba pone **Toca para reconectar**; un toque y sincroniza lo pendiente.
- **El temporizador es la base del tiempo.** Las horas por proyecto, bloque y departamento salen del botón Empezar/Pausar. Si no lo usas, esos números salen a cero.
- **La nota de las reuniones es una valoración** de Claude a partir de la transcripción, no una medida exacta. Sirve para ver la tendencia.
- **Dos dispositivos a la vez.** Si editas en los dos al mismo tiempo, gana lo último que llegó a Drive.
- **Copia de seguridad.** Progreso → **Descargar copia**.

## Pendiente para más adelante

- Botón «Analizar» dentro de la app, conectado a Claude por API (clave y pago por uso).
- Avisos en el teléfono al empezar cada bloque.
