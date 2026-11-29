# Mordisquitos, el Cofre Mímico

Una mascota de escritorio en pixel art que vigila cómo usas Windows y te concede logros absurdos (191, ocultos hasta que los consigues), con referencias a videojuegos y anime.

## Cómo arrancarlo
- **Ejecutable:** `dist\Mordisquitos.exe`. No necesita Python y se puede pasar a otras personas.
- **Desde el código:** doble clic en **Iniciar Mordisquitos.cmd** (hace falta Python 3 con tkinter).

## Actualizaciones para tus amigos (GitHub)
Configuración, una sola vez:
1. Crea un repositorio público en GitHub (por ejemplo `mordisquitos`).
2. En `mordisquitos.pyw`, pon `UPDATE_REPO = "tu-usuario/mordisquitos"`.
3. Publica la primera versión con los pasos de abajo y pasa ese `.exe` a tus amigos. Las copias anteriores no saben dónde buscar actualizaciones.

Para cada versión nueva:
1. Sube `VERSION` en `mordisquitos.pyw` (por ejemplo, de `1.0.0` a `1.1.0`).
2. Ejecuta `powershell -ExecutionPolicy Bypass -File publicar.ps1 "Qué hay de nuevo"`.
3. En la página de GitHub que se abre, arrastra `dist\Mordisquitos.exe` y pulsa **Publish release**.

Mordisquitos comprueba si hay versión nueva al arrancar y cada 6 horas (o con «Buscar actualizaciones» en el menú). Avisa, y con un clic se descarga, comprueba la huella SHA-256 y se reinstala solo. La partida de cada persona está en `%APPDATA%\CofreMimico`, así que actualizar no borra el progreso.

- **Clic** en el cofre: abre el Libro de Logros (logros, botín, estadísticas e informe).
- **Arrastrar**: lo mueves de sitio (si está paseando, cae al suelo).
- **Clic derecho**: botín, informe semanal, ocultar la mascota, activar o desactivar el paseo, silenciar sonidos, iniciar con Windows o cerrarlo.
- **Icono junto al reloj**: clic para mostrarlo u ocultarlo; clic derecho para su menú. Mientras está oculto sigue contando, y los logros llegan como notificaciones de Windows.

## Qué hace
- **Pasea** por encima de la barra de tareas, se sube a la ventana que tengas delante, viaja con ella si la mueves y se asoma por los bordes de la pantalla.
- **Reacciona** a lo que haces: se enfada con el clic de la ira, se asusta si abres el Registro o el Administrador de tareas y se queda frito con Alt+F4.
- **Pasa hambre**: adelgaza si no come y engorda si come mucho. Cada logro le da algo de comida, y en el Botín puedes darle objetos.
- **Evoluciona** al subir de nivel: madera (1), hierro (6), oro (12) y legendario (18). Se tarda semanas o meses.
- **Equipo**: los objetos marcados con 🎩 en el Botín se le pueden poner (sombreros, gafas, corona…).
- **Retos diarios** con recompensa y racha de días.
- **Informe semanal** cada domingo por la tarde.
- **Castigo por abandono**: si pasas 7 días sin abrirlo, el Sistema te confisca un logro.

## Privacidad
Solo cuenta acciones (teclas, clics, combinaciones, qué app está delante). No guarda lo que escribes ni los títulos de las ventanas. La partida se guarda en `%APPDATA%\CofreMimico\partida.json`; si algo falla, mira `errores.log` en esa misma carpeta.

Para empezar de cero, borra `partida.json` con Mordisquitos cerrado.
