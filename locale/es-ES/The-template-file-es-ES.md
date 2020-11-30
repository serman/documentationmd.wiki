- [El template o archivo de plantilla (template)](#el-template-o-archivo-de-plantilla--template-)
  * [Columnas Comunes para Eventos](#columnas-comunes-para-eventos)
  * [Columnas Comunes para Conjuntos de Datos](#columnas-comunes-para-conjuntos-de-datos)
  * [Columnas de Modelos de Datos](#columnas-de-modelos-de-datos)

# El template o archivo de plantilla (template)

El template o plantilla es un archivo de Excel que contiene la información de mapeo para correlacionar las columnas en la hoja de cálculo con los metadatos en el sistema DHIS2.

El archivo tiene muchas páginas; sin embargo, solo se debe editar la página de “Data Entry”. Las otras páginas contienen información interna de Bulk Load.

![thetemplatefile/Untitled.png](thetemplatefile/Untitled.png)

La página “Data Entry" contiene columnas que no dependen del modelo de datos o de las columnas que representan el modelo de datos.

![thetemplatefile/Untitled%201.png](thetemplatefile/Untitled%201.png)

## Columnas Comunes para Eventos

- **Organisation unit**: Seleccione una de las Unidades Organizativas existentes o introduzca una nueva. Excel mostrará un error si agrega una nueva.
- **Latitude-Longitude**: Útil para agregar información adicional sobre la Unidad Organizativa, especialmente cuando no está en el sistema.
- **Reporting institution:** Complete si los datos provienen de una institución.
- **Event ID:** Por lo general, este campo está vacío: DHIS2 asignará el ID de evento al evento durante la importación. Si la plantilla se rellena previamente con datos, todos estos datos vienen con un ID de Evento.
- **Biossay date:** Fecha del evento.

## Columnas Comunes para Conjuntos de Datos

- **Organisation unit**
- **Period**
- **CO_RA_Data_Sources**

![thetemplatefile/Untitled%202.png](thetemplatefile/Untitled%202.png)

## Columnas de Modelos de Datos

El resto de las columnas son particulares de cada modelo de datos, y los campos que representan “option sets" contienen menús desplegables para seleccionar elementos.
***
<img align="left" width="32" height="32" src="icons/warning.png">

*La validación para un *dropdown* no es obligatoria en Excel. Es decir,  puede escribir una opción que no esté disponible en la lista desplegable. La celda mostrará un error y podrá guardar el archivo; sin embargo, producirá un error al importar los datos a DHIS2.*

***

![thetemplatefile/Untitled%203.png](thetemplatefile/Untitled%203.png)