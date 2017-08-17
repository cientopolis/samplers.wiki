## Example 1
Una posible aplicación de nuestro framework es la generación de una aplicación como appEAR. 
AppEAR es un proyecto de ciencia ciudadana para cuidar y aprender de nuestros ambientes acuáticos.
El usuario se ubica en el lugar, responde a algunas preguntas acerca de las características del ambiente acuático que se está relevando, toma algunas fotografías y envía la evaluación por internet.


``` json

{
  "project": {
  "app_path" : "app/src/main/java/com/example/myApplication/",
  "package_name" : "com.example.appEARLikeApp"
  } ,
  
  "aplication": {
  "title" : "Relevamiento de Cursos de Agua",
  "wellcomeMessage" : "Bienvenido a esta aplicación de ejmplo que intenta ser como appEAR",
  "networkConfiguration" : {
      "url" : "http://192.168.1.10/samplers/upload.php",
      "paramName" : "sample"
      }
  } ,
  
  "workflow": {
  "actionLabel" : "Relevemos un curso de Agua",
    "tasks": [
    {
      "type" : "Information",
      "text" : "A continuación haremos una serie de preguntas sobre el curso de agua que quiere relevar."
    },
    {
    "type": "SelectOne",
    "title" : "¿Qué tipo de ambiente es?",
    "options" : [
                  {
                   "id":1, 
                   "text":"Río de montaña"
                  },
                  {
                   "id":2, 
                   "text":"Río de llanura"
                  },
                  {
                   "id":3, 
                   "text":"Laguna"
                  },
                  {
                   "id":4, 
                   "text":"Estuario"
                  }
                 ]
    },

    {
    "type": "SelectOne",
    "title" : "¿Qué hay alrededor del lugar?",
    "options" : [
                  {
                   "id":1, 
                   "text":"Industrias"
                  },
                  {
                   "id":2, 
                   "text":"Ciudad con Edificios"
                  },
                  {
                   "id":3, 
                   "text":"Barrio de Casas"
                  },
                  {
                   "id":4, 
                   "text":"Campo"
                  },
                  {
                   "id":5, 
                   "text":"Zona Natural"
                  },
                  {
                   "id":6, 
                   "text":"No lo sé"
                  }
                 ]      
    },
    
    {
    "type": "SelectOne",
    "title" : "¿Hay ganado cerca del sitio?",
    "options" : [
                  {
                   "id":1, 
                   "text":"Mucho, junto"
                  },
                  {
                   "id":2, 
                   "text":"Mucho, disperso"
                  },
                  {
                   "id":3, 
                   "text":"Poco"
                  },
                  {
                   "id":4, 
                   "text":"No hay ganado"
                  },
                  {
                   "id":5, 
                   "text":"No lo sé"
                  }
                 ]      
    },
    
    {
    "type": "SelectOne",
    "title" : "¿Cómo son los arboles?",
    "options" : [
                  {
                   "id":1, 
                   "text":"árboles poco variados"
                  },
                  {
                   "id":2, 
                   "text":"árboles muy variados"
                  },
                  {
                   "id":3, 
                   "text":"Sin árboles"
                  },
                  {
                   "id":4, 
                   "text":"No lo sé"
                  }
                 ]      
    },
    
    {
    "type": "SelectOne",
    "title" : "¿Hay plantas acuáticas?",
    "options" : [
                  {
                   "id":1, 
                   "text":"Muchas"
                  },
                  {
                   "id":2, 
                   "text":"Algunas"
                  },
                  {
                   "id":3, 
                   "text":"No hay"
                  },
                  {
                   "id":4, 
                   "text":"No lo sé"
                  }
                 ]      
    },
    
    {
    "type": "SelectOne",
    "title" : "¿Es transparente el agua?",
    "options" : [
                  {
                   "id":1, 
                   "text":"Clara"
                  },
                  {
                   "id":2, 
                   "text":"Marrón"
                  },
                  {
                   "id":3, 
                   "text":"Oscura"
                  },
                  {
                   "id":4, 
                   "text":"No lo sé"
                  }
                 ]      
    },
    
    {
    "type": "SelectOne",
    "title" : "¿Tiene mal olor?",
    "options" : [
                  {
                   "id":1, 
                   "text":"No tiene olor"
                  },
                  {
                   "id":2, 
                   "text":"Tiene feo olor"
                  },
                  {
                   "id":3, 
                   "text":"No lo sé"
                  }
                 ]      
    },
    
    {
    "type": "MultipleSelect",
    "title" : "Observa junto al curso de agua:",
    "options" : [
                  {
                   "id":1, 
                   "text":"Aves acuáticas"
                  },
                  {
                   "id":2, 
                   "text":"Culebras"
                  },
                  {
                   "id":3, 
                   "text":"Ranas/Sapos"
                  },
                  {
                   "id":4, 
                   "text":"Peces"
                  },
                  {
                   "id":5, 
                   "text":"Filamentos de algas"
                  },
                  {
                   "id":6, 
                   "text":"Nutria / Carpincho"
                  },
                  {
                   "id":7, 
                   "text":"Libélulas"
                  },
                  {
                   "id":8, 
                   "text":"Mosquitos"
                  },
                  {
                   "id":9, 
                   "text":"Tortugas"
                  }
                 ]
    },
    
    {
      "type" : "Photo",
      "text" : "Tome una foto del curso de agua"
    },
    
     {
      "type" : "Photo",
      "text" : "Tome una foto del curso de agua, desde un ángulo diferente"
    }
    ]
  }
}
```