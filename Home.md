![](https://github.com/TecnoLab/Cortadora-vinilo-Roland-camm1-GS-24/raw/master/wiki/images/roland-camm1-gs-24-picture-01.jpg)

# Introducción

En esta documentación se describe la **puesta en marcha** y uso de la **cortadora de vinilo** [Roland CAMM-1 GS-24](https://www.rolanddga.com/products/vinyl-cutters/camm-1-gs-24-desktop-vinyl-cutter/specifications) usando **sólo herramientas libres**

[Manual de usuario de la Rolan GS-24](https://github.com/TecnoLab/Cortadora-vinilo-Roland-camm1-GS-24/raw/master/download/gs-24_use_en.pdf) (En inglés)

# Software

| [[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/logos-software-libre.png|width=200px]] | **Sistema Operativo**: [Ubuntu GNU/Linux](https://es.wikipedia.org/wiki/Ubuntu) (16.04)
|----------|-----------|
| [[https://github.com/TecnoLab/Curso-fabricacion-digital-Breakers/raw/master/wiki/inkscape_logo.png|width=200px]]  | **Dibujo 2D, vectorial**: [Inkscape](https://inkscape.org/es/) (0.91)
| [[https://github.com/TecnoLab/Cortadora-vinilo-Roland-camm1-GS-24/raw/master/wiki/images/Inkcut-logo.png|width=200px]]  | [Inkcut](http://inkcut.sourceforge.net/) (Versión 1.0). Extensión para Inkscape 

# Instalación

Se describen los pasos para la instalación del software de gestión de la cortadora

TODO: Los pasos a seguir son: ...

## Punto de partida

Partimos de un ordenador con [GNU/Linux Ubuntu 16.04](https://www.ubuntu.com/desktop) Instalado. El primer paso es instalar el programa [Inkscape](https://inkscape.or) (Se puede hacer directamente desde Ubuntu software)

## Instalación de dependencias

Los paquetes que se necesitan tener instalados en **ubuntu 16.04** para ejcutar el software de la cortadora son:

* **python-gtk2**
* **python-serial**
* **librsvg2-common**
* **python-cups**

Se pueden instalar bien desde el **Ubuntu Software** o bien desde la **línea de comandos** ejecutando:

``` bash
$ sudo apt install python-gtk2 python-serial librsvg2-common python-cups
```

## Instalación de InkCut

* Descargar el paquete [InkCut-1.0.tar.gz](https://github.com/TecnoLab/Cortadora-vinilo-Roland-camm1-GS-24/raw/master/download/InkCut-1.0.tar.gz)

* Descomprimirlo en el directorio **.config/inkscape/extensions**, en el *Home* del usuario  

**Una forma de hacerlo** (Avanzado) es desde la línea de comandos, ejecutando:

```
tecnolab05@TecnoLab05 ~
$ tar -xzvf Descargas/InkCut-1.0.tar.gz -C .config/inkscape/extensions/
```

**La otra forma** es hacerlo gráficamente. Abrir el gestor de archivos e ir al directorio de **Descargas**

![](https://github.com/TecnoLab/Cortadora-vinilo-Roland-camm1-GS-24/raw/master/wiki/images/instalacion/Instalacion-01.jpg)

Pulsamos el botón derecho sobre el fichero **InkCut-1.0.tar.gz** y pinchamos en la opción de **Extraer aquí**

![](https://github.com/TecnoLab/Cortadora-vinilo-Roland-camm1-GS-24/raw/master/wiki/images/instalacion/Instalacion-02.jpg)

Se crea una carpeta nueva: **InkCut-1.0**

![](https://github.com/TecnoLab/Cortadora-vinilo-Roland-camm1-GS-24/raw/master/wiki/images/instalacion/Instalacion-03.jpg)

Entramos en ella

![](https://github.com/TecnoLab/Cortadora-vinilo-Roland-camm1-GS-24/raw/master/wiki/images/instalacion/Instalacion-04.jpg)

Abrimos un nuevo navegador de archivos y le damos a la opción Ver/Mostrar Archivos Ocultos (o pulsar directamente **Ctrl-H**) para ver los **ficheros ocultos**

![](https://github.com/TecnoLab/Cortadora-vinilo-Roland-camm1-GS-24/raw/master/wiki/images/instalacion/Instalacion-04-bis.jpg)

Nos aparecerá el **directorio .config**, entre otros

![](https://github.com/TecnoLab/Cortadora-vinilo-Roland-camm1-GS-24/raw/master/wiki/images/instalacion/Instalacion-05.jpg)

Navegamos hasta el directorio **.config/inkscape/extensions**, que estará **vacío** salvo que hayamos intalado previamente alguna otra extensión de inkscape

![](https://github.com/TecnoLab/Cortadora-vinilo-Roland-camm1-GS-24/raw/master/wiki/images/instalacion/Instalacion-05.jpg)

Seleccionamos el fichero **inkcutext1.inx** y la **carpeta inkcut** y los arrastramos al directorio .config/inkscape/extensions 

![](https://github.com/TecnoLab/Cortadora-vinilo-Roland-camm1-GS-24/raw/master/wiki/images/instalacion/Instalacion-07.jpg)

¡Ya tenemos el software de corte instalado!

## Instalación/Configuración del driver de la cortadora

* **Encendemos** la cortadora y la **conectamos al ordenador** a través del **cable USB** que trae
* Abrimos la ventana de la **configuración del sistema** y pinchamos en el **icono de impresoras**

![](https://github.com/TecnoLab/Cortadora-vinilo-Roland-camm1-GS-24/raw/master/wiki/images/instalacion/Configurtacion-01.jpg)

Le damos al **botón de añadir**

![](https://github.com/TecnoLab/Cortadora-vinilo-Roland-camm1-GS-24/raw/master/wiki/images/instalacion/Configurtacion-02.jpg)

Al cabo de unos segundos, en la parte de **Dispositivos**, nos aparecerá la cortadora como **Roland GS-24(A)**. La seleccionamos y le damos a **Adelante**

![](https://github.com/TecnoLab/Cortadora-vinilo-Roland-camm1-GS-24/raw/master/wiki/images/instalacion/Configurtacion-03.jpg)

Elegimos la impresora que viene por defecto: **Generic (Recomendado)** y pinchamos en **Adelante**

![](https://github.com/TecnoLab/Cortadora-vinilo-Roland-camm1-GS-24/raw/master/wiki/images/instalacion/Configurtacion-04.jpg)

Como controlador elejimos también el que viene por defecto: **Text-only (recomendado)** / **Generic text-only printer** y pinchamos en **Adelante**

![](https://github.com/TecnoLab/Cortadora-vinilo-Roland-camm1-GS-24/raw/master/wiki/images/instalacion/Configurtacion-05.jpg)

Nos aparece la **información** por defecto de la impresora. La cambiamos poniendo lo que nos interese. En el **Tecnolab** hemos puesto:

![](https://github.com/TecnoLab/Cortadora-vinilo-Roland-camm1-GS-24/raw/master/wiki/images/instalacion/Configurtacion-06.jpg)

El primer nombre es muy importante: **Cortadora-vinilo**. Es el que nos describe la cortadora y lo necesitaremos para su configuración desde inkcut. Le damos a **Aplicar**

Nos preguntará si queremos imprimir una página de prueba. **Decimos que NO**, dándole a **Cancelar**

![](https://github.com/TecnoLab/Cortadora-vinilo-Roland-camm1-GS-24/raw/master/wiki/images/instalacion/Configurtacion-07.jpg)

Nos apacerá nuestra **cortadora** como una impresora más

![](https://github.com/TecnoLab/Cortadora-vinilo-Roland-camm1-GS-24/raw/master/wiki/images/instalacion/Configurtacion-08.jpg)

# Haciendo el primer corte

Terminaremos de configurar Inkcut y haremos nuestro primer corte

## Lanzando Inkcut

Lo primero que hacemos es abrir **un Inkscape nuevo**. Si ya teníamos abierto uno, lo cerramos y lo volvemos a abrir

![](https://github.com/TecnoLab/Cortadora-vinilo-Roland-camm1-GS-24/raw/master/wiki/images/instalacion/Configurtacion-09.jpg)

Creamos una figura con **contorno cerrado**, como por ejemplo un triángulo (Algo sencillo para probar)
, usando la herramienta de dibujar trazos. **Lo seleccionamos**

![](https://github.com/TecnoLab/Cortadora-vinilo-Roland-camm1-GS-24/raw/master/wiki/images/instalacion/Configurtacion-10.jpg)

Nos vamos a la opción **Extensiones/Cutter/ploter** y ejecutamos **InkCut v1.0**

![](https://github.com/TecnoLab/Cortadora-vinilo-Roland-camm1-GS-24/raw/master/wiki/images/instalacion/Configurtacion-11.jpg)

Nos aparecerá la ventana de InkCut. Lo primero que haremos será **configurar la cortadora**. Esto sólo hay que hacerlo la primera vez. Pinchamos en el botón de ***propiedades** de la parte superior derecha

![](https://github.com/TecnoLab/Cortadora-vinilo-Roland-camm1-GS-24/raw/master/wiki/images/instalacion/Configurtacion-12.jpg)

En la ventana que aparece, pinchamos en el desplegable que pone **Interface**. Por defecto está señalado el interfaz **Serial**

![](https://github.com/TecnoLab/Cortadora-vinilo-Roland-camm1-GS-24/raw/master/wiki/images/instalacion/Configurtacion-13.jpg)

Lo cambiamos a **Printer** y en de printer, debajo, seleccionamos la cortadora: **Cortadora-vinilo**

![](https://github.com/TecnoLab/Cortadora-vinilo-Roland-camm1-GS-24/raw/master/wiki/images/instalacion/Configurtacion-14.jpg)

Pinchamos en el botón de **Guardar** y volvemos a la ventana principal del InkCut. Ya estamos listos para hacer la primera prueba. Encendemos la cortadora, seleccionamos el material y el punto de origen y le damos al botón que pone **Plot Path**

![](https://github.com/TecnoLab/Cortadora-vinilo-Roland-camm1-GS-24/raw/master/wiki/images/instalacion/Configurtacion-15.jpg)

En la ventana que aparece, pinchamos en **Send**. ¡La máquina empezará a cortar!

![](https://github.com/TecnoLab/Cortadora-vinilo-Roland-camm1-GS-24/raw/master/wiki/images/instalacion/Configurtacion-16.jpg)

En esta foto se puede ver el triángulo de prueba obtenido, cortado en vinilo negro, para pegar:

![](https://github.com/TecnoLab/Cortadora-vinilo-Roland-camm1-GS-24/raw/master/wiki/images/instalacion/triangulo-prueba.jpg)

# Consideraciones a tener en cuenta

TODO

# LOG y pruebas

## 24-Marzo-2017

* Cortadora recibida: Viernes, 24-Marzo-2017
* Modelo: [Roland CAMM-1 GS-24](https://www.rolanddga.com/products/vinyl-cutters/camm-1-gs-24-desktop-vinyl-cutter/specifications)
* Proyecto importante: [Inkcut](http://inkcut.sourceforge.net/), Cómo cortar desde inkscape, en linux

Entre la lista de cortadoras soportadas, están las siguientes:

* Roland cx-24
* Roland CM-24
* [Roland CAMM-1 servo GX24](http://dk.rolanddg.eu/en-dk/products/cutting-plotters/camm-1-servo-gx-24) ([Datasheet](http://www.neopost.dk/sites/neopost.dk/files/Product/Brochure/gx-24_datasheet.pdf))
* Roland Camm-1 Pro CM-300
* Roland Camm-1 CX24

El modelo del Tecnolab no es exactamente ninguno de los que aparece en la lista. El más parecido es el Roland Camm-1 CX24 y el Rolan CAMM-1 servo GX24. Este último es más moderno que el CX24. Y a su vez el GS-24 es más moderno que el GX-24

Ambos modelos, GS-24 y GX-24 comparten el mismo juego de instrucciones: **CAMM-GL III**. Parece que la principal diferencia es que el GX-24 va por USB-serie, mientras que el GS-24 por USB nativo

## 27-Marzo-2017

Para hacer pruebas, vamos a empezar con la **instalación del Inkcut**

* Nos conectamos a la [página índice del Inkcut](http://inkcut.sourceforge.net/)
* La versión actual es la **1.0**: [Download](https://sourceforge.net/projects/inkcut/files/InkCut-1.0.tar.gz/download) (Fichero **InkCut-1.0.tar.gz**)
* La instalación es muy sencilla. Sólo hay que descomprimir el fichero .tar.gz en el directorio $HOME/.config/inkscape/extensions
* Para probar el funcionamiento del software (sin máquina todavía), sigo las [instrucciones del tutorial de la web de inkcut](http://inkcut.sourceforge.net/pages/tutorial)

  * Colocamos un trazo y lo seleccionamos
  * Abrimos inkcut desde Extensions/Cutter-Plotter/InkCut-1.0
  * Aparece una ventana con este error:
```
Traceback (most recent call last):
  File "inkcutext.py", line 71, in <module>
    effect.affect()
  File "/usr/share/inkscape/extensions/inkex.py", line 268, in affect
    self.effect()
  File "inkcutext.py", line 47, in effect
    from app.main import InkscapePlugin
  File "/home/obijuan/.config/inkscape/extensions/inkcut/app/main.py", line 33, in <module>
    from bin.device import Device
  File "/home/obijuan/.config/inkscape/extensions/inkcut/app/bin/device.py", line 27, in <module>
    import cups
ImportError: No module named cups
```
* Instalo el paquete **python-cups** (No venía en las especificaciones)
* ¡Se abre la ventana de InkCut v1.0!

![](https://github.com/TecnoLab/Cortadora-vinilo-Roland-camm1-GS-24/raw/master/wiki/images/InkCut-01.png)

### Pruebas con el Driver

Conecto el ordenador linux a la cortadora, y desde un terminal ejecuto **dmesg** para ver si ha detectado algo:

```
$ dmesg
[...]
[14003.096638] usblp 2-1:1.0: usblp1: USB Bidirectional printer dev 8 if 0 alt 0 proto 2 vid 0x0B75 pid 0x0405
[16576.789012] usblp1: removed
[16584.793289] usblp 2-1:1.0: usblp1: USB Bidirectional printer dev 8 if 0 alt 0 proto 2 vid 0x0B75 pid 0x0405 
```

Ha detectado una interfaz de **impresora USB** (No tiene conexion serie, como los modelos anteriores)

* Abrimos la configuración del sistema

TODO (falta por documentar)

* **¡¡¡FUNCIONA!!! :-)**






