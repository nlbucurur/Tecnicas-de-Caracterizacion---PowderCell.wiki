## Barita, Cuarzo y Sal

La Barita es un mineral de la clase de los sulfatos. Es la principal mena del bario, hace parte del mismo grupo de la angelsita, estudiada en el [ejemplo A](http://www.ehu.eus/imacris/PIE05/web/AMCSD.htm) de la documentación. Esta cristaliza en clase piramidal del sistema rómbico. Esta tiene diferentes usos en la industria, como en los barros de perforación de pozos, producción de agua oxigenada, fabricación de pigmentos blancos, en pinturas, en la industria de caucho, vidrio, frenos y recubrimiento en las salas de rayos X.

El cuarzo, un mineral compuesto de silice, despues del feldespato, es el mineral as común de la corteza terrestre, tiene una dureza de grado 7 en escala de Mohs, de manera que puede rayar vidrio y algunos metales. Hay dos formas de cuarzo segun su estructra, el _bajo cuarzo_ tiene estructura trigonal y puede exitir hasta temperaturas de 573°C, mas alla de esta temperatura, se convierte en _alto cuarzo_ que tiene una estructura hexagonal. El cuarzo tiene propiedades piezoeléctricas cuando se aplica presión o tensión, ademas tiene propiedades piroeléctricas.

El otro mineral que estudiaremos hoy es la Halita o sal, que es un mineral sedimentario, el cual se puede formar por evaporación de agua salada. Esta se utiliza sobretodo en alimentación de animales domésticos y ganado, tambien para la fabricación de cloro, sosa y lejía, entre otros. También se usa como anticongelante en las carreteras de invierno y permite conservar alimentos cuando no hay refrigerador.


<h2 style="text-align:center;">¿Qué datos necesitamos para generar un difractograma?</h2>

Para esta tarea se propone estudiar tres minerales **Barita**, **Cuarzo** y **sal**, para este fin, se usará la base de datos de [AMCSD](http://rruff.geo.arizona.edu/AMS/amcsd.php), iniciamos buscando el mineral **Barita**, para esto, escribimos su nombre en ingles en la sección de **Mineral**. En este caso, **Barita**

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea1/1BusquedaBaseDeDatos.png" alt="drawing" width="600"/>
</p>

La busqueda da como resultado un total de 5 entradas, cada uno de ellos es el resultado de un trabajo de investigación diferente. Deseamos simular el diagrama de difracción de este mineral junto con el **cuarzo** y la **sal**, por lo que escogemos la primera entrada.

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea1/2ResultadoDeBusqueda.png" alt="drawing" width="400"/>
</p>

Para guardar la información en el computador, hacemos _click derecho sobre el nombre del mineral -> Guardar enlace como -> Teclear el nombre que queremos (en nuestro caso barita.amc) y luego seleccionar la carpeta en donde queremos guardarlo_. Al abrir el archivo **barita.amc** no aparece lo siguiente

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea1/3ResultadosGuardados.png" alt="drawing" width="300"/>
</p>

La información cristalográfica que hay que suministrar en PowderCell es:

1. **Parámetros de celda elemental** 8.884 5.458 7.153
2. **Grupo espacial de simetría:** Pnma (62) en la [Tabla de Grupos Espaciales](http://www.ehu.eus/imacris/PIE05/web/TablaGE.htm)
3. **Coordenadas (x, y, z) de los átomos**
> 1. Ba   .1846   .25 .1581
> 2. S    .4370   .75 .1914
> 3. O1   .5878   .75 .1062
> 4. O2   .3192   .75 .0515
> 5. O3   .4186 .9702 .3190
3. **Factores de ocupación** de los átomos en su posición:  el modelo estructural de la Barita que estamos utilizando no especifica factores de ocupación, por lo que se asume que su valor es de 1.0 (100%).

Este mismo proceso se realiza para el cuarzo y la sal. Los cuales tienen los siguientes resultados.

### Cuarzo
1. **Parámetros de celda elemental** 4.916 4.916 5.4054
2. **Grupo espacial de simetría:** P3_221 (154) en la [Tabla de Grupos Espaciales](http://www.ehu.eus/imacris/PIE05/web/TablaGE.htm)
3. **Coordenadas (x, y, z) de los átomos**
> 1. Si   .4697     0     0
> 2. O    .4135 .2669 .1191
3. **Factores de ocupación** de los átomos en su posición:  el modelo estructural de la Barita que estamos utilizando no especifica factores de ocupación, por lo que se asume que su valor es de 1.0 (100%).

### Sal

La busqueda es un poco diferente en este caso, ya que si escribimos "salt" en el cajon de "mineral" en [AMCSD](http://rruff.geo.arizona.edu/AMS/amcsd.php) aparecen resultados de minerales que no son la sal, por lo que se debe buscar en el cajon de "Chemistry Search" dando clik en este y escogiendo los elementos **Na** y **Cl** en la tabla periodica que aparece. Se excluyen los demas elementos en el boton **Exclude Others" debajo de la tabla periodica y luego en "Search Selected Elements". Aparecerá, entonces, lleno el cajon de "Chemistry Search" con _(Na,Cl) -_

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea1/4TablaPeriodicaSal.png" alt="drawing" width="600"/>
</p>

Al dar click en "Search, tendremos como resultado, 30 entradas con el nombre **Halite** que es sinonimo de "sal"o "sal de roca". Escogemos la primera entrada y los datos son los siguientes:

1. **Parámetros de celda elemental** 5.4533 5.4533 5.4533
2. **Grupo espacial de simetría:** Fm3m (225) en la [Tabla de Grupos Espaciales](http://www.ehu.eus/imacris/PIE05/web/TablaGE.htm)
3. **Coordenadas (x, y, z) de los átomos**
> 1. Na    0  0  0
> 2. Cl   .5 .5 .5
3. **Factores de ocupación** de los átomos en su posición:  el modelo estructural de la Barita que estamos utilizando no especifica factores de ocupación, por lo que se asume que su valor es de 1.0 (100%).

## ¿Cómo podemos generar el difractograma de rayos X?

### Barita
Una vez tengamos los datos guardados, debemos ejecutar el programa PwderCell para introducir los datos cristalográficos. (para instalar PowderCell y mas información visite [PowderCell](http://www.ehu.eus/imacris/PIE05/web/PowderCell.htm))

En la ventana principal, ejecutamos _File -> New_ y ponemos los datos requeridos de la Barita, posteriormente saldrá la **representación gráfica de la estructura**.

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea1/5BaritaDatosPowderCell.png" alt="drawing" width="400"/>
</p>

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea1/6BaritaEstructuraPowderCell.png" alt="drawing" width="400"/>
</p>

Si volviesemos a ver los datos _Structure -> Edit Initial Data_ podemos observar que PowderCell ha rellenado los demas espacios de la estructura.

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea1/7BaritaDatosCompletosPwderCell.png" alt="drawing" width="400"/>
</p>

Una vez generada la representación gráfica de la estructura cristalina, ya podemos **simular el difractograma de rayos x** de la Barita, pinchando en el ícono [11](http://www.ehu.eus/imacris/PIE05/web/PowderCell.htm). El resultado es el siguiente

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea1/8BaritaDifractograma.png" alt="drawing" width="700"/>
</p>

Podemos obtener información sobre las variables utilizadas en la simulación del experimento de difracción haciendo click sobre el ícono [12](http://www.ehu.eus/imacris/PIE05/web/PowderCell.htm) o en _Diffraction -> Experiment_ se abrirá una ventana en la que aparecen los siguientes campos.

1. *Tipo de radiación utilizada*
> 1. Fuente de radiación: X-ray
> 2. Longitud de onda de radiación: para rayos X (tubos de rayos X con anticátodo de Cu)
> 3. Radiación de rayos X monocromática o con doblete (Ka1/Ka2) y su relación de intensidades.
2. **Geometría del experimento**
3. **Intervalo angular** en 2θ que se debe simular
4. **Intensidad del fondo continuo** del difractograma

Es en esta ventada donde podemos estudiar cómo influye cada uno de estos parámetros en el difractograma, variando sus valores y repitiendo la simulación tantas veces como deseemos.

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea1/9VariablesDifractograma.png" alt="drawing" width="400"/>
</p>

En la misma ventana, seleccionando la pestaña HKL-list obtenemos los datos de los **maximos de difracción** presentes en el difractograma simulado:

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea1/10HKLlist.png" alt="drawing" width="400"/>
</p>

1. **Índices de Miller** (HKL).
2. **Ángulo de Bragg** medido en grados (2/deg). Corresponde al eje horizontal del difractograma.
3. **Espaciado reticular** medido en Å (d/Å): calculado mediante la Ley de Bragg.
4. **Intensidad relativa** (I/rel): calculada en % con respecto al máximo más intenso del difractograma.
5. **Módulo del Factor de estructura** (|F(hkl)|) asociado al máximo de difracción de índices de Miller (hkl).
6. **Multiplicidad** del máximo (MU): calculado considerando el número de familias de planos reticulares que poséen el mismo espaciado reticular y que contribuyen a la intensidad de ese máximo.
7.**Anchura a media altura** (FWHM) de cada máximo de difracción.

El mismo proceso aplica para el Cuarzo y la sal

### Cuarzo 

Los datos ingresados y completados por PowderCell son:

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea1/11CuarzoDatosPowderCell.png" alt="drawing" width="400"/>
</p>

La estructura que representa este mineral es:

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea1/12CuarzoEstructuraPowderCell.png" alt="drawing" width="400"/>
</p>

Su difractograma es:

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea1/13CuarzoDifractograma.png" alt="drawing" width="700"/>
</p>

Podemos obtener información sobre las variables utilizadas en la simulación del experimento de difracción haciendo click sobre el ícono [12](http://www.ehu.eus/imacris/PIE05/web/PowderCell.htm) o en _Diffraction -> Experiment_ se abrirá una ventana en la que aparecen los siguientes campos.

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea1/14CuarzoVariablesDifractograma.png" alt="drawing" width="400"/>
</p>

En la misma ventana, seleccionando la pestaña HKL-list obtenemos los datos de los **maximos de difracción** presentes en el difractograma simulado:

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea1/15CuarzoHKL-list.png" alt="drawing" width="400"/>
</p>

### Sal

Los datos ingresados y completados por PowderCell son:

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea1/16SalDatosPowderCell.png" alt="drawing" width="400"/>
</p>

La estructura que representa este mineral es:

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea1/17SalEstructuraPowderCell.png" alt="drawing" width="400"/>
</p>

Su difractograma es:

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea1/18SalDifractograma.png" alt="drawing" width="700"/>
</p>

Podemos obtener información sobre las variables utilizadas en la simulación del experimento de difracción haciendo click sobre el ícono [12](http://www.ehu.eus/imacris/PIE05/web/PowderCell.htm) o en _Diffraction -> Experiment_ se abrirá una ventana en la que aparecen los siguientes campos.

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea1/19SalVariablesDifractograma.png" alt="drawing" width="400"/>
</p>

En la misma ventana, seleccionando la pestaña HKL-list obtenemos los datos de los **maximos de difracción** presentes en el difractograma simulado:

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea1/20SalHKL-list.png" alt="drawing" width="400"/>
</p>

## ¿Qué se pudo observar?

Si abrimos los archivos de los tres minerales al mismo tiempo [barita](https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Archivos/Tarea%201/BARITA.cel), [cuarzo](https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Archivos/Tarea%201/CUARZO.cel) y [sal](https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Archivos/Tarea%201/SAL.cel) , podemos comparar directamente los difractogramas, obteniendo lo siguiente:

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea1/21Comparacion.png" alt="drawing" width="700"/>
</p>

En el difractograma de comparación podemos observar que hay muchos menos picos de intensidad en el mineral de la sal, mientras que hay mayor cantidad en la barita, probablemente por el grupo estructural complejo que tiene la barita. Se observa, además, que los picos mas altos corresponden a la barita, mientras que los picos más bajos se encuentran en el cuarzo. 