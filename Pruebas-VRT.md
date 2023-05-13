# Pros y Contras de Herramientas de Pruebas VRT
### Equipo 8
* Esteban Reyes Marcelo

* Johanna Beltran

* Mateo Garzón Restrepo

* Felipe Muñoz

### ResembleJS
| Pros | Contras |
|------|---------|
| La comparación de pantallazos es bastante detallado, lo que permite encontrar diferencias fácilmente sin importar el porcentaje de cambio. | La aplicación genera problemas si se tienen pantallas adicionales que sólo existen en el Before o en el After |
| El análisis de las imágenes es bastante rápido teniendo en cuenta el alto nivel de detalle en la comparación. | La comparación no es tan efectiva si las imágenes a comparar tienen dimensiones diferentes porque en vez de sobreponerlas sin ajustes, las redimensiona causando que se generen falsos positivos en la comparación. |

### BackstopJS
| Pros | Contras |
|------|---------|
| Genera un reporte html de forma automática | En cada ejecución se guarda las imágenes usadas incrementando considerablemente el tamaño de la carpeta de archivos|
| Permite el uso de múltiples archivos de configuración |  No es amigable si se requiere modificar o crear un reporte personalizado |
| Permite ajustar valor del porcentaje de comparación para aprobar o fallar la prueba ||
