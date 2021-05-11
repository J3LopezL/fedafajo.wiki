# Grupo de trabajo 4

## Pruebas de extremo a extremo utilizando las herramientas Puppeteer y Kraken.

| Nombre                        | email                      |
| ----------------------------- | -------------------------- |
| Daniel García                 | df.garcia@uniandes.edu.co  |
| Fabio Julian Bernal Tibavisco | f.bernal@uniandes.edu.co   |
| Félix Edilson Acero Joya      | acerofel@uniandes.edu.co   |
| José Libardo López Lesmes     | jl.lopez77@uniandes.edu.co |

Repositorio pruebas E2E MISO 2021.

## Escenarios probados de la aplicación Ghost 3.3.0 

### 1. Inicio de sesión [José](https://github.com/J3LopezL)

#### 1.1. Iniciar sesión con un usuario en blanco y clave.

Descripción: en este escenario, se quiere iniciar sesión en Ghost con un usuario en blanco y utilizando una contraseña alfanumérica con un carácter especial, para lo cual se omite el campo del usuario y procede a llenar el campo de la clave y hacer clic en el botón de login o Sing in.
 
Resultados esperados: se espera que la aplicación no permita el acceso e informe al usuario. En la pantalla se observa que el botón cambia a color rojo y cambia el nombre por reintentar (Retry) y despliega un aviso en letra de color rojo, solicitando que se llene el formulario de inicio.

#### 1.2. Iniciar sesión con un usuario esperado y clave en blanco.

Descripción: en este escenario, se quiere iniciar sesión en Ghost con un usuario aparentemente valido y dejando la contraseña en blanco, para lo cual solo se llena el campo correspondiente al usuario y se hace clic en el botón de login o Sing in.
 
Resultados esperados: se espera que la aplicación no permita el acceso e informe al usuario. En la pantalla se observa el mismo comportamiento que el escenario anterior, el botón cambia a color rojo y se etiqueta reintentar (Retry) y despliega un aviso en letra de color rojo, solicitando que se llene el formulario de inicio.

#### 1.3. Iniciar sesión con un usuario esperado y una clave.

Descripción: en este escenario, se quiere iniciar sesión en Ghost con un usuario aparentemente valido que no ha sido registrado y una contraseña alfanumérica con un carácter especial, para lo cual solo se llena el campo correspondiente al usuario tipo cuente de correo electrónico y una clave con letras mayúsculas, minúsculas, un número y un carácter especial y se hace clic en el botón de login o Sing in.
 
Resultados esperados: se espera que la aplicación no permita el acceso e informe al usuario ya que no esta registrado en el sistema. En la pantalla se observa que en el botton del login aparece una animación de procesando, despliega un aviso en letra de color rojo informando que se ha negado el acceso, al hacer nuevamente clic en el inicio de sesión sin cambiar los datos el aviso cambia a muchos intentos de login.

#### 1.4. Iniciar sesión con un usuario y clave validos.

Descripción: en este escenario, se quiere iniciar sesión en Ghost con un usuario y contraseña validos y que esta registrado en la aplicación, para lo cual solo se llena el campo correspondiente al usuario y la clave con los datos registrados con anterioridad y se hace clic en el botón de login o Sing in.
 
Resultados esperados: se espera que la aplicación permita el ingreso y habilite las funcionalidades del administrador. Se observa que al hacer clic cambia la pantalla a la sección del administrador de contenidos, se pueden observar los menús de gestión de contenido y en la parte inferior izquierda el usuario que esta logueado, se finaliza el escenario cerrando la sesión del administrador.


### 2. Crear Post [Felix](https://github.com/Acer0Felix)

#### 2.1. Crear un Post

Descripción: Se accede a la página de Ghost 3.3.0 con las credenciales definidas, y en el menú vertical seleccionamos la opción “Post” para crear un nuevo post, dando click. El titulo de la prueba que se agrega es aleatorio al igual que dos líneas de texto aleatorias. Y se regresa al punto de inicio, debe aparecer como “draft”.

Resultado Esperado: El post creado en la página de post draft.

#### 2.2. Crear un Post y Publicarlo 

Descripción: Se accede a la página de Ghost 3.3.0 con las credenciales definidas, y en el menú vertical seleccionamos la opción “Post” para crear un nuevo post, dando click. El titulo de la prueba que se agrega es aleatorio al igual que dos líneas de texto aleatorias. Y se finaliza con publicar de forma automática y regresa al punto de inicio.

Resultado Esperado: El post creado en la página de post publicados.

#### 2.3. Crear un Post y Publicarlo de forma programada: 

Descripción: Se accede a la página de Ghost 3.3.0 con las credenciales definidas, y en el menú vertical seleccionamos la opción “Post” para crear un nuevo post, dando click. El titulo de la prueba que se agrega es aleatorio al igual que dos líneas de texto aleatorias. Y se finaliza con publicar de forma programada con fecha y hora aleatoria y regresa al punto de inicio.

Resultado Esperado: El post creado en la página del listado de post con estado programado.

#### 2.4. Crear un Post y intentar publicarlo pero cancelar: 

Descripción: Se accede a la página de Ghost 3.3.0 con las credenciales definidas, y en el menú vertical seleccionamos la opción “Post” para crear un nuevo post, dando click. El titulo de la prueba que se agrega es aleatorio al igual que dos líneas de texto aleatorias. Y se finaliza accediendo a publicar, pero se da click en cancelar y regresa al punto de inicio.

Resultado Esperado: El post creado como borrador sin publicar.

