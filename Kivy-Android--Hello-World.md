# Introducción

Una vez completados los [primeros pasos](https://github.com/erknrio/kivy-tutorial/wiki/Kivy-first-steps) que nos llevarán a terminar con un Hello World, vamos a convertir dicho tutorial en una app para android generando su propio apk.

# Instalación

Contamos con diferentes métodos de instalación para usar [Kivy con Android](https://kivy.org/docs/guide/packaging-android.html) pero el recomendado y más sencillo es [buildozer](https://kivy.org/docs/guide/packaging-android.html#buildozer) además del que usaremos como ejemplo.

## Instalando buildozer

Si usamos Ubuntu solamente necesitaremos unos poco comandos. Sigue la [guía oficial](https://kivy.org/docs/guide/packaging-android.html#buildozer) para clonar el repositorio e instalar las [dependencias](http://buildozer.readthedocs.io/en/latest/installation.html).

Existe una [versión pip](https://pypi.python.org/pypi/buildozer/0.32)  que podemos instalar mediante `pip install buildozer`. No uses pip3 ya que buildozer está escrito en python 2. En mi Ubuntu 16.04 (64 bits) me dio problemas esta opción.

Termina con un `buildozer init` en tu proyecto, que generará el fichero `buildozer.spec` y configura las diferentes [opciones](http://inclem.net/2014/01/12/kivy-crash-course/2_building_an_android_apk/#populating-your-buildozer-spec).

Con cambiar el log_level a 2 tienes para empezar, el resto es una cuestión personal.

# Generando el apk

Ya tendrás configurado el `buildozer.spec`, ¿verdad?.

## Paso 1

Vamos a comprobar que todo funciona correctamente, descargar el sdk y el resto de extras necesarios. Para ello usamos el comando `buildozer android debug`. Este comando puede fallar en su primera ejecución, de ser así inténtalo otra vez.

**Posible error:** `TypeError: write() argument 1 must be unicode, not str`.

## Paso 2

Habilita en tu dispositivo Android la depuración USB. Puedes seguir [esta guía](https://www.elandroidelibre.com/2015/01/como-activar-el-modo-depuracion-usb-en-android.html) o realizar un búsqueda rápida en [google](http://bfy.tw/AUi6).

## Paso 3

Si todo fue correcto, conecta tu dispositivo y usa `buildozer android debug deploy run`, te pedirá que des acceso a la app, pulsa en "Aceptar" en tu dispositivo y continúa. Si por algún motivo se detuvo el proceso ejecuta el comando nuevamente en la consola de tu ordenador.

### Errores conocidos

- Este pasa la primera vez que construimos la app:
`TypeError: write() argument 1 must be unicode, not str`.

- A veces la app se puede abrir y cerrar directamente o tener un comportamiento indeseado, ¿cómo **debugeamos**?:
Usa `buildozer android deploy run logcat`.

# Jugando con el texto

Si todo ha ido bien deberías ver el texto "Hello World" o al menos las letras finales en pantalla. Muévelo, redimensiona, juega un poco, ya tienes tu primera app android hecha con kivy :-).