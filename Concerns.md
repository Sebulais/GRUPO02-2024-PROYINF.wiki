## Concern 1:  "Que la accesibilidad que se ofrece no sea suficiente para los estándares que pido"
### Explicación:
* En la sección de accesibilidad el cliente nos pide que ofrezcamos herramientas suficientemente capacitadas bajo el WCAG para que este sea usable por personas con discapacidad y no exista un impedimento de distintos idiomas.
### Diseño:
* La arquitectura de software de nuestra página debería de ofrecer una traducción automática en base al idioma que se usa del navegador, la Api a usar es la de google translate la cual es considerado un traductor de calidad en el que se puede confiar para la traducción de lenguaje ya que la mayoría de apis de traducción se encuentran cerradas o la traducción ofrecida no cumple correctamente.
### Trade-Offs y Riesgo:
* Si bien cumplimos con la parte de la traducción la cual requerimos conversar con el cliente sobre el costo de la API, también podemos implementar un voice to speech para la gente ciega con el contra que esto solo aumentará más el precio que el cliente debe pagar para estas funciones.
### Casos de prueba relacionados:
* Caso de prueba 1 y 2 de la segunda tabla (traducción de "Boletín de Noticias" al inglés y alemán).
* Relación: Estos casos de prueba validan que el sistema realmente usa la API de Google Translate para ofrecer traducción automática, cumpliendo con lo requerido por el cliente en cuanto a accesibilidad y multilingüismo.
* Comentarios: Son pruebas funcionales claves para demostrar que la arquitectura propuesta implementa correctamente el soporte multilingüístico solicitado, esta API cabe mencionar que funciona a través de un plan mensual, por lo que es necesario si o si, que el cliente pague una membresía para su correcto funcionamiento.

## Concern 2:  “Que las notificaciones por correo electrónico no sean suficientes”
### Explicación:
* En la sección de publicación y distribución, se pide que se envíen notificaciones al momento de que se publiquen nuevos boletines. Sin embargo, se podría considerar que estas mismas no son suficientes, debido a que, con frecuencia, los correos electrónicos son ignorados por los usuarios.
### Diseño:
* La arquitectura de software de nuestra página permite el envío de estas notificaciones mediante correo electrónico.
### Trade-Offs y Riesgo:
* Si bien cumplimos los requisitos del cliente, consideramos que esto mismo podría no ser suficiente para que consiga su objetivo, por lo que se considera la implementación de notificaciones, tipo eventos, hacia un calendario online como Google Calendar. O bien, para estar de acuerdo con lo planteado por el cliente, incluir la posibilidad de publicar de manera fácil en distintas plataformas, como redes sociales ciertos avisos que permite notificar de diversas formas a los lectores. La "perdida" de este caso sería la molestia de tener tantas notificaciones al respectivo boletín que se trabaja.
### Casos de prueba relacionados:
* Caso 1 y 2 de la primera tabla (boletín listo vs boletín en proceso). Caso 3 y 4 (información relevante o no relevante).
* Relación: Estos casos prueban que el sistema envía correctamente las notificaciones por correo electrónico solo cuando corresponde. Esto es importante para garantizar que el sistema no genere spam ni se quede corto con los avisos importantes.
* Comentarios: Las pruebas evidencian que la lógica de activación de notificaciones está correctamente implementada, lo que permite notificar de forma correcta a los remitentes correspondientes.

## Concern 3:  “Que la traducción automática de boletines no aplique a ciertos elementos”
### Explicación:
* En la sección de generación de boletines, cumplimos, gracias a la API de Google Translate, con el requisito de traducción automática que solicita el cliente, sin embargo, consideramos que la API podría fallar a la hora de considerar la inserción de gráficos y mapas.
### Diseño:
* La arquitectura de software de nuestra página permite la traducción automática a diversos idiomas, pero únicamente de texto (hasta donde tenemos conocimiento).
### Trade-Offs y Riesgo:
* Si bien cumplimos con la parte de la traducción de texto, quizás se tendría que tomar en consideración el costeo de nuevas funciones premium que involucren un mayor presupuesto por parte del cliente.
### Casos de prueba relacionados:
* No hay casos directamente relacionados con elementos no textuales.
* Relación: Si bien los casos prueban la traducción de texto, cuando se realiza una traducción incompleta, en este caso por haber usado la API de Google, las imágenes y decoraciones, incluso logos, intentan ser traducidos por lo que son borrados o lanzan cierto error.
* Comentarios: Falta realizar correcciones, desactivar ciertos elementos a traducir y finalmente crear ciertos casos de prueba para ver si se solucionó el problema y después buscar casos de prueba donde intente traducir estos elementos y arroje un error.

