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

Nota: para la creación del usuario administrador de la aplicación Ghost y como prueba para validar el registro de usuario y contraseña se utiliza el archivo loginData.js, un archivo mixto con información manual y datos obtenidos de la herramienta mockaroo.

El archivo contiene 23 registros, 22 de los cuales son datos fallidos y el ultimo registro contiene los datos validos para el usuario que se utilizan en las pruebas.
   

# 2. Pruebas seudo aleatorias.

- Las pruebas se realizan utilizando el archivo xxx.x, generado a partir de la herramienta Mockaroo de donde se obtiene la información para la creación de tags, post y page.

# 3. Pruebas aleatorias.

- Las pruebas se realizan utilizando la herramienta Faker y los datos se obtienen en el momento de la ejecución de las pruebas en la creación de tags, posts y pages.

Nota: la información almacenada en los archivos utilizados en las pruebas apriori y seudo aletarios puede ser extendida o reemplazada, siempre y cuando conserve la misma estructura.