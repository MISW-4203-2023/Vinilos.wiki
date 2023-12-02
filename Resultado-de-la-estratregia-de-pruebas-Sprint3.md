# Desarrollo y resultado de la estrategia de pruebas Sprint 3
 
## Pruebas Unitarias 

Se realizó el desarrollo y ejecución de pruebas unitarias para comprobar el funcionamiento de los componentes Viewmodel y Repository para las historias de usuario. 

### Pruebas sobre CollectorsRepository 

Para la realización de estas pruebas fue necesario primero modificar un objeto que contenga la lista del objeto Collection esta va a emular los datos que vienen del API Rest, esto se configuró en el archivo FakeDataSource 

![image](https://github.com/MISW-4203-2023/Vinilos/assets/123474214/98bb89dc-a891-49b4-a5e8-7b3960cbce62)

Después se creó un FakeApiService para Coleccionistas, este va a emular el comportamiento del ApiService real que se usó para traer la información de cada una de las listas. 

![image](https://github.com/MISW-4203-2023/Vinilos/assets/123474214/ff559685-735a-43aa-ac35-04c50422c66f)

![image](https://github.com/MISW-4203-2023/Vinilos/assets/123474214/7c380412-c3ad-42a7-9c06-86d180cb7d8f)


Al igual que el ApiService es necesario emular el repository 

![image](https://github.com/MISW-4203-2023/Vinilos/assets/123474214/2f564ba9-53e9-4007-8ef8-22ec30c5a272)


Por último se crean las clases que van a contener los test y que probarán el funcionamiento de del  repository, dentro de cada prueba se realiza un assertEquals para comparar lo que traen las listas de FakeDataSource versus lo que trae el repository emulado. 

![Captura de pantalla 2023-12-01 193004](https://github.com/MISW-4203-2023/Vinilos/assets/123474214/f7a51dd3-2771-458a-9b00-922c1b4b4797)

![Captura de pantalla 2023-12-01 193217](https://github.com/MISW-4203-2023/Vinilos/assets/123474214/d3460c70-ad42-41f3-869f-75add51b6d37)

![Captura de pantalla 2023-12-01 193224](https://github.com/MISW-4203-2023/Vinilos/assets/123474214/ed206459-f69c-4fce-a242-20163f970238)


### Ejecución de las pruebas: 

![Captura de pantalla 2023-12-01 193429](https://github.com/MISW-4203-2023/Vinilos/assets/123474214/d010aede-6fbb-4bae-b012-72722198ae7a)


### Pruebas sobre los viewmodels 
Para este caso se realizaron las pruebas unitarias sobre los viewModel , con el fin de comprobar que cada viewModel cumpla con la función de conectarse con el AppContainer además de guardar las listas en el UiState correspondiente. 
Para estas pruebas se reutilizaron el FakeApiService para Collectors así como el FakeNetworkRepository. 
Por otro lado, se tuvo que emular el distpacher del main creando uno propio en donde van a contener las rules de starting y finished 
![image](https://github.com/MISW-4203-2023/Vinilos/assets/123474214/1c064d0d-b7ff-4d86-8a4b-2386459ace96)

Por último se crearon las pruebas en el archivos CollectorsViewModelTest
![image](https://github.com/MISW-4203-2023/Vinilos/assets/123474214/dae4bbfe-4181-4f62-a8ae-4fc8c232b09b)

Ejecución de las pruebas: 
![image](https://github.com/MISW-4203-2023/Vinilos/assets/123474214/94a53f6d-323e-40a9-b360-af7c38363fa9)


# Pruebas automatizadas de la interfaz de usuario 
 
Se llevó a cabo una evaluación exhaustiva de la aplicación a través de pruebas automatizadas con el propósito de asegurar tanto la correcta funcionalidad de la navegación como la presentación adecuada de los elementos de la interfaz, como los iconos, en sus respectivas pantallas correspondientes. 
Durante este proceso de pruebas, se hizo uso de la herramienta de construcción Gradle. Esta herramienta posibilita la compilación de dependencias específicas para pruebas de interfaz de usuario (IU), activándose exclusivamente al ejecutar dichas pruebas. 
 
 
Las pruebas automatizadas de UI se dividieron principalmente en 2 actividades  
 
## Pruebas de navegación 
 
Para llevar a cabo la validación, se empleó el componente Jetpack Navigation. Este componente permitió establecer rutas de navegación mediante clics, asegurando así que el recorrido condujera a las pantallas indicadas. No se adiciona en las pruebas de navegación a diferencia del Sprint 1: Estos tests abarcaron distintos aspectos para confirmar la efectividad de la aplicación a continuación se mencionan los trabajados: 

1.	Verificar que la ruta de navegación coincidiera con cada uno de los botones presentes en la barra inferior (menú). 
2.	Comprobar que el botón de salida estuviera exclusivamente presente en las pantallas de listas. 
3.	Confirmar que la pantalla de inicio coincidiera con la pantalla que contenía los botones de ingreso. 
4.	Validar que el botón de "coleccionista" dirigiera hacia la pantalla de lista, como estaba previsto. 
5.	Validar que el botón “volver” (<-)  exista exclusivamente para pantallas de detalle 

 
## Pruebas de UI con datos Fake 
 
Adicional al sprint 1, se modificó el repositorio Fake que devolviera de forma aleatoria un listado de 100 coleccionistas además de los albumes y los artistas para cada una de las pantallas de pruebas. 
Se ejecutaron pruebas de funcionalidad que validaron en este sprint lo siguiente: 
1.	Que se pueda navegar al detalle de cada uno de los álbumes y artistas que se listan en la pantalla, mostrando la información precargada para cada uno de ellos. 
2.	Que en caso de tener una excepción de tipo IO o de red, la aplicación no se rompe y muestra la pantalla correspondiente, para esto se creó una pantalla de error personalizada con el fin de ser mas amigable para el usuario. 
3.	Que permita visualizar los coleccionistas en su respectiva pantalla, así como que aparecen en el orden expuesto por el Repositorio Fake

![image](https://github.com/MISW-4203-2023/Vinilos/assets/123474214/3d09593e-9fe2-439a-a1e1-171e92aaa8ca)


## Accesibilidad

## Analisis de desempeño
