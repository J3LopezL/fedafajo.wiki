# Grupo de trabajo

## Pruebas de extremo a extremo utilizando la herramienta Puppeteer.
## 120 Escenarios sobre Ghost v3.42.5

| Nombre                        | email                      |
| ----------------------------- | -------------------------- |
| Daniel García                 | df.garcia@uniandes.edu.co  |
| Fabio Julian Bernal Tibavisco | f.bernal@uniandes.edu.co   |
| Félix Edilson Acero Joya      | acerofel@uniandes.edu.co   |
| José Libardo López Lesmes     | jl.lopez77@uniandes.edu.co |

Wiki pruebas E2E MISO 2021.

Para la realización de las pruebas se tiene un modulo centralizado (test-data) que gestiona los archivos, APIs y datos aleatorios requeridos.

Cada una de las pruebas puede ser ajustada en la cantidad de datos que se van utilizar a través de la variable `number` al interior de cada prueba. El modulo de administración se encarga de gestionar los datos, en el caso que los datos excedan los solicitados, se manejan en forma cíclica, es decir, se retomará nuevamente la información.

# Ejecución propuesta

### Realizar el paso de instalación mencionado en el paso #1 en el Readme.md en el repo y la instalación de los paquetes con `npm install`

```
npm run test:user
npm run test:tag
npm run test:post
npm run test:page
npm run test:login
```

# 1. Pruebas apriori.
- Las pruebas se realizan utilizando los archivos `loginData.js`, `login-test-data.json`, `tag-test-data.json`, `post-test-data.json` y `page-test-data.json`, información utilizada para las pruebas regsitro, login, tags, post y page. En total existen 30 escenarios que consumen este tipo de datos.

Los datos contenidos en los archivos pueden ser reemplazados conservando la misma estructura.

# 2. Pruebas seudo aleatorias.

- Las pruebas emplean datos generados aleatoriamente a través de una APIs de mockaroo, APIs administradas por el modulo central y desde las cuales se obtiene la información para la creación de tags, posts y pages. En total existen 30 escenarios que consumen este tipo de datos.

Las APIs utilizados son:

tags: https://my.api.mockaroo.com/valid_tags.json?key=4a5d83e0<br>
posts: https://my.api.mockaroo.com/posts.json?key=343e4d20<br>
pages: https://my.api.mockaroo.com/page.json?key=343e4d20<br>

# 3. Pruebas aleatorias.

- Las pruebas se realizan utilizando la herramienta Faker y los datos se obtienen en el momento de la ejecución de las pruebas en la validación de usuarios y creación de tags, posts y pages. En total existen 30 escenarios que consumen este tipo de datos.

# Pruebas Usuario y Login.

Para la creación del usuario administrador de la aplicación Ghost y como prueba para validar el registro de usuario y contraseña se utiliza el archivo loginData.js, un archivo de configuración mixta, información manual y datos obtenidos de la herramienta mockaroo.

Actualmente el archivo contiene 15 registros, 14 de los cuales son datos fallidos (pruebas negativas) y el último registro contiene los datos validos para el registro del usuario que se utilizará en las pruebas. Se Descartan usuario y password vacíos, no pasa y genera vario errores al validar.

En un segundo set de pruebas, utilizando la herramienta de generación aleatoria de datos faker, se hace un ataque de fuerza bruta intentando adivinar el usuario y la contraseña para ingresar a la aplicación. La variable number define el número de intentos, actualmente esta en cinco intentos.

Finalmente, utilizando el usuario administrador se utiliza faker para generar la contraseña y así obtener acceso a la aplicación, cabe anotar que para el segundo y tercer set de pruebas los casos representan pruebas negativas, sin embargo dado que se trata de ingreso de datos aleatorios, podría llagar a obtener acceso, caso en el cual se reportaría una falla en la prueba.  

# Pruebas de Creación de Tags.

Para la creación de Tags se planteó la generación de 10 escenarios de cada tipo. Para el caso de los escenarios con datos a-priori, se cuenta con un fichero en el proyecto que contiene diferentes casos de prueba que pueden ser utilizados como insumo para pruebas negativas sobre la funcionalidad. En segundo lugar, para el caso de los escenarios que utilizan un pool de datos dinámico aleatorio, se consume un API de generación de datos creado en Mockaroo al inicio de cada ejecución. Finalmente, para la ejecución de los escenarios de prueba con datos aleatorios se hizo uso del paquete faker, el cual permite generar datos de forma aleatoria en tiempo de ejecución. En este punto, vale la pena resaltar que para cada uno de los escenario de prueba de la funcionalidad de creación de tags se incluyeron los campos asociados al nombre, descripción, slug y color, así como un campo adicional asociado a la validez del Tag a crear.

## Evidencias

![Pruebas usuario](https://github.com/J3LopezL/Imagenes/blob/main/user.png)<br>![Pruebas post](https://github.com/J3LopezL/Imagenes/blob/main/post.png)![Pruebas tag](https://github.com/J3LopezL/Imagenes/blob/main/tag.png)<br>![Pruebas page](https://github.com/J3LopezL/Imagenes/blob/main/page.png)![Pruebas login](https://github.com/J3LopezL/Imagenes/blob/main/login.png)