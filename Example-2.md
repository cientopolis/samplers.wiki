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
      "text" : "Put an object next to the insect to compare its size (a bill, a card, a pen, etc.)",
      "nextStepId": 3
    },

    {
      "id" : 3,
      "type": "MultipleSelect",
      "title" : "How it moves?",
      "options" : [
                  {
                   "id":1, 
                   "text":"It walks"
                  },
                  {
                   "id":2, 
                   "text":"It flies"
                  },
                  {
                   "id":3, 
                   "text":"It crawls"
                  }
                 ],
      "nextStepId": 4
    },

    {
      "id" : 4,
      "type": "SelectOne",
      "title" : "¿How many legs does it have?",
      "options" : [
                  {
                   "id":1, 
                   "text":"Four",
                   "nextStepId": 5
                  },
                  {
                   "id":2, 
                   "text":"Six",
                   "nextStepId": 5
                  },
                  {
                   "id":3, 
                   "text":"eight",
                   "nextStepId": 5
                  },
                  {
                   "id":4, 
                   "text":"I don't know",
                   "nextStepId": 5
                  }
                 ]      
    },
    
    {
      "id" : 5,
      "type": "SelectOne",
      "title" : "Does it have antennas?",
      "options" : [
                  {
                   "id":1, 
                   "text":"Yes",
                   "nextStepId": 6
                  },
                  {
                   "id":2, 
                   "text":"No",
                   "nextStepId": 6
                  },
                  {
                   "id":3, 
                   "text":"I don't know",
                   "nextStepId": 6
                  }
                 ]      
    },
    
    {
      "id" : 6,
      "type": "SelectOne",
      "title" : "What size it has?",
      "options" : [
                  {
                   "id":1, 
                   "text":"small (like a mosquito)",
                   "nextStepId": 7
                  },
                  {
                   "id":2, 
                   "text":"medium (like a dragon-fly)",
                   "nextStepId": 7
                  },
                  {
                   "id":3, 
                   "text":"big (like a locust)",
                   "nextStepId": 7
                  },
                  {
                   "id":4, 
                   "text":"I don't know",
                   "nextStepId": 7
                  }
                 ]      
    },
    
    {
      "id" : 7,
      "type": "MultipleSelect",
      "title" : "What colors does it have?",
      "options" : [
                  {
                   "id":1, 
                   "text":"Green"
                  },
                  {
                   "id":2, 
                   "text":"Brown"
                  },
                  {
                   "id":3, 
                   "text":"Black"
                  },
                  {
                   "id":4, 
                   "text":"Red"
                  },
                  {
                   "id":5, 
                   "text":"Yellow"
                  },
                  {
                   "id":5, 
                   "text":"White"
                  }
                 ]      
    }   

    ]
  }
}
```