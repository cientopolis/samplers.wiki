SamplersConfig.json is a JSon file with 3 objects:
```
{
  "project" : {
    ...
  }, 
  "aplication" : {
    ...
  },
  "workflow" : {
    ...
  }
}
```

* (The project object)[Project]
* (The application object)[Application]
* (The workflow object)[Workflow]



## The Tasks objects
The tasks objects are used to configure the steps of the workflow used to take the sample. 
Each one has a **type** field (String) that define the kind of step, and depending on it the task object has other fields.
You can combine tasks objects of diferents types and repeat task obejcts of the same type with diferent values.

### Task object: Information
- **type** : "Information"
- **text** : String. The text to show

Example:
```
{
  "type" : "Information",
  "text" : "Please, follow the instructions"
}
```

### Task object: Location
- **type** : "Location"
- **text** : String. The text to show

Example:
```
{
  "type" : "Location",
  "text" : "Please, positionate the sample on the map"
}
```

### Task object: Photo
- **type** : "Photo"
- **text** : String. The text to show as instructions while taking the photo

Example:
```
{
  "type" : "Photo",
  "text" : "Take a photo of your cat"
}
```

### Task object: SelectOne
- **type** : "SelectOne"
- **title** : String. The text to show as a title or instructions
- **options** : Array of [SelectOption](#selectoption-object) objects. The options to select

Example:
```
{
  "type" : "SelectOne",
  "title" : "Select one option",
  "options" : [
    {
      "id":1,
      "text":"Option 1"
    },
    {
      "id":2,
      "text":"Option 2"
    },
    {
      "id":3,
      "text":"Option 3"
    }
  ]
}
```

### Task object: MultipleSelect
- **type** : "MultipleSelect"
- **title** : String. The text to show as a title or instructions
- **options** : Array of [SelectOption](#selectoption-object) objects. The options to select

Example:
```
{
  "type" : "MultipleSelect",
  "title" : "Select what you see",
  "options" : [
    {
      "id":1,
      "text":"Trees"
    },
    {
      "id":2,
      "text":"Trash"
    },
    {
      "id":3,
      "text":"Water"
    },
    {
      "id":4,
      "text":"Animals"
    }
  ]
}
```

### SelectOption Object
Used in task objects of type SelectOne and MultipleSelect. It represents the options to select. It has 2 fields:
- **id** : Int. The unique identifier of the option
- **text** : String. The text to show to select
```
{
  "id":1,
  "text":"Option 1"
}
```

## Complete example:
  ```json
  {
    "project": {
    "app_path" : "app/src/main/java/com/example/myApplication/",
    "package_name" : "com.example.myApplication"
    } ,
    
    "aplication": {
    "title" : "Samplers Hello World App",
    "welcomeMessage" : "Welcome to your first Samplers App!",
    "networkConfiguration" : {
        "url" : "http://192.168.1.10/samplers/upload.php",
        "paramName" : "sample"
        },
    "googleMaps_API_KEY" : "your_google_maps_API_KEY"
    } ,
    
    "workflow": {
    "actionLabel" : "Take a sample",
      "tasks": [
      {
        "type" : "Information",
        "text" : "Please, follow the instructions"
      },
      {
        "type" : "Location",
        "text" : "Please, positionate the sample on the map"
      },
      {
      "type": "MultipleSelect",
      "title" : "Select what you see",
      "options" : [
                    {
                     "id":1, 
                     "text":"Trees"
                    },
                    {
                     "id":2, 
                     "text":"Trash"
                    },
                    {
                     "id":3, 
                     "text":"Water"
                    },
                    {
                     "id":4, 
                     "text":"Animals"
                    }
                   ]
      },

      {
      "type": "SelectOne",
      "title" : "Select one",
      "options" : [
                    {
                     "id":1, 
                     "text":"Option 1"
                    },
                    {
                     "id":2, 
                     "text":"Option 2"
                    },
                    {
                     "id":3, 
                     "text":"Option 3"
                    },
                    {
                     "id":4, 
                     "text":"Option 4"
                    }
                   ]      
      },
      {
        "type" : "Photo",
        "text" : "Take a photo of your cat"
      }
      ]
    }
  }
  ```