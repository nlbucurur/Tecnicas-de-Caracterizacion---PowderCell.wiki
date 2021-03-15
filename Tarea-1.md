<h2 style="text-align:center;">¿Qué datos necesitamos para generar un difractograma?</h2>

Para esta tarea se propone estudiar tres minerales **Barita**, **Cuarzo** y **sal**, para este fin, se usará la base de datos de [AMCSD](http://rruff.geo.arizona.edu/AMS/amcsd.php), iniciamos buscando el mineral **Barita**, para esto, escribimos su nombre en ingles en la sección de **Mineral**.

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea1/1BusquedaBaseDeDatos.png" alt="drawing" width="600"/>
</p>

La busqueda da como resultado un total de 5 entradas, cada uno de ellos es el resultado de un trabajo de investigación diferente. Deseamos simular el diagrama de difracción de este mineral junto con el **cuarzo** y la **sal**, por lo que escogemos la primera entrada.

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea1/2ResultadoDeBusqueda.png" alt="drawing" width="400"/>
</p>

Para guardar la información en el computador, hacemos _click derecho sobre el nombre del mineral -> Guardar enlace como -> Teclear el nombre que queremos (en nuestro caso barita.amc) y luego seleccionar la carpeta en donde queremos guardarlo_. Al abrir el archivo **barita.amc** no aparece lo siguiente

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea1/3ResultadosGuardados.png" alt="drawing" width="500"/>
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

### Para el cuarzo
1. **Parámetros de celda elemental** 4.916 4.916 5.4054
2. **Grupo espacial de simetría:** P3_221 (154) en la [Tabla de Grupos Espaciales](http://www.ehu.eus/imacris/PIE05/web/TablaGE.htm)
3. **Coordenadas (x, y, z) de los átomos**
> 1. Si   .4697     0     0
> 2. O    .4135 .2669 .1191
3. **Factores de ocupación** de los átomos en su posición:  el modelo estructural de la Barita que estamos utilizando no especifica factores de ocupación, por lo que se asume que su valor es de 1.0 (100%).

### Para la sal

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
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea1/8BaritaDifractograma.png" alt="drawing" width="800"/>
</p>