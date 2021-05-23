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

# 1. Pruebas apriori.
- Las pruebas se realizan utilizando el archivo xxx.x, de donde se obtiene la información para la creación de tags, post y page.
- El archivo xxx.x esta construido con los siguientes atributos:
  - xxx
  - xxx

# 2. Pruebas seudo aleatorias.

- Las pruebas se realizan utilizando el archivo xxx.x, generado a partir de la herramienta Mockaroo de donde se obtiene la información para la creación de tags, post y page.

# 3. Pruebas aleatorias.

- Las pruebas se realizan utilizando la herramienta Faker y los datos se obtienen en el momento de la ejecución de las pruebas en la creación de tags, posts y pages.

Nota: la información almacenada en los archivos utilizados en las pruebas apriori y seudo aleatorios puede ser extendida o reemplazada, siempre y cuando conserve la misma estructura.


# Pruebas Usuario y Login.

Para la creación del usuario administrador de la aplicación Ghost y como prueba para validar el registro de usuario y contraseña se utiliza el archivo loginData.js, un archivo de configuración mixta, información manual y datos obtenidos de la herramienta mockaroo.

Actualmente el archivo contiene 15 registros, 14 de los cuales son datos fallidos (pruebas negativas) y el último registro contiene los datos validos para el registro del usuario que se utilizará en las pruebas. Se Descarta el usuario vacío y password vacío, no pasa y genera vario errores al validar.

En un segundo set de pruebas, utilizando la herramienta de generación aleatoria de datos faker, se hace un ataque de fuerza bruta intentando adivinar el usuario y la contraseña para ingresar a la aplicación. La variable numFaker define el número de intentos, actualmente esta en cinco intentos.

Finalmente, utilizando el usuario administrador se utiliza faker para generar la contraseña y así obtener acceso a la aplicación, cabe anotar que para el segundo y tercer set de pruebas los casos representan pruebas negativas, sin embargo dado que se trata de ingreso de datos aleatorios, podría llagar a obtener acceso, caso en el cual se reportaría una falla en la prueba.  