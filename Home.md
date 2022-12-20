 # Resultados Testing Problema 1

Aquí decimos toda la información que creemos necesaria acerca de los resultados del testing del Problema 1.

En la carpeta /src/main/java/BC03/P1 podemos encontrar la clase Fecha.java (hecha por nuestros compañeros Raúl y Adrián) que implementa el método para ver si un año es bisiesto y el control de datos. También, tenemos la clase Prueba.java que implementa un ejemplo de ejecución de la clase Fecha. Y en la carpeta /src/test/java/BC03/P1 tenemos la clase que implementa las pruebas de la clase Fecha.java.

En cuanto a los resultados del testing, se encuentran en la carpeta target y hemos obtenido un 85% en la clase Fecha (que era la que se quería testear), pero obtenemos un 54% de cobertura general porque la clase Prueba no la testeamos, porque no es necesario, y eso empeora los resultados generales.

![Imagen cobertura](https://github.com/pedroocampos/ISO2-2022-BC03-Testing-P1/blob/main/img/resultados_cobertura.png)

En cuanto a los resultados del testing obtenemos lo siguiente:

![Imagen resultados testing](https://github.com/pedroocampos/ISO2-2022-BC03-Testing-P1/blob/main/img/resultados_testing.png)

Los casos de prueba que hemos utilizado son los siguientes: 
* Test 1: hemos creado una fecha con día y mes igual a 1 y año igual a 0, como saltaba la excepción de año menor que 1 para que "pasara" el testing (aunque da el resultado que se esperaba) y no saliera como error hemos usado el Assert.fail
* Test 2: hemos creado una fecha con día, mes y año igual a 1 y da el resultado esperado que es que no era bisiesto.
* Test 3: hemos creado una fecha con día y mes igual a 1 y año igual a -100 y hemos hecho lo mismo que para el Test 1,
* Test 4: hemos creado una fecha con día y mes igual a 1 y año igual a 2012 y da el resultado esperado que es que si era bisiesto.

Todas estas pruebas están documentadas en el propio código de la clase FechaTest.java

# Mantenimiento

Tras la generación de los informes correspondientes obtenemos los siguientes resultados basados en los análisis de PMD y FindBugs:

![Imagen PMD](https://github.com/pedroocampos/ISO2-2022-BC03-Testing-P1/blob/main/img/resultados_pmd.png)
![Imagen FindBugs](https://github.com/pedroocampos/ISO2-2022-BC03-Testing-P1/blob/main/img/resultados_FindBugs.png)

