# Tarea 6
¿Que difractograma de rayos X posee el mineral ankerita? ¿Que relación presenta este mineral con la calcita?

# Desarrollo

Para poder comenzar con este ejercicio, buscamos la información de la Ankerita en internet, como en las anteriores tareas.

## Ankerita
La ankerita es un mineral del grupo de los carbonatos. Se reconoció por primera vez como una especie distinta por W. von Haidinger en 1825, y fue nombrado en honor del mineralogista austríaco Matthias Joseph Anker (1771-1843) de Estiria.1​

Su fórmula ideal es Ca(Fe++)(CO3)2, pero este término puro no se ha encontrado en la naturaleza, y tampoco se ha sintetizado hasta el momento2. La fórmula real sería Ca(Fe++,Mg,Mn)(CO3)2. Las ankeritas con más del 70% del término ideal son inestables frente a la solución sólida calcita + siderita, y generalmente los ejemplares naturales contienen más del 25 % Mg del total Mg + Fe. Cuando el Mg supera el 50% de la suma Mg + Fe ya no se trata propiamente de ankerita, sino de dolomita ferrosa2​. Esto hace que el rango composicional del mineral entendido en sentido estricto sea bastante estrecho.

Su génesis es hidrotermal y metasomática; y suele aparecer junto a dolomita, siderita y cuarzo. Los minerales extraídos de algunos yacimientos concretos son luminiscentes y la luz que emiten es de color naranja.

Se explota como mena de hierro, aunque es de escasa riqueza. Los yacimientos de este mineral (entendido en sentido amplio, incluyendo la dolomita ferrosa) son abundantes, y se pueden encontrar en Freiberg (Alemania), Austria, Rumania, antigua Checoslovaquia, Italia y Suiza.

* **Fórmula química**: Ca(Fe2+,Mg,Mn)(CO3)2
* **Sistema cristalino**: Trigonal romboédrica
* **Color**: Pardo, pardo amarillento a negruzco.
* **Grupo espacial**: R3

Se disuelve con efervescencia en todos los ácidos.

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
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea6/busquedaankerita.png" alt="drawing" width="800"/>
</p>
Fig.3: Resultado encontrado y utilizado de la Ankerita.

Una vez encontrados los minerales que requerimos, debemos ejecutar el programa PowderCell para introducir los datos cristalográficos (para instalar PowderCell y mas información visite [PowderCell](http://www.ehu.eus/imacris/PIE05/web/PowderCell.htm)). Después de abrir PowderCell nos ubicamos en la ventana principal, y ejecutamos File -> New, allí se abrirá una nueva ventana que nos pide ingresar los datos cristalográficos (Fig.4) de los minerales en cuestión, así pues, colocamos los datos requeridos, posteriormente saldrá la representación gráfica de la estructura. 
<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea6/ankeritadatos.png" alt="drawing" width="800"/>
</p>
Fig.4: Datos cristalográficos requeridos para la Ankerita.

De esta manera, obtenemos la estructura cristalina de la ankerita. Cabe aclarar que el código requerido para la casilla _**Space-Group**_ lo tomamos de la [tabla de grupos espaciales](http://www.ehu.eus/imacris/PIE05/web/TablaGE.htm) y es el más cercano posible al grupo espacial, en este caso es 146.

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea6/ankeritaestruct.png" alt="drawing" width="800"/>
</p>
Fig.5: Estructura cristalina de la Ankerita.

## difractograma de rayos X de la Ankerita 

Ahora, nos enfocamos a visualizar el diagrama de difracción de este mineral. Para esto ejecutamos Diffraction -> Diffraction ON

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea6/ankeritadiagra.png" alt="drawing" width="800"/>
</p>
Fig.6: Difractograma de la Ankerita debida haz de rayos X con longitud de onda de un anticátodo de Cu.

Los respectivos ángulos e índices de Miller de los picos de difracción los encontramos al ejecutar Diffraction -> HKL - list. En seguida obtendremos la siguiente ventana:

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea6/ankeritaindices.png" alt="drawing" width="800"/>
</p>
Fig.7: Ángulos de difracción e índices de Miller para la Cerusita debida haz de rayos X con longitud de onda de un anticátodo de Cu.

## Difractograma de rayos X de la Calcita
Ahora hacemos el mismo procedimiento para la calcita, con lo cual obtenemos los siguientes datos:

## Calcita
La calcita es un mineral formado por carbonato cálcico (CaCO3), de la clase 05 de la clasificación de Strunz, los llamados minerales carbonatos y nitratos. A veces, se usa como sinónimo caliza, aunque es incorrecto pues esta última es una roca, no un mineral. Su nombre viene del latín calx, que significa cal viva. Es el mineral más estable que existe de carbonato de calcio, frente a los otros dos polimorfos con la misma fórmula química aunque distinta estructura cristalina: el aragonito y la vaterita, más inestables y solubles.

La calcita es muy común y tiene una amplia distribución por todo el planeta, se calcula que aproximadamente el 4 % en peso de la corteza terrestre es de calcita.

Presenta una variedad enorme de formas y colores. Se caracteriza por su relativamente baja dureza (3 en la escala de Mohs) y por su elevada reactividad incluso con ácidos débiles, tales como el vinagre, además de la mencionada prominente división en muchas variedades —se han descrito cientos— según las impurezas de iones metálicos que puede llevar.

* **Fórmula química**: CaCO3
* **Sistema cristalino**: Hexagonal romboédrico
* **Color**: Incoloro (con irisaciones en los planos de exfoliación).
* **Grupo espacial**: R3c

Muy explotado en canteras de las que se extrae en gran cantidad para una amplia variedad de usos, desde utilización para fabricar cementos y morteros, tal como piedras de construcción de caliza y mármol, rocalla y grava también para la construcción, abonos agrícolas para tierras demasiado ácidas, o incluso la calcita transparente para la industria óptica como prismas polarizadores de microscopios. La caliza fundida se usa también en la industria metalúrgica del acero y en la fabricación de vidrio.

Una vez encontrada esta información pasamos a buscarla en la base de datos y a procesar los datos en nuestro PowderCell.

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea6/calcitadatos.png" alt="drawing" width="800"/>
</p>
Fig.8: Datos utilizados de la calcita.
<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea6/calsitaestruct.png" alt="drawing" width="800"/>
</p>
Fig.9: Estructura cristalina de la calcita.
<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea6/calcitadiagra.png" alt="drawing" width="800"/>
</p>
Fig.10: Datos utilizados de la calcita.
<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea6/calcitaindices.png" alt="drawing" width="800"/>
</p>
Fig.11: Estructura cristalina de la calcita.

## Relación entre la Ankerita y la Calcita

A simple vista, podemos notar que ambos minerales son isomorfos con el mismo factor de multiplicidad (6) y tienen en su molécula el CO. 