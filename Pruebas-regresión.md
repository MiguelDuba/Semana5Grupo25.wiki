## Diferencias encontradas en el reporte de incidencias

Varias de las diferencias encontradas entre las versiones 3.41.9 y 4.41.3 de la aplicación Ghost se añadieron al registro de incidencias Jira ubicado en la siguiente URL:
* https://proyectopruebasautomatizadas.atlassian.net/jira/projects
* Nombre del proyecto: Reporte de Incidencias Aplicación Ghost.
* Acceso:
  * correo: smayav@outlook.com
  * Usuario: UsuarioPrueba 
  * Contraseña: UsuarioPrueba




## Pros y contras de las herramientas ResembleJs y BackstopJs


### ResembleJs
| Pros | Contras |
|------|-------|
| Al permitir que se le pasen las imagenes, se mejora la velocidad de la prueba ya que no debe tomar las imagenes lo que generaria mas tiempo en la prueba | A si mismo la configuracion para que tome las imagenes puede ser algo dificil de realizar |
| Permitiendo que se pasen las imagenes se desacopla esta herramienta de los frameworks de testing permitiendonos usar el framework que queramos |  |
| Se fundamenta en un lenguaje conocido, haciendo uso de Javascript y etiquetas HTML | la herramienta se fundamenta en comparar imágenes basado en pixeles de modo que si se tienen cambios en la distribución de estos en tamaños de pantalla se puede llegar a tener diferencias que no son tan notorias |
| La misma herramienta va generando un reporte con las imágenes comparadas | Aunque se generen reportes estos son aislados e individuales, se necesita de la programación de la herramienta para la generación de reportes automáticos |

### BackstopJs
| Pros | Contras |
|------|-------|
| Se fundamenta en un lenguaje conocido, haciendo uso de Javascript y etiquetas HTML | Estas pruebas se basan en Puppeteer (librería de automatización que solo funciona en Chrome) |
| Es fácil de instalar indiferente del sistema operativo | Se requiere de una gran cantidad de tiempo para definir los escenarios y configuración inicial |
| Los reportes se van generando en HTML de forma automática | Puede no llegar a ser óptima para proyectos donde los escenarios sean bastantes |
