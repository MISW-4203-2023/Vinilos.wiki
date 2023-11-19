# Perfilamiento

[Video Pruebas Profiler y Monkey test](https://uniandes.sharepoint.com/:v:/s/EquipoXXAplicacionesMviles/ERc85GcGhy1HjdM6kVKVTRwBkA_XaqGOi_OQhiWMp3Zvug?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZyIsInJlZmVycmFsQXBwUGxhdGZvcm0iOiJXZWIiLCJyZWZlcnJhbE1vZGUiOiJ2aWV3In19&e=2P1H3e)

## Análisis de ejecución de Profiler y Monkey test

1. Se habilita el profiler para nuestra aplicación: En esta pantalla nos permitirá observar el uso de memoria, CPU y Energia al ejecutar la aplicación:

![image](https://github.com/MISW-4203-2023/Vinilos/assets/123474214/824228f6-1877-4d07-b4d9-02270ca22b7c)

* Captura de memoria del Dump:

![image](https://github.com/MISW-4203-2023/Vinilos/assets/123474214/be3b50ff-b6fe-49a4-b1cd-1d1344d38361)

**Resultados**:
* Se encontraba con una aplicación en 50 MB de memoria en su ejecución
* Lo que mas cambia es el uso en memoria en graficas y el codigo nativo.
* Una vez terminado de ejecutar el Monkey Test el uso de memoria se mantiene estable.
* El pico mas alto de memoria esta cerca de los 300 MB, mientras que en el arranque de la aplicación se encontraba con un uso de memoria de 149 MB, y terminamos con 250 MG
* Se encuentra que no hay una interaccion que duplique el uso de la RAM, haciendo un uso responsable de la memoria.
* Ademas, se observa que donde hay tareas de alto procesamiento se ejecutan los garbarge collector.

* Captura de CPU: Se observan la cola de llamados de la aplicación "Vinilos": 

![image](https://github.com/MISW-4203-2023/Vinilos/assets/123474214/dd9484e8-f9fb-4e29-a270-df7dfabf59af)

Ademas se observan los hilos a solicitud de las imagenes o servicios:

![image](https://github.com/MISW-4203-2023/Vinilos/assets/123474214/45511476-24c6-4166-aae3-e53aae0c7013)


2. Ser habilita el network Inspector: Se visualizan los llamados que hace el monkey test.

![image](https://github.com/MISW-4203-2023/Vinilos/assets/123474214/b936e15f-f6f7-4fc2-a8ec-26166d8798ec)

En este inspector nos permitió en las pruebas manuales, observar el uso de caché para los recursos mas pesados, en el video se observa un ejemplo del uso de cache al entrar a el detalle de un artista la imagen siendo el recurso mas pesado, es precargada de la caché si ya fue consultada por segunda vez.


## Pruebas Monkey Test

Para realizar una prueba de navegación con monkey test se probaran todas las pantallas ya creadas: El siguiente comando permitirá realizar la ejecución por medio de una terminal, en el video se encontrará el funcionamiento, eso se utilizó principalmente para porder validar el uso responsable de la memoria, CPU y energia de la app:

`adb shell monkey -p com.team3.vinilos --throttle 100 -s 100 -v 1800 --pct-touch 30 --pct-trackball 30 --pct-motion 10 --pct-nav 20 --pct-majornav 10 --pct-syskeys 0`




