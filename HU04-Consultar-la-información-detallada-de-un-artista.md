## Detalle - Consultar la información detallada de un artista

##### Editador por: Luis Solier Sajami

#### Identificador
HU04
#### Nombre
Consultar la información detallada de un artista
#### Resumen
**Como** usuario visitante **quiero** ver el detalle de un artista **para** ampliar la información sobre él.
#### Criterios de aceptación
* La información que se debe mostrar de un artista es:
  - Nombre Completo
  - fecha de nacimiento
  - descripcion
  - imagen referencial
  - albumes
  - premios obtenidos
* La fecha de nacimiento debe estar en formato: **dd Mes Año**, por ejemplo **10 de Octubre del 2022**
* Por cada premio se debe mostrar nombre, año de premiación y descripción
* Por cada album se debe mostrar nombre, año de lanzamiento e imagen referencial

#### Puntos de historia
5 PHU

#### Definition of ready
* Mockup de la pantalla lista de artistas
* API de backend con ruta de seleccionar todos los artistas
* Definicion de Api backend.

#### Definition of done
* Implementacion de layouts en Android
* Pruebas unitarias de los activities y clases de integracion con servicios.
* Integracion con API de backend para obtener el detalle de un artista.
* Pruebas funcionales manuales a la activity, hecho en las 4 versiones de Android previamente acordadas
* Pull Request de branch ´feature´ hacia branch ´develop´ hecho por el desarrollador y aprobado por al menos 1 desarrollador diferente al autor de PR
* La app Android compila exitosamente

### Mockups
Enlace a Figma asociado: 
[Clic aquí](https://www.figma.com/file/Ut9SsVoU1GTBiAUnyq96db/Material-3-Design-Kit-(Community)?node-id=51569%3A5809) <br>
![](https://github.com/clts-uniandes/DesarrolloMovil/blob/main/resources/mockups/Detalle%20de%20artista%20-%20main.png)
![](https://github.com/clts-uniandes/DesarrolloMovil/blob/main/resources/mockups/Albumes%20de%20artista.png)
![](https://github.com/clts-uniandes/DesarrolloMovil/blob/main/resources/mockups/Premios%20de%20artista.png)

### Subtasking
- [ ] Diseño de layout detalle artista principal
- [ ] Diseño de layout detalle artista - premios obtenidos
- [ ] Diseño de layout detalle artista - albumes
- [ ] Implementacion de activity para detalle artista principal
- [ ] Integrar servicio backend para detalle artista principal
- [ ] Realizar pruebas unitarias para detalle artista principal
- [ ] Implementacion de activity para detalle artista - premios obtenidos
- [ ] Integrar servicio backend para detalle artista - premios obtenidos
- [ ] Realizar pruebas unitarias para detalle artista - premios obtenidos
- [ ] Implementacion de activity para detalle artista - albumes
- [ ] Realizar pruebas funcionales manuales