### 3. Crear Page [Fabio](https://github.com/fabiobernalt)

#### 3.1. Crear una página y publicarla exitosamente
Descripción: En este escenario, se inicia sesión con las credenciales establecidas, se abre la sección de Page, se da clic en crear una nueva página, se agrega un título aleatorio y una línea de texto, también aleatorio. Posterior se da clic en el botón publicar, se confirma su publicación inmediata y se regresa a la página anterior.

Resultados: Se espera encontrar en la lista de páginas, la recien creada con el nombre aleatorio dado.

#### 3.2. Crear una página y programar su publicación para futuro
Descripción: En este escenario, se inicia sesión con las credenciales establecidas, se abre la sección de Page, se da clic en crear una nueva página, se agrega un título aleatorio y una línea de texto, también aleatorio. Posterior se da clic en el botón publicar, se elige la opción para publicarla en el futuro y se confirma la selección.

Resultados: Se espera encontrar en la lista de páginas, la recien creada con el nombre aleatorio dado.

#### 3.3. Crear una página en borrador
Descripción: En este escenario, se inicia sesión con las credenciales establecidas, se abre la sección de Page, se da clic en crear una nueva página, se agrega un título aleatorio y una línea de texto, también aleatorio. Se regresa a la página anterior sin necesidad de publicarla.

Resultado: Se espera encontrar en la lista de páginas, la página en borrador con el nombre aleatorio dado.

#### 3.4 Crear una página, editar la primera página de la lista y descartar cambios
Descripción: En este escenario, se inicia sesión con las credenciales establecidas, se abre la sección de Page, se da clic en crear una nueva página, se agrega un título aleatorio y una línea de texto, también aleatorio. Se regresa a la página anterior posterior a su publicación. Se da clic en el primer elemento de la lista de páginas, se modifica el título de la página y se descartan los cambios al regresar.

Resultado: Se espera encontrar en la lista de páginas, la página inicialmente creada sin la modificación hecha al título

### 4. Crear Tag [Daniel](https://github.com/df-garcia)

#### 4.1. Creación de un Tag con nombre, slug y descripción

Descripción: Para este escenario, se debe iniciar sesión con las credenciales establecidas, ir a la sección Tags, dar click en crear Tag, diligenciar los campos asociados al nombre (con contenido), slug (con contenido) y descripción (con contenido). Finalmente, se debe dar click en la opción "Save" para guardar el Tag, revisar los resultados esperados y cerrar la sesión en Ghost.
 
Resultados esperados: Tras la ejecución del procedimiento de creación, al revisar la sección Tags, se espera tener un nuevo elemento con el nombre y slug correspondiente al Tag recién creado.

#### 4.2. Creación de un Tag con espacios en el nombre, slug y descripción

Descripción: Para este escenario, se debe iniciar sesión con las credenciales establecidas, ir a la sección Tags, dar click en crear Tag, diligenciar los campos asociados al nombre (cadena de texto con espacios), slug (con contenido) y descripción (con contenido). Finalmente, se debe dar click en la opción "Save" para guardar el Tag, revisar los resultados esperados y cerrar la sesión en Ghost.
 
Resultados esperados: Tras la ejecución del procedimiento de creación, al revisar la sección Tags, se espera que no exista ningún elemento con el nombre y slug correspondiente al Tag que se acaba de intentar crear.

#### 4.3. Creación de un Tag con nombre vacío, slug con contenido y descripción vacía

Descripción: Para este escenario, se debe iniciar sesión con las credenciales establecidas, ir a la sección Tags, dar click en crear Tag, diligenciar los campos asociados al nombre (cadena vacía), slug (con contenido) y descripción (con contenido). Finalmente, se debe dar click en la opción "Save" para guardar el Tag, revisar los resultados esperados y cerrar la sesión en Ghost.
 
Resultados esperados: Tras la ejecución del procedimiento de creación, al revisar la sección Tags, se espera que no exista ningún elemento con el nombre y slug correspondiente al Tag que se acaba de intentar crear.

#### 4.4. Creación de un Tag con descripción inválida (más de 500 caracteres)

Descripción: Para este escenario, se debe iniciar sesión con las credenciales establecidas, ir a la sección Tags, dar click en crear Tag, diligenciar los campos asociados al nombre (con contenido), slug (con contenido) y descripción (con más de 500 caracteres). Finalmente, se debe dar click en la opción "Save" para guardar el Tag, revisar los resultados esperados y cerrar la sesión en Ghost.
 
Resultados esperados: Tras la ejecución del procedimiento de creación, al revisar la sección Tags, se espera que no exista ningún elemento con el nombre y slug correspondiente al Tag que se acaba de intentar crear.

### 5. Modificar Post 

#### 5.1. Modificación del título de un Post [José](https://github.com/J3LopezL)

Descripción: para este escenario, se debe iniciar sesión con las credenciales de administrador, ir a la sección de Post, seleccionar el primer Post de la lista, se agrega al final del título la frase "by Team 4" y se actualiza.
 
Resultados esperados: Al listar los Post, debe aparecer el Post editado cuyo título esta complementado con la frase " by Team 4".

#### 5.2. Modificación del título de un Post [Daniel](https://github.com/df-garcia)

Descripción: para este escenario, se debe iniciar sesión con las credenciales de administrador, ir a la sección de Post, seleccionar el primer Post de la lista, eliminar el contenido del nombre del Post y guardar el recurso.
 
Resultados esperados: Al listar los Post, debe aparecer el Post editado cuyo título es "(Untitled)".

