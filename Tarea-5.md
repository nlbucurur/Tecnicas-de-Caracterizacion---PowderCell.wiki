## Cuarzo y Cuprita

La cupitra es oxido de cobre en forma mineral, de color rojizo que cristaliza nen sistema cúbico, clase hexaoctaédrica. Este es un importante mineral extraido de minas de cobre. No se usa para joyería debido a su baja dureza, sin embargo es bastante usado en la electricidad y electrónica.

Por otro lado, el cuarzo, un mineral compuesto de silice, despues del feldespato, es el mineral as común de la corteza terrestre, tiene una dureza de grado 7 en escala de Mohs, de manera que puede rayar vidrio y algunos metales. Hay dos formas de cuarzo segun su estructra, el _bajo cuarzo_ tiene estructura trigonal y puede exitir hasta temperaturas de 573°C, mas alla de esta temperatura, se convierte en _alto cuarzo_ que tiene una estructura hexagonal. El cuarzo tiene propiedades piezoeléctricas cuando se aplica presión o tensión, ademas tiene propiedades piroeléctricas.

## ¿Qué datos necesitamos para generar los difractogramas?

Esta tarea propone distinguir los minerales **cuprita** y **cuarzo** mediante un difractograma de rayos X de una mezcla de estos en la misma proporción, por lo que procederemos a buscar en la base de datos [AMCSD](http://rruff.geo.arizona.edu/AMS/amcsd.php) estos dos minerales por su nombre en inglés _quartz_ y _cuprite_, se halló lo siguiente

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea5/01CuarzoBaseDeDatos.png" alt="drawing" width="600"/>
</p>

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea5/02CupritaBaseDeDatos.png" alt="drawing" width="600"/>
</p>

## Generar los difractogramas de rayos X

Al realizar lo archivos de texo que puede leer PowderCell (.cel), como lo mostrado en la [Tarea 3](https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/wiki/Tarea-3), tenemos los archivos [_cuarzo.cel_](https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Archivos/Tarea%205/cuarzo.cel) y [_cuprite.cel_](https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Archivos/Tarea%205/cuprita.cel), los cuales, al abrir en PowderCell _file -> load -> Escoger fichero -> abrir_ arrojan los siguientes esquemas de las esctructuras.

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea5/03Estructura.png" alt="drawing" width="700"/>
</p>

Obteniendo una combinación de difractogramas, separados por los colores rojo y azul, correspondientes para cuarzo y cupitra, respectivamente.

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea5/04DifractogramaSeparado.png" alt="drawing" width="700"/>
</p>

Sin embargo, en este caso, se tiene un material con la misma proporcion de cuarzo y cuprita, pero no se tienen los difractogramas por separado, mas bien se tiene la suma de ambos difractogramas, simulado de esta forma

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea5/05DifractogramasUnidos.png" alt="drawing" width="700"/>
</p>

## Análisis de los Difractogramas

En este caso, la única forma de saber que picos pertenecen a los minerales es sabiendo la proporcion de ambos minerales, ya que con este dato, se pueden usar las bases de datos de difractrogramas para cada mineral por individual y así se pueden encontrar qué picos pertenencen a cada uno sabiendo que el hallado es la suma de ambos difractogramas, y, se podrían asociar estos picos que se encuentran a la estructutra de mineral que tenga comportamiento similar.
Si no tuviesemos los datos de la proporcion de ambs minerales en el materíal, es mucho más díficil distinguir entre los picos de intensidad.