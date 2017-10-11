## Showing Help

You can show help with Samplers by providing html files containing the help to show. The files must be located with the SamplersConfig.json file.

**JavaScript is not enabled:** Due to the limitations of the basic WebView JavaScript is not enabled.
See the [Android documentation](https://developer.android.com/reference/android/webkit/WebView.html) of the WebView</a> for details.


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


