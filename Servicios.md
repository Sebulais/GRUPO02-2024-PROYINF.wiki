**Integración de la API**

Usaremos GeminiAI API como nuestra API para la página, esta será implementada a través de una llave de API generada. 

**Sección de Api keys - Gemini API**
![Captura de pantalla 2024-11-08 231853](https://github.com/user-attachments/assets/9567beca-a53a-4b1a-b1fd-a2a9d92c20c6)

**Llave generada:**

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

Para poder usarla necesitamos integrar en views para la gestión de las solicitudes del usuario.
Tendremos que acceder a la settings de nuestro proyecto y colocar la llave generada:

GEMINI_API_KEY = os.getenv("Llave generada").

Ya con esto la API es agregada a la página para su funcionamiento, nos tocará ahora modelar el como funcionara en nuestro proyecto:

**Implementación 1:**

La Api tendrá la función de destacar lo más importante en la noticia que el usuario le pasa a través de el archivo (este archivo puede contener varias noticias). Una vez analizado el archivo, este generará un boletín que será enviado al usuario.

Extracción del texto: Se utilizará PyMuPDF para poder abrir los archivos pdf.

Resumen: La IA destaca lo más importante de las noticias que hayan sido escogidas.

Boletín: Luego de esto, se generará el Boletín con respecto al trabajo de la IA.


**Implementación 2:**

Contaremos en la sección de contactos, un sistema de chat que permitirá el entrenamiento de la IA a través de sugerencias que hacen los mismos usuarios organizadores de la revista.

![Captura de pantalla 2024-11-08 232056](https://github.com/user-attachments/assets/b8039bcf-1c98-4cc2-af0f-aaa2a8aca58b)

Nuestro código de la página cuenta con el esquema de este apartado del chat, siendo como funcionaria el contacto con la IA ya implementada en el futuro. (y modificar un poco el diseño)
