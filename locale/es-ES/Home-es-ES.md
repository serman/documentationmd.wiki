- [Introducción](#intro)
- [Sobre Bulk Load](#about-bulk-load)
- [Interfaz](#interface)
- [Casos de uso](#use-cases)

# Introducción

# Sobre de Bulk Load

Bulk Load es una aplicación DHIS2 para la interconexión de archivos DHIS2 y Excel. Esto se realiza en dos pasos:

1. Generación de Plantillas: archivos de Excel creados para un conjunto de datos o programa en particular listos para ser llenados con datos.
2. Importación de datos de esas plantillas.

Varias innovaciones hacen Bulk Load sea una solución atractiva:

- Generación automática de archivos de Excel: No requiere mapeo manual entre los datos de DHIS y las columnas del archivo de Excel.
- **Validación**: Las celdas del archivo Excel resultante incluyen validaciones según el tipo de datos: números, conjuntos de opciones, cadenas, fechas, etc.
- Temas: puede personalizar el color y la apariencia del Excel resultante, incluido un encabezado personalizado.
- **Avanzado**: Si necesita plantillas personalizadas, puede crearlas con un mínimo esfuerzo para su desarrollo.

# Interfaz

La interfaz de Bulk Load ofrece cuatro secciones principales:

- **Download template** crea un archivo de Excel con los campos para un programa/conjunto de datos
- **Import** **data** carga los datos de un archivo de Excel
- **Themes** diseña una apariencia visual personalizada para el archivo de Excel
- **Settings** configura y define las opciones de plantilla de Bulk Load disponibles.

![intro/Untitled.png](intro/Untitled.png)

# Casos de uso

Hay una serie de situaciones en las que es posible que necesite utilizar Bulk Load:

- En caso de que los encargados de registrar eventos o introducir la información para los datasets no están familiarizados con DHIS2, pero están familiarizados con las hojas de cálculo de Excel.
- En caso de que no exista una forma fácil de acceder a la instancia DHIS2, como cuando hay falta de infraestructura o de conectividad. En este caso, las hojas de cálculo ofrecen una solución estándar casi tan eficiente como ingresar los datos directamente en DHIS2.
- Cuando desea que un solo formulario sea usado para introducir datos para varias unidades organizativas a la vez.
- Cuando no desea proporcionar acceso a los datos existentes en la instancia DHIS2 por razones de seguridad o privacidad, pero necesita introducir los datos recopilados por un usuario.