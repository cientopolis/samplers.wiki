## Showing Help

Samplers provide two ways for showing help:
* a main help
* an individual help for each step

### Main help
You need to configure the **mainHelpFileName** in the [**application object**](Application)
Example:
```
{
  "application": {
    "title" : "Samplers Hello World App",
    "welcomeMessage" : "Welcome to your first Samplers App!",
    "networkConfiguration" : {
      "url" : "http://192.168.1.10/samplers/upload.php",
      "paramName" : "sample"
    },
    "googleMaps_API_KEY" : "your_google_maps_API_KEY",
    "mainHelpFileName" : "mainhelp.html"
  } 
}
```

### Individual help for each step
You need to configure the **helpFileName** in each [**step object**](Steps)
Example:
```
{
  "id" : 1,
  "type" : "Photo",
  "text" : "Take a photo of your cat",
  "helpFileName" : "help.html",
  "nextStepId" : 2
}
```


