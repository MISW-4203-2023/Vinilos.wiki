## Buenas prácticas para consumo Memoria

Para ser responsable con el consumo de memoria en la aplicación y ya que nuestra aplicación está hecha sobre jetpack compose, se hace uso de [Listas Diferidas](https://developer.android.com/jetpack/compose/lists#lazy) (Lazy List en inglés)

```kotlin
@Composable
fun AlbumsList(
    albumList: List<Album>,
    goToDetail: (id: Long) -> Unit,
    modifier: Modifier = Modifier
) {
    LazyColumn(modifier = modifier.testTag("albums_list")) {
        items(albumList) { album ->
            AlbumCard(album = album, goToDetail = goToDetail)
            Divider()
        }
    }
}
```
_Ejemplo de uso de una LazyColumn_

Por otro lado y aunque no esté relacionado directamente con la memoria, la librería coil nos da la posibilidad de guardar en cache las imágenes y determinar el tamaño disponible en disco y memoria para esta cache. De esta manera el uso de los recursos de red se ven también optimizados.

