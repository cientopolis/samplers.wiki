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


## The project object
The project object has 2 string fields:
- **app_path**: String. The relative path to your application source files location. It's where the MyMainSamplersActivity.java file will be crated
- **package_name**: String. The package name used in your applications activities. It's the package where the MyMainSamplersActivity will be added.

Example:
```
{
  "project" : {
    "app_path" = "app/src/main/java/com/example/myApplication/"
    "package_name" : "com.example.myApplication"
  }
}
```

## The aplication object
The application object has 4 fields:

- **title**: String. It's the application title or name.
- **wellcomeMessage**: String. It's the message showed in the MyMainSamplersActivity 
- **networkConfiguration**: Object. It's the configuration used to send the samples through internet. It has 2 fields
  - **url**: String. The url of the server to send HTTP POST message with the sample.
  - **paramName**: String. The param name of the HTTP POST message used to send the sample.
- **googleMaps_API_KEY**: [OPTIONAL] String. Your Google API key. Only needed if you will use Location and Maps services (Location Step). If you dont have one, you can [get a Google API key](https://developers.google.com/maps/documentation/android-api/signup)


Example:
```
{
  "aplication": {
    "title" : "Samplers Hello World App",
    "wellcomeMessage" : "Wellcome to your first Samplers App!",
    "networkConfiguration" : {
      "url" : "http://192.168.1.10/samplers/upload.php",
      "paramName" : "sample"
    },
    "googleMaps_API_KEY" : "your_google_maps_API_KEY"
  } 
}
```

## The workflow object
The workflow object has 2 fields
- **actionLabel** : String. The label used in the button that starts the TakeSampleActivity
- **tasks** : Array of [Task Objects](#the-tasks-objects). The array that defines the workflow with the steps to take the sample

Example:
```
{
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
          }
        ]
      }
    ]
  }
}
```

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
    "wellcomeMessage" : "Wellcome to your first Samplers App!",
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