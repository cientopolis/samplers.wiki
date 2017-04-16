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
- **actionLabel** : String. 
- **tasks** :

      - type
      - title
      - options