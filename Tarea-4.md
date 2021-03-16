# Tarea 4

Genera dos difractogramas de rayos X del mineral cerusita utilizando dos longitudes de onda distintas:

* La de un anticátodo de cobre
* La de un anticátodo de molibdeno

Analiza las similitudes y las diferencias existentes entre ellos.

# Desarrollo

Para poder desarrollar este punto, lo primero que debemos hacer es buscar la información pertinente de la Cerusita. Esto lo hacemos de la misma manera que en la **Tarea 2**.

## **Cerusita**:

La cerusita (conocida como sinónimo del carbonato de plomo o mena blanca de plomo) es un mineral del grupo V según la clasificación de Strunz, consistente en carbonato de plomo (PbCO3), y constituye una de las menas más importantes del elemento plomo. El nombre procede etimológicamente del latín cerussa ("plomo blanco"). El mineral nativo cerusita fue mencionado el naturalista suizo por Conrad von Gesner en 1565, y en 1832 por F.S. Beudant aplicado el nombre cruse al mineral, mientras que la actual forma, cerusita se debe a W. Haidinger en 1845

* **Fórmula química** : Pb CO_3
* **Sistema cristalino**: Ortorrómbico
* **Color**:Incoloro o blanco crema. Ciertas impurezas le dan diversas tonalidades
* **Grupo espacial**: Pmcn

Se emplea como ingrediente principal del "blanco de plomo", sobre todo en las pintura de plomo (hoy en día retiradas del mercado debido a su toxicidad).

Una vez encontramos esta información, pasamos a buscar los minerales en la base de datos [AMCSD](http://rruff.geo.arizona.edu/AMS/amcsd.php). Para eso utilizamos, en su buscador (Fig.1), la opción **Chemistry Search** que nos remitirá a una nueva ventana con una tabla periódica (Fig.2) en la cual seleccionaremos los átomos que componen nuestro mineral de interés (Cerusita en nuestro caso) y lo buscaremos, no sin antes excluir los demás elementos de la tabla periódica.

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
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea4/busquedacerusita.png" alt="drawing" width="800"/>
</p>
Fig.3: Resultado encontrado y utilizado de la Cerusita.

Una vez encontrados los minerales que requerimos, debemos ejecutar el programa PowderCell para introducir los datos cristalográficos (para instalar PowderCell y mas información visite [PowderCell](http://www.ehu.eus/imacris/PIE05/web/PowderCell.htm)). Después de abrir PowderCell nos ubicamos en la ventana principal, y ejecutamos File -> New, allí se abrirá una nueva ventana que nos pide ingresar los datos cristalográficos (Fig.4) de los minerales en cuestión, así pues, colocamos los datos requeridos, posteriormente saldrá la representación gráfica de la estructura. 
<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea4/cerusitadatos.png" alt="drawing" width="800"/>
</p>
Fig.4: Datos cristalográficos requeridos para la Cerusita.

De esta manera, obtenemos la estructura cristalina de la cerusita. Cabe aclarar que el código requerido para la casilla _**Space-Group**_ lo tomamos de la [tabla de grupos espaciales](http://www.ehu.eus/imacris/PIE05/web/TablaGE.htm) y es el más cercano posible al grupo espacial, en este caso es 26.

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea4/estructucerusita.png" alt="drawing" width="800"/>
</p>
Fig.5: Estructura cristalina de la Cerusita.

## difractograma de rayos X de la Cerusita con un anticátodo de Cobre 

Ahora, nos enfocamos a visualizar el diagrama de difracción de este mineral debida a un haz de rayos X con longitud de onda dada por un anticátodo de Cu. Para esto ejecutamos Diffraction -> Diffraction ON, y después ejecutamos Diffraction -> Experiment, enseguida nos aparece la siguiente ventana:

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea4/cerusitaCu.png" alt="drawing" width="800"/>
</p>
Fig.6: Difractograma de la Cerusita debida haz de rayos X con longitud de onda de un anticátodo de Cu.

Como observamos en la Fig.6, el difractograma mostrado es, por defecto, debido a un anticátodo de cobre. Para poder analizarlo es necesario conocer los ángulos e índices de Miller de los picos de difracción, por lo cual, ejecutamos  Diffraction -> HKL - list. En seguida obtendremos la siguiente ventana:

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea4/cerusitaCuindices.png" alt="drawing" width="800"/>
</p>
Fig.7: Ángulos de difracción e índices de Miller para la Cerusita debida haz de rayos X con longitud de onda de un anticátodo de Cu.

## difractograma de rayos X de la Cerusita con un anticátodo de Molibdeno

Puesto que nuestro interés se centra en los cambios en el diagrama de difracción debido a un haz de rayos X con diferentes longitudes de onda, estudiaremos el caso de una longitud de onda debida a un anticátodo de Molibdeno. Para esto ejecutamos Diffraction -> Experiment y cambiamos la opción de Cu, en el recuadro de _radiation_, por Mo. Veremos cómo cambia el patrón de difracción de la Cerusita, la imágen se muestra a continuación:

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea4/cerusitaMo.png" alt="drawing" width="800"/>
</p>
Fig.8: Difractograma de la Cerusita debida haz de rayos X con longitud de onda de un anticátodo de Mo.

Para poder analizarlo es necesario conocer los ángulos e índices de Miller de los picos de difracción, por lo cual, ejecutamos  Diffraction -> HKL - list. En seguida obtendremos la siguiente ventana:

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea4/cerusitaMoindices.png" alt="drawing" width="800"/>
</p>
Fig.9: Ángulos de difracción e índices de Miller para la Cerusita debida haz de rayos X con longitud de onda de un anticátodo de Mo.

## Similitudes y diferencias

Es notorio a simple vista, que el pico máximo de difracción para la cerusita está entre los 21 y los 26 grados (teniendo en cuenta que este ángulo es el ángulo de Bragg), además hay una tendencia hacia la izquierda del posicionamiento de los picos de difracción en ambos casos. Sin embargo, la densidad de máximos de difracción es mucho mayor en el caso de la longitud de onda del Molibdeno que en el caso del Cobre, por otra parte, los índices de Miller en cada máximo es diferente: (0,2,1) en el caso del Cu, y (2,1,2) en el caso del Mo. En este último caso, hay un segundo máximo cuya intensidad es del 99.40% cuyos índices de refracción son (2,3,1).