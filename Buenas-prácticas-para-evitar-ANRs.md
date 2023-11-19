# Buenas prácticas para evitar ANRs

En la aplicación se hace uso de [corrutinas](https://kotlinlang.org/docs/coroutines-overview.html) y uso de [suspend](https://kotlinlang.org/docs/composing-suspending-functions.html) en la firma de los métodos para no bloquear el hilo principal y de esta manera evitar los ANR

```kotlin
        viewModelScope.launch {
            albumsUiState = AlbumsUiState.Loading
            albumsUiState = try {
                AlbumsUiState.Success(albumsRepository.getAlbums())
            } catch (e: IOException) {
                AlbumsUiState.Error
            } catch (e: HttpException) {
                AlbumsUiState.Error
            }
        }
```

_Ejemplo de uso de un llamado de corrutina_

```kotlin
suspend fun getAlbums(): List<Album>
```

_Ejemplo de la firma de un método_

También hacemos uso de la librería [coil](https://coil-kt.github.io/coil/compose/) que a su vez hace uso de corrutinas para obtener y desplegar las imágenes.

```kotlin
AsyncImage(
    model = ImageRequest
        .Builder(context = LocalContext.current)
        .data(artist.image)
        .crossfade(true).build(),
    error = painterResource(R.drawable.image_broken),
    placeholder = painterResource(R.drawable.icono_img),
    contentDescription = artist.name,
    contentScale = ContentScale.FillWidth,
    modifier = Modifier
        .fillMaxWidth()
        .aspectRatio(1F)
)
```

_Ejemplo de composable AsyncImage para desplegar la foto de un artista_


