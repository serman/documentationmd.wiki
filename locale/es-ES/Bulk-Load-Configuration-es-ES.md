- [Configuración de Bulk Load](#configuraci-n-de-bulk-load)
- [Modelo de Datos](#modelo-de-datos)
- [Visibilidad de la Unidad Organizativa](#visibilidad-de-la-unidad-organizativa)
  * [Seleccionar las Unidades Organizativas (Organisation units) en la Generación de Plantillas](#seleccionar-las-unidades-organizativas--organisation-units--en-la-generaci-n-de-plantillas)
  * [Seleccionar Unidades Organizativas en la Importación de Plantillas](#seleccionar-unidades-organizativas-en-la-importaci-n-de-plantillas)
  * [Seleccionar Unidades Organizativas en la Generación e Importación de Plantillas](#seleccionar-unidades-organizativas-en-la-generaci-n-e-importaci-n-de-plantillas)
- [Detección de Eventos Duplicados (programas)](#detecci-n-de-eventos-duplicados--programas-)
- [Permisos](#permisos)

# Configuración de Bulk Load

Esta es la página de configuración de Bulk Load.

Los usuarios con acceso al panel de configuración de administración pueden configurar lo que está disponible al crear una plantilla.

![bulkloadconfiguration/Untitled.png](bulkloadconfiguration/Untitled.png)

# Modelo de Datos

El Administrador de Bulk Load puede seleccionar entre permitir a los usuarios explorar varios modelos o solo uno. Tu organización puede decidir si se usarán archivos de Excel y si estos son solo un método válido para obtener datos agregados pero no para eventos debido a que, por ejemplo, podría existir una aplicación de Android u otra interfaz disponible. En este caso, el administrador de Bulk Load podría deshabilitar la opción  “Program”.

Si hay más de un modelo disponible, los usuarios lo pueden filtrar en la pestaña "Descargar Plantilla (download template)“:

![bulkloadconfiguration/Untitled%201.png](bulkloadconfiguration/Untitled%201.png)

Si existe un solo modelo, esta casilla de selección desaparece.

# Visibilidad de la Unidad Organizativa

![bulkloadconfiguration/Untitled%202.png](bulkloadconfiguration/Untitled%202.png)

Al crear una plantilla, el administrador puede definir tres formas diferentes de asociar los datos en el archivo de Excel a unidades organizativas individuales.

## Seleccionar las Unidades Organizativas (Organisation units) en la Generación de Plantillas

La opción ideal, si se conocen las Unidades Organizativas que van a recoger los datos en momento de generar la plantilla.

Si se selecciona esta opción, los usuarios pueden seleccionar las Unidades Organizativas al generar las plantillas.

![bulkloadconfiguration/Untitled%203.png](bulkloadconfiguration/Untitled%203.png)

En el archivo de Excel, la Unidad Organizativa aparece en un “select box”.

![bulkloadconfiguration/Untitled%204.png](bulkloadconfiguration/Untitled%204.png)

En este caso, para cada fila, se elige la Unidad Organizativa entre las opciones.

## Seleccionar Unidades Organizativas en la Importación de Plantillas

Puede suceder que no conozca la _Unidad Organizativa_ al generar la plantilla o que la Unidad Organizativa aún no esté en el sistema. 

En este caso, lo que se hace es posponer la decisión hasta que se importe la plantilla con los datos.

Cuando se selecciona esta opción, se mostrará una casilla de verificación en la ventana de importación y el usuario que importa los datos puede elegir la *Unidad Organizativa*, con un máximo de una por archivo.

![bulkloadconfiguration/Untitled%205.png](bulkloadconfiguration/Untitled%205.png)

** Recuerde que, al seleccionar Unidad Organizativa en la importación de plantilla, todos los datos del archivo de plantilla se importarán a una sola Unidad Organizativa.** 

## Seleccionar Unidades Organizativas en la Generación e Importación de Plantillas

Esta opción permite que los usuarios decidan cuándo crear plantillas o importar datos.

- Los usuarios pueden seleccionar la unidad organizativa al generar la plantilla y la Unidad Organizativa aparecerá en el archivo de Excel.
- Pero también es posible sobrescribir la información en la plantilla seleccionando una Unidad Organizativa diferente en la importación. Si lo hace, significará que todos los datos del archivo de plantilla se asignarán a una única unidad organizativa.

# Detección de Eventos Duplicados (programas)

Los eventos duplicados son un problema relativamente común. A veces, los mismos datos se cargan varias veces utilizando diferentes métodos. La Bulk Load ejecuta un algoritmo para cada evento para detectar si el evento ya puede estar en el sistema. Luego le preguntamos al usuario qué hacer con el evento sospechoso.

![bulkloadconfiguration/duplicados.png](bulkloadconfiguration/duplicados.png)

Si el evento en el sistema y el evento importado comparten la misma ID, se asume que el evento es el mismo e intentará actualizarlo. Pero en otros casos, el algoritmo compara la diferencia de fecha y algunos *data elements* para encontrar eventos duplicados:

1. **Diferencia de Fecha**

![bulkloadconfiguration/Untitled%206.png](bulkloadconfiguration/Untitled%206.png)

2. **Ciertos elementos de datos para el programa**

![bulkloadconfiguration/Untitled%207.png](bulkloadconfiguration/Untitled%207.png)

Al hacer clic en *"Data elements filter"* , esta Ventana se mostrará. Para cada programa, puede seleccionar qué elementos se tendrán en cuenta al comparar dos eventos. De forma predeterminada, se comparan todos los elementos.

Mueva los elementos al lado izquierdo para excluirlos de la comparación.

# Permisos

![bulkloadconfiguration/Untitled%208.png](bulkloadconfiguration/Untitled%208.png)

Un usuario de DHIS2 con acceso al sistema de Bulk Load siempre tendrá acceso a la sección de "Importar Datos". Más allá de ese acceso mínimo, hay dos roles adicionales:

- Usuarios y Grupos con Acceso a la Generación de Plantillas, los "Usuarios de Bulk Load".
- Usuarios y grupos con acceso a Configuraciones y Temas. Los "Administradores de Bulk Load" que establecen la ruta para los *Usuarios de Bulk Load*.

Al hacer clic en cada nivel, puede agregar o eliminar los usuarios y grupos que necesita

![bulkloadconfiguration/Untitled%209.png](bulkloadconfiguration/Untitled%209.png)
***
<img align="left" width="32" height="32" src="icons/warning.png">

*Estos permisos solo son aplicables a las secciones definidas dentro de la aplicación Bulk Load. Además de tener acceso a las secciones de importar en Bulk Load o la generación de plantillas, los usuarios deben tener los permisos adecuados para acceder o editar un programa o conjunto de datos.*

***