- [Importar Datos](#import-data)
  * [Duplicados y Actualización de datos](#duplicates-and-updates)
    + [Ejemplo de detección de duplicados (para eventos)](#duplicate-detection-example--for-events-)

# Importar Datos

En la sección de “Importar datos” es donde se lee el archivo de plantilla de Excel con datos los inserta en el modelo de datos correspondiente de la instancia de DHIS2.

![import/Untitled.png](import/Untitled.png)

Bulk Load de estar [configurado para permitirle seleccionar la unidad organizativa al importar](Bulk-Load-Configuration-es-es). En este caso, aparece el menú de selección de Unidad Organizativa y le permite elegir una única unidad organizativa a la que se asignarán todos los datos.

![import/Untitled%201.png](import/Untitled%201.png)

## Duplicados y Actualización de datos

Dependiendo de la información disponible en la columna "ID de evento", los datos se interpretarán de diferentes maneras.

![import/Untitled%202.png](import/Untitled%202.png)

- **Event id está vacío:** Bulk Load tratará la fila como un evento nuevo. En este caso, sin embargo, el algoritmo de detección de duplicados actuará (ver más abajo).
- **Event ID no está vacío**: Bulk Load considerará que queremos actualizar un evento existente con el mismo "ID de evento".

### Ejemplo de detección de duplicados (para eventos)

Puede configurar la función de detección de duplicados en la sección de configuración. Antes de importar los datos, Bulk Load revisará cada elemento para deducir si ya existen en el sistema. Si se encuentran elementos duplicados, el usuario puede decidir si importar solo registros nuevos, todos los registros o cancelar el proceso.

![import/Untitled%203.png](import/Untitled%203.png)