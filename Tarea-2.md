#  Diagramas de difracción de rayos X de la fayalita y la forsterita

Esta tarea propone generar diagramas de difracción de rayos X simulados de los minerales **fayalita** y **forsterita**, y nos pregunta acerca de las diferencias existentes entre sus difractogramas además de la relación entres sus fases. Motivo por el cual, lo primero que haremos es buscar información acerca de la fayalita y la forsterita en internet.

## **Fayalita** [1](https://www2.uned.es/cristamine/fichas/fayalita.htm):
La fayalita es un mineral de la clase de los nesosilicatos, y dentro de esta pertenece al llamado grupo del olivino. Fue descubierta en 1840 en rocas volcánicas en la isla de Faial, en el archipiélago de las Azores (Portugal), de donde toma su nombre. Un sinónimo en desuso es crisolita-férrica. 

* **Fórmula química**: $$Fe_2 Si O_4$$
* **Sistema cristalino**: Ortorrómbico
* **Color**: Amarillo-verdoso, amarillo (en capa fina) o marrón.
* **Grupo espacial**: Pbnm

Suele utilizarse como arena refractaria en fundición.

## **Forsterita** [2](https://www2.uned.es/cristamine/fichas/forsterita.htm):
La forsterita es un mineral de la clase de los nesosilicatos, y dentro de esta pertenece al llamado grupo del olivino. Fue descubierta en 1824 cerca del monte Vesubio en la región de la Campania (Italia), existiendo controversia acerca de en honor de quién se le puso nombre, según unos autores fue por Adolarius J. Forster, inglés recolector de minerales en el siglo XVIII, mientras que según otros por Johann Forster, naturalista alemán. Sinónimos poco usados son: boltonita, peridoto blanco u olivino blanco. 

* **Fórmula química**: $$Mg_2 Si O_4$$
* **Sistema cristalino**: Ortorrómbico
* **Color**: Verde amarillo claro a verde oliva.
* **Grupo espacial**: Pbnm

Suele utilizarse como arena refractaria en fundición.

Una vez encontramos esta información, pasamos a buscar los minerales en la base de datos [AMCSD](http://rruff.geo.arizona.edu/AMS/amcsd.php). Para eso utilizamos, en su buscador (Fig.1), la opción **Chemistry Search** que nos remitirá a una nueva ventana con una tabla periódica (Fig.2) en la cual seleccionaremos los átomos que componen nuestro mineral de interés (Fayalita y Forsteria en nuestro caso) y lo buscaremos, no sin antes excluir los demás elementos de la tabla periódica.

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea2/buscador.png" alt="drawing" width="800"/>
</p>
Fig.1: Buscador de minerales en AMCSD.

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea2/tablaperiodica.png" alt="drawing" width="800"/>
</p>
Fig.2: Ventana emergente con la tabla periódica para buscar el mineral de interés.

Los resultados de la búsqueda que utilizaremos son los mostrados a continuación:

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea2/busquedacerusita.png" alt="drawing" width="800"/>
</p>
Fig.3: Resultado encontrado y utilizado de la Fayalita

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea2/busquedaforste.png" alt="drawing" width="800"/>
</p>
Fig.4: Resultado encontrado y utilizado de la Forsterita.


Una vez encontrados los minerales que requerimos, debemos ejecutar el programa PowderCell para introducir los datos cristalográficos (para instalar PowderCell y mas información visite [PowderCell](http://www.ehu.eus/imacris/PIE05/web/PowderCell.htm)). Después de abrir PowderCell nos ubicamos en la ventana principal, y ejecutamos File -> New, allí se abrirá una nueva ventana que nos pide ingresar los datos cristalográficos (Fig.5 y Fig.6) de los minerales en cuestión, así pues, colocamos los datos requeridos, posteriormente saldrá la representación gráfica de la estructura. 
<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea2/fayalita2.png" alt="drawing" width="800"/>
</p>
Fig.5: Datos cristalográficos requeridos para la Fayalita.
<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea2/forsterita2.png" alt="drawing" width="800"/>
</p>
Fig.6: Datos cristalográficos requeridos para la Forsterita.

Cabe aclarar que el código requerido para la casilla _**Space-Group**_ lo tomamos de la [tabla de grupos espaciales](http://www.ehu.eus/imacris/PIE05/web/TablaGE.htm) y nos ayudamos del [Ejemplo A](http://www.ehu.eus/imacris/PIE05/web/ejemplos/ejemA.htm) para saber cuál código es el más acertado.

Ahora, si realizamos este procedimiento dos veces (una vez por cada mineral) y ejecutamos Windows -> Tile, obtendremos en la pantalla las imágenes de cada estructura, una al lado de la otra.
<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea2/fayalitayforsterita.png" alt="drawing" width="800"/>
</p>
Fig.7: Estructura cristalina de la Forsterita (izquierda) y de la Fayalita (derecha).

Como lo podemos notar, ambos minerales tienen la misma estructura cristalina, es decir, son isomorfas. Esto se debe a que la posición de los átomos es similar, sin embargo, el radio ionico de los átomos Fe y Mg difieren.

## ¿Qué diferencias existen entre sus difractogramas?
Una vez hacemos esta observación nos remitimos a ver qué consecuencia profiere esta diferencia de radios ionicos. Para esto, visualizamos los respectivos difractogramas, por lo cual, ejecutamos Diffraction -> Diffraction ON, enseguida nos aparece la siguiente ventana:

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea2/fyfdiag.png" alt="drawing"/>
</p>
Fig.8: Difractograma de la Forsterita (azul) y de la Fayalita (rojo).


Aquí notamos que sus picos de difracción difieren en la posición y a demás, pese a ser estructuras isomorfas, también difieren en los índices de Miller de su respectivo pico más alto.

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea2/fayalitaindices.png" alt="drawing"/>
</p>
Fig.9: Índices de miller para el pico más alto de difracción de la fayalita.

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea2/forsteritaindices (2).png" alt="drawing"/>
</p>
Fig.10: Índices de miller para el pico más alto de difracción de la forsterita.


Para ver los índices de miller de cada pico ejecutamos Diffraction -> HKL - list. Para tomar un punto de referencia, buscamos en la columna de intensidad relativa, I/rel, la casilla que contenga el número 100; para cada mineral. Nos daremos cuenta que los índices de miller son diferentes.


