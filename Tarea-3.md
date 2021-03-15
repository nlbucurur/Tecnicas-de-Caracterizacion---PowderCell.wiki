## ¿Qué datos necesitamos para generar difractogramas?

Esta tarea propone generar diagramas de difracción de rayos X simulados de los minerales **Andalucita**, **Sillimanita** y **Cianita**, comparar sus difractogramas y ver la relación entre sus fases. Por lo que, lo que primero debemos hacer, es buscar en las bases de datos [AMCSD](http://rruff.geo.arizona.edu/AMS/amcsd.php)

En la base de datos, el resultado de la busqueda de Andalucita arroja lo siguiente

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea3/01.AndalucitaBusqueda.png" alt="drawing" width="600"/>
</p>

Para la Sillimanita

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea3/02SillimanitaBusqueda.png" alt="drawing" width="600"/>
</p>

Para la Cianita

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea3/03CianitaBusqeda.png" alt="drawing" width="600"/>
</p>

Como poner los datos a mano en PowderCell toma tanto tiempo, una forma alternativa de usar los datos para graficar es crear un archivo de texto que pueda ser leido por PowderCell (.cel) y poner en él, los siguientes datos.

1. línea 1: **CELL** seguido de seis numérico reales correspondientes a los parámetros de celda a, b, c, alfa, beta, gamma.
2. línea 2 y sucesivas: Cada línea se dedica a la información de cada átomo de la unidad asimétrica. Se debe suministrar:'
> 1. Nombre del átomo (una etiqueta para identificarlo).
> 2. Especie atómica (código de la tabla periódica).
> 3. Tres números reales correspondientes a las coordenadas x, y, z del átomo.
> 4. Un número entero correspondiente al factor de ocupación del átomo (generalmente 1.0)
> 5. Un número entero correspondiente al factor de temperatura del átomo (generalmente 0.0).
3. línea final: RGNR seguido del número del grupo espacial en el cristaliza el mineral

Los tres archivos de entrada al programa PowderCell generados de esta manera se presentan a continuación:

Para la andalucita, [_andalucita.cel_](https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Archivos/Tarea%203/andalucita.cel)  
<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea3/04AndalucitaArchivoCel.png" alt="drawing" width="400"/>
</p>

Para la Sillimanita, [_sillimanita.cel_](https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Archivos/Tarea%203/sillimanita.cel) 

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea3/05SillimanitaArchivoCel.png" alt="drawing" width="400"/>
</p>

Para la cianita, [_cianita.cel_](https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Archivos/Tarea%203/cianita.cel) 

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea3/06CianitaArchivoCel.png" alt="drawing" width="400"/>
</p>

Al abrir los archivos en powdercell _file -> load [andalucita.cel](https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Archivos/Tarea%203/andalucita.cel), [sillimanita.cel](https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Archivos/Tarea%203/sillimanita.cel) y [cianita.cel](https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Archivos/Tarea%203/cianita.cel)_, tenemos las siguientes estructuras

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea3/07Estructuras.png" alt="drawing" width="700"/>
</p>

La simulación del difractograma de comparación entre las fases de los minerales arrojada por PowderCell es la siguiente.

<p align="center">
<img src="https://github.com/nlbucurur/Tecnicas-de-Caracterizacion---PowderCell/blob/main/Graficas/Tarea3/08Difractograma.png" alt="drawing" width="700"/>
</p>

## ¿Qué podemos observar?

La composición quimica de los tres minerales es similiar, todos tienen Aliminio (Al), Silicio (Si) y Oxigeno (O), juntas forman los tres silicatos de aluminio polimorfícos