# Pros y Contras de Herramientas de Pruebas E2E
## Equipo 8
* Esteban Reyes Marcelo

* Johanna Beltran

* Mateo Garzón Restrepo

* Felipe Muñoz

### Kraken
| Pros | Contras |
|------|---------|
| Permite optimizar el tiempo de pruebas debido a la ejecución paralela de todos los escenarios del feature | Si la aplicación genera muchos componentes dinámicamente, es muy difícil apuntar al elemento que se requiere para poder hacer las pruebas. |
| La integración con Cucumber permite revisar pruebas en lenguaje natural, haciendo la prueba más entendible para el usuario | Si se cuenta con más de un escenario en un feature la ejecución paralela puede generar inconsistencias o fallos en las pruebas. |
| En aplicaciones estáticas es una herramienta bastante funcional. | No permite ejecutar más de un feature a la vez; obligando a una ejecución manual de cada feature. |
| La instalación inicial es bastante sencilla, permitiendo iniciar la automatización de pruebas con prontitud. | La documentación de Kraken es mínima dejando la solución de incidentes al automatizador. |

### Cypress
| Pros | Contras |
|------|---------|
| Permite reutilizar métodos para probar diferentes escenarios | Al ser una ejecución secuencial se demora mas en finalizar todos los escenarios |
| Se encuentra bastante documentación para mejorar los escenarios de prueba |  |
| La herramienta es fácil de manejar si no tienes conocimientos en cypress pero si desarrollando en JS|  |


