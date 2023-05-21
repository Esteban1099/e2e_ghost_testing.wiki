Los 120 escenarios se planificaron de la siguiente manera:
Inicialmente se utilizaron dos herramientas para la ejecución de pruebas Cypress y Kraken; cada herramienta hizo 60 escenarios que se van a describir a continuación con la estrategia planteada
- Los 40 escenarios entregados en la semana 6 (20 en Cypress y 20 en Kraken) manejan una estrategia de "Generación de datos bajo Escenario aleatorio"; es decir, que fueron implementadas con Faker para generar datos en línea durante la ejecución de cada prueba.

Los 80 restantes, 40 se realizaron en Cypress y 40 en Kraken; se sacó un listado en el equipo de todos los escenarios posibles de cada uno de los formularios de la aplicación, cada integrante del grupo escogió un escenario y le asignó una estrategia diferente para generar datos sin modificar el tipo de prueba; ya sea de frontera, generación inválida o pruebas de robustez.

### Kraken:
Aquellas pruebas que se realizaron de frontera en los formularios se implementó con estrategia a-priori trayendo información del archivo properties.json y el restante de las pruebas fueron realizadas con Faker como estrategia de "Generación de datos bajo Escenario aleatorio", con el objetivo de validar el funcionamiento de los formularios.

### Cypress
1. Crear tag sin nombre – Tipo: Pruebas de robustez - Datos: vacíos
2. Crear tag con números – Tipo: Pruebas de robustez – Datos: escenario aleatorio
3. Crear tags con caracteres especiales – Tipo: Pruebas de robustez – Datos: pool de datos a-priori
4. Crear publicación y agendar su publicación con la fecha en formato incorrecto – Tipo: Pruebas de robustez – Datos: pool de datos a-priori
5. Crear publicación y agendar su publicación con la hora en formato incorrecto – Tipo: Pruebas de robustez – Datos: pool de datos a-priori
6. Crear publicación y agendar su publicación con una fecha menor a la fecha actual– Tipo: Pruebas de robustez – Datos: pool de datos (pseudo) aleatorio dinámico
7. Crear página y agendar su publicación con la fecha en formato incorrecto – Tipo: Pruebas de robustez – Datos: pool de datos a-priori
8. Crear página y agendar su publicación con la hora en formato incorrecto – Tipo: Pruebas de robustez – Datos: pool de datos a-priori
9. Crear página y agendar su publicación con una fecha menor a la fecha actual– Tipo: Pruebas de robustez – Datos: pool de datos (pseudo) aleatorio dinámico
10. Iniciar sesión con un usuario que no es un correo electrónico – Tipo: Pruebas de robustez – Datos: pool de datos (pseudo) aleatorio dinámico
11. Iniciar sesión con un correo electrónico inexistente - Tipo: Pruebas de robustez – Datos: pool de datos a-priori
12. Iniciar sesión con una contraseña incorrecta - Tipo: Pruebas de robustez – Datos: pool de datos (pseudo) aleatorio dinámico
13. Iniciar sesión con los campos vacíos - Tipo: Pruebas de robustez – Datos: vacíos
14. Iniciar sesión y poner 500 caracteres en la contraseña - Tipo: Pruebas de frontera– Datos: pool de datos a-priori
15. Iniciar sesión y poner 500 caracteres en el usuario- Tipo: Pruebas de frontera– Datos: pool de datos a-priori
16. Crear una publicación y poner en el fragmento 301 caracteres - Tipo: Pruebas de frontera– Datos: pool de datos (pseudo) aleatorio dinámico
17. Crear una página y poner en el fragmento 301 caracteres - Tipo: Pruebas de frontera– Datos: pool de datos (pseudo) aleatorio dinámico
18. Crear tag con nombre de 192 caracteres – Tipo: Pruebas de frontera - Datos: pool de datos a-priori
19. Crear publicación y agendar su publicación sin llenar la fecha – Tipo: Pruebas de robustez – Datos: vacíos
20. Crear página y agendar su publicación sin llenar la fecha – Tipo: Pruebas de robustez – Datos: vacíos
21. Crear miembro sin nombre – Tipo: Pruebas de robustez - Datos: vacíos 
22. Crear primera navegación sin label – Tipo: Pruebas de robustez - Datos: vacíos 
23. Crear segunda navegación sin label – Tipo: Pruebas de robustez - Datos: vacíos 
24. Crear invitación para staff con email valido - Tipo: Pruebas de robustez – Datos: aleatorio dinámico
25. Crear invitación para staff con email valido (190 caracteres) - Tipo: Pruebas de frontera – Datos:  aleatorio dinámico
26. Crear invitación para staff con email invalido (191 caracteres) - Tipo: Pruebas de frontera – Datos: aleatorio dinámico
27. Crear invitación para staff con email invalido - Tipo: Pruebas de robustez – Datos: aleatorio dinámico
28. Crear invitación para staff sin email – Tipo: Pruebas de robustez - Datos: vacíos 
29. Crear miembro sin email – Tipo: Pruebas de robustez - Datos: vacíos 
30. Crear miembro email repetido – Tipo: Pruebas de robustez - Datos: pool de datos a-priori 
31. Crear miembro con nombre de caracteres especiales – Tipo: Pruebas de robustez - Datos: pool de datos a-priori 
32. Crear miembro con nombre de números – Tipo: Pruebas de robustez - Datos: aleatorio dinámico
33. Crear miembro con (10 caracteres) en el campo note - Tipo: Pruebas de frontera – Datos:  pool de datos (pseudo) aleatorio dinámico 
34. Crear miembro con (500 caracteres) en el campo note - Tipo: Pruebas de frontera – Datos:  pool de datos (pseudo) aleatorio dinámico 
35. Crear miembro con (501 caracteres) en el campo note - Tipo: Pruebas de frontera – Datos:  pool de datos (pseudo) aleatorio dinámico 
36. Crear miembro con (191 caracteres) en el campo nombre - Tipo: Pruebas de frontera – Datos:  pool de datos (pseudo) aleatorio dinámico 
37. Crear miembro con (192 caracteres) en el campo nombre - Tipo: Pruebas de frontera – Datos:  pool de datos (pseudo) aleatorio dinámico 
38. Crear post sin titulo – Tipo: Pruebas de robustez - Datos: vacíos 
39. Crear post con titulo numérico – Tipo: Pruebas de robustez - Datos: aleatorio dinámico
40. Crear post con titulo de caracteres especiales  – Tipo: Pruebas de robustez - Datos: pool de datos a-priori 