## Flujo de generación decódigo

### Repositorios
---

| Nombre                        | Ubicación (url/directorio)                                                          |Propósito   |
|------------------------------|--------------------------------------------------------------------------------------|------------|
| Central remoto | https://github.com/clts-uniandes/DesarrolloMovil | Repositorio principal Git para clonar y sincronizar desarrollos de los componentes de la aplicación móvil             |
| Local, Desarrollador| Máquina local del desarrollador                                                      | Copia local para trabajo remoto del desarrollador e integración de su trabajo al repositorio central de los componentes de aplicación móvil |

  
### Ramas
---
  
| Nombre rama           |Propósito |
|----------------------|----------|
| `main`                 | Esta rama contiene el paquete de funcionalidades entregadas al equipo calificador. |
| `release`              | Esta rama contiene el paquete de funcionalidades listas para ser entregadas al equipo calificador, se pueden realizar ajustes menores a la funcionalidad, pruebas o documentación de código. |
| `develop`              | En esta rama se integran los cambios desarrollados en cada feature. |
| `feat_<function_name>` | Cada rama feature, de aquí en adelante feat, contiene la implementación de una funcionalidad o historia de usuario. Se emplearán los números/enlaces a los issues descritos en el Project GitHub asociado |
| `fix_issue<numeroDeIssue>` | Cada rama de bugfix, de aquí en adelante fix, contiene el código implementado para resolver/cerrar un bug reportado como issue en GitHub. Se emplearán los números/enlaces a los issues respectivos en GitHub |
| `fix_<description>` | Se permite definir otras ramas de fix de código, que no son bugfixes en sí, para casos como mejoras de código, code cleanup, etc. Sólo se requiere definir brevemente el propósito del branch |



### Flujo
---

![image](https://user-images.githubusercontent.com/98668775/187054311-0fc3c4bd-40d4-494f-891e-e5ede0f0e33b.png)

### Acuerdos

| Acción                    | Quién   | Cuándo                                                         | Dónde     |
|---------------------------|---------|----------------------------------------------------------------|-----------|
| Clonar repos localmente   | Todos   | Al inicio del proyecto                                         | En los directorios de las máquinas locales de cada participante   |
| Crear rama develop        | ctoros  | Antes de arrancar proyecto Vinilos                             | Desde rama main  |
| Crear rama release        | Todos   | Al finalizar las funcionalidades de cada Sprint                | Desde rama develop  |
| Pull                      | Todos   | Antes y despúes de trabajar en funcionalidades de Vinilos      | Rama feat  |
| Push                      | Todos   | Al finalizar el trabajo realizado por día                      | Rama feat       |
| Pull Request              | Todos   | Al finalizar el trabajo de una historia de Vinilos             | Desde feat hacia develop    |
| Pull Request              | Todos   | Al verificar los test y las pruebas de funcionalidad de Vinilos | Desde feat hacia develop    |
| Merge                     | Todos   | Al verificar los test y las pruebas de funcionalidad de Vinilos al finalizar cada Sprint  | Rama release |
| Crear rama feature        | Todos   | Al empezar a trabajar en una nueva historia de Vinilos Ej: <<feat_HU01_listarCatalogoAlbumes>>  | Rama develop    |
