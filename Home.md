# App para toma de lecturas (Data Collector)


## Funcionalidad y alcance: 
Es una aplicacion que se utiliza para tomar la lectura de consumo de agua mes a mes de los usuarios de la Cooperativa de Agua de Roldán. En dicha aplicacion, se importara el listado de usuarios provenientes del sistema global de la cooperativa, con sus datos necesarios y su ultima medicion ordenados por ruta, la cual corresponde a las calles y sus alturas. El lector ingresara los datos de la medicion seleccionando previamente la rua que trabajara. Una vez terminado el proceso, la aplicacion debe ser capaz de exportar los datos recopilados a una pc en un formato a definir para poder ser importados al sistema global.

## Comentarios extras: 
El sistema contemplará algunas funciones extras como el aviso de medidores en mal estado o ilegibles. A medida que el proyecto avence surgiran inquietudes que iremos planteando al profesor para su posterior aprobacion.

## Visiones:
-	Cada casa posee un medidor estilo reloj que mide la cantidad utilizada, mes a mes va incrementando.
-	Cada mes, un lector revisa el medidor y registra el valor en el que este está (nro entero)
-	El lector elige en qué etapa del mes va a pasar, y al mes siguiente pasa en la misma etapa (para hacer coincidir un mes justo)
-	La app tiene dos opciones:
o	Exportar directamente el valor calculado de consumo del mes (ya se tiene el valor del mes pasado al importar la tabla, por lo tanto con el nuevo valor se lo calcula).
o	 Exportar el valor del medidor en mes actual (no calcula el consumo, se lo deja al sistema global).
-	Las rutas de medición son las calles a transitar.
-	Cada ruta se identifica con un número entero. Ej: 12 – San Martin. La calle San Martin es la ruta de medición 12.
-	En los barrios abiertos las rutas de medición corresponden a las manzanas, osea, cada manzana tiene una ruta de medición.
-	Un lector en un día puede tomar varias rutas (calles).
-	El lector selecciona una ruta (calle) y el criterio de ordenamiento (calle, altura, lote, manzana, barrio o sector), la app muestra las casas (medidores) acomodados por altura y hace la lectura completa de toda la calle. Cuando termina la ruta, recién puede seleccionar otra ruta (NO NECESARIAMENTE DEBE TERMINARLA PARA CAMBIAR DE RUTA).
-	El lector una vez finalizadas todas sus rutas, se dirige a la cooperativa en donde exporta los datos al sistema global.
-	La app debe ser capaz de importar desde el sistema global los usuarios correspondientes a cada ruta y luego ordenarlos en diferentes criterios (Calle, altura, lote, manzana, barrio o sector).
-	El lector elegirá el criterio de ordenamiento y comenzara con la carga de datos.
-	Una vez terminado, la app debe exportar a la pc el listado de lecturas tomadas para ser importadas al sistema global.
