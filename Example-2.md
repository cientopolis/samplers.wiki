## Example 2 application

Otra posible aplicación que se puede construir es una aplicación para relevar insectos. El usuario responde algunas preguntas con respecto al insecto que quiere relevar, toma algunas fotos y envía la muestra por internet. Enlace al JSON que construye la aplicación.

### JSON to generate the app (Samplers v0.4):

``` json
{
  "project": {
  "app_path" : "app/src/main/java/com/example/insects/",
  "package_name" : "com.example.insects"
  } ,
  
  "aplication": {
  "title" : "Insect Survey",
  "welcomeMessage" : "Welcome to the application to relieve insects and discover species that have advanced due to climate change",
  "networkConfiguration" : {
      "url" : "http://www.example.com/samples/upload.php",
      "paramName" : "sample"
      },
  "googleMaps_API_KEY" : "YOUR_GENERATED_GOOGLE_API_KEY"
  } ,
  
  "workflow": {
    "actionLabel" : "Relieve insects",
    "tasks": [
    {
      "id" : 1,
      "type" : "Photo",
      "text" : "Please, take a photo of the insect",
      "nextStepId": 2
    },
    
    {
      "id" : 2,
      "type" : "Photo",
      "text" : "Intente acercar un objeto para comparar el tamaño del insecto (billete, tarjeta, lapicera, etc)",
      "nextStepId": 3
    },
    {
      "id" : 3,
      "type" : "Information",
      "text" : "A continuación haremos una serie de preguntas sobre el insecto que acaba de encontrar",
      "nextStepId": 4
    },
    {
      "id" : 2,
      "type": "MultipleSelect",
      "title" : "¿Cómo se desplaza?",
      "options" : [
                  {
                   "id":1, 
                   "text":"Camina"
                  },
                  {
                   "id":2, 
                   "text":"Vuela"
                  },
                  {
                   "id":3, 
                   "text":"Se arrastra"
                  }
                 ]
    },

    {
      "id" : 1,
      "type": "SelectOne",
      "title" : "¿Cuántas patas tiene?",
      "options" : [
                  {
                   "id":1, 
                   "text":"Dos"
                  },
                  {
                   "id":2, 
                   "text":"Cuatro"
                  },
                  {
                   "id":3, 
                   "text":"Seis"
                  },
                  {
                   "id":4, 
                   "text":"Ocho"
                  },
                  {
                   "id":5, 
                   "text":"No lo sé"
                  }
                 ]      
    },
    
    {
      "id" : 1,
      "type": "SelectOne",
      "title" : "¿Tiene antenas?",
      "options" : [
                  {
                   "id":1, 
                   "text":"Si"
                  },
                  {
                   "id":2, 
                   "text":"No"
                  },
                  {
                   "id":3, 
                   "text":"No lo sé"
                  }
                 ]      
    },
    
    {
      "id" : 1,
      "type": "SelectOne",
      "title" : "¿Qué tamaño tiene?",
      "options" : [
                  {
                   "id":1, 
                   "text":"pequeño (como un mosquito)"
                  },
                  {
                   "id":2, 
                   "text":"mediano (como una libélula)"
                  },
                  {
                   "id":3, 
                   "text":"grande (como una langosta)"
                  },
                  {
                   "id":4, 
                   "text":"No lo sé"
                  }
                 ]      
    },
    
    {
      "id" : 1,
      "type": "MultipleSelect",
      "title" : "¿Qué colores tiene?",
      "options" : [
                  {
                   "id":1, 
                   "text":"Verde"
                  },
                  {
                   "id":2, 
                   "text":"Marrón"
                  },
                  {
                   "id":3, 
                   "text":"Negro"
                  },
                  {
                   "id":4, 
                   "text":"Rojo"
                  },
                  {
                   "id":5, 
                   "text":"Amarillo"
                  }
                  {
                   "id":5, 
                   "text":"Blanco"
                  }
                 ]      
    }   

    ]
  }
}
```