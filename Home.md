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

En la ventana que aparece, pinchamos en **Send** ¡La máquina empezará a cortar!

![](https://github.com/TecnoLab/Cortadora-vinilo-Roland-camm1-GS-24/raw/master/wiki/images/instalacion/Configurtacion-16.png)

En esta foto se puede ver el **triángulo de prueba** obtenido, cortado en **vinilo negro**, para pegar:

![](https://github.com/TecnoLab/Cortadora-vinilo-Roland-camm1-GS-24/raw/master/wiki/images/instalacion/triangulo-prueba.jpg)

# Consideraciones a tener en cuenta

* Los dibujos deben **convertirse a trayectos**. Por ejemplo si se hace un círculo, un rectángulo, estrella, etc... hay que seleccionar la figura y darle a la opción **Trayecto/objeto a trayecto**

TODO

* Textos
* Textos dentro de círculos...


# Autor

![](https://github.com/TecnoLab/Objetos-3D/raw/master/wiki/LogoTecnolab.png)

* [Juan González (Obijuan)](https://github.com/Obijuan) -  [Tecnolab](http://tecnolab.larueca.info/) - La Rueca Asociación

# Licencia

![](https://github.com/TecnoLab/Objetos-3D/raw/master/wiki/attribution-share-alike-creative-commons-license.png)

[Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/)


