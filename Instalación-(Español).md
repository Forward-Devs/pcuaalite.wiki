![](https://i.imgur.com/y5oOAoX.jpg)

**## Instalación**

### _Composer_

### **Tener instalado composer**

_Descarga composer: https://getcomposer.org/download/_

**1. - Descarga**

_Ejecutar el comando_ **`composer create-project forwarddevs/pcuaalite nombre-proyecto`** _remplazando "nombre-proyecto" por el nombre de la carpeta a crear, por ejemplo_  _composer create-project forwarddevs/pcuaalite pcu._

**2. - Configuración**

_En la carpeta raíz del proyecto nos encontraremos con el archivo_ **".env".**

_Debemos crear una **base de datos y configurarla.**_

_Remplazar los valores de_
**`DB_HOST`** _por el HOST de nuestra database._
**`DB_DATABASE`** _por el nombre de la database._
**`DB_USERNAME`** _por el usuario._
**`DB_PASSWORD`** _por la contraseña de nuestra database._

**3. - Instalación**

_Una vez instalado el proyecto ingresar a la carpeta raíz con CMD,_ **ejemplo `cd pcu`** _y ejecutar los comandos_:

**1) `php artisan migrate`**

**2) `php artisan db:seed`**

**Run / Ejecutar**

_Ingresamos a nuestra web, siguiendo este ejemplo deberás ingresar a "http://localhost/pcu/public"_

_**Si estás en un hosting recuerda definir el directorio root en la carpeta public.**_