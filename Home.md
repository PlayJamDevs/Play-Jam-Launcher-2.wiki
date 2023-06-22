Welcome to the Play-Jam-Launcher-2 wiki!

## Fuentes del proyecto

* default: Barlow-medium
* headers: Barlow-black
* subtitles: Barlow-light

## Clases singleton

Events -> Contiene todas las señales globales que cualquier nodo puede disparar o sucribirse.

Globals -> Contiene todas las variables y utilidades de configuración que todos los nodos deberían compartir y poder ver.

## Colección de juegos 

Cada categoría debe tener su carpeta y luego cada juego debe tener tambien su carpeta única. Dentro de cada juego, deberán estar los siguientes archivos:

* <nombre_del_ejecutable>.exe -> *El ejecutable del juego*
* cover.png -> *la imágen que se usará como portada para presentar el juego en el menú*
* info.json -> *archivo con los datos específicos de cada juego*

El ejecutable es **requerido** para que los juegos sean reconocidos.

Los archivos **cover.png** y **info.json** no son necesarios. En caso de no estar presentes, dejar los datos en blanco y para el cover, colocar una imágen como placeholder (podemos llamarla `unknown_error.png`) para mostrar que no existe.

## Estructura del JSON

Estos son los datos que se leeran del JSON:

```
{
title: "",
year: 0,
author: "",
link: "",
description: "",
}
```

## Controles

![image](https://github.com/PlayJamDevs/Play-Jam-Launcher-2/assets/111393321/c46d2b70-2184-4edd-8284-7f1da7fe5d18)

### Teclado: 

* WASD: navegar menú
* ENTER: seleccionar
* ESC: volver

**La aplicación del launcher no debe poder cerrarse, solamente forzándola con ALT + F4**.