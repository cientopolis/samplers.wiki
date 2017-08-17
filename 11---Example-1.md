## Example 1

A posible case use of Samplers is to build an application like [appEAR](http://www.app-ear.com.ar/).
AppEAR is a citizen science project to learn and care about our aquatic environments.
The user is placed on the field, close to the aquatic environment, and using the app answers a few questions about the place and takes some photos. Then the evaluation is sent via internet.



### JSON to generate the app (Samplers v0.4):

``` json

{
  "project": {
  "app_path" : "app/src/main/java/ar/com/app-ear/appEARApp/",
  "package_name" : "ar.com.app-ear.appEARApp"
  } ,
  
  "aplication": {
  "title" : "appEAR",
  "wellcomeMessage" : "Bienvenido a la aplicación de appEAR para relevamiento de cursos de agua",
  "networkConfiguration" : {
      "url" : "http://www.app-ear.com.ar/samples/upload.php",
      "paramName" : "sample"
      },
  "googleMaps_API_KEY" : "YOUR_GENERATED_GOOGLE_API_KEY"
  } ,
  
  "workflow": {
  "actionLabel" : "Relevemos un curso de Agua",
    "tasks": [
    {
      "id" : 1,
      "type" : "Information",
      "text" : "A continuación haremos una serie de preguntas sobre el curso de agua que quiere relevar.",
      "nextStepId": 2
    },
    {
      "id" : 2,
      "type": "SelectOne",
      "title" : "¿Qué tipo de ambiente es?",
      "options" : [
                  {
                   "id":1, 
                   "text":"Río de montaña",
                   "nextStepId": 3
                  },
                  {
                   "id":2, 
                   "text":"Río de llanura",
                   "nextStepId": 3
                  },
                  {
                   "id":3, 
                   "text":"Laguna",
                   "nextStepId": 3
                  },
                  {
                   "id":4, 
                   "text":"Estuario",
                   "nextStepId": 3
                  }
                 ]
    },

    {
      "id" : 3,
      "type" : "Photo",
      "text" : "Tome una foto del curso de agua",
      "nextStepId": 4
    },
    
    {
      "id" : 4,
      "type" : "Photo",
      "text" : "Tome una foto del curso de agua, desde un ángulo diferente",
      "nextStepId": 5
    },

    {
      "id" : 5,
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
    }
    

    ]
  }
}
```