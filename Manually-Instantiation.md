## Manually Instantiation

1. Create a Main Activity
    - You can create a class inherited from **SamplersMainActivity**. You will need to:
        1. Implement the **getWorkflow()** method and return the Workflow to pass to the TakeSampleActivity
        2. Override the **onCreate()** method and set the NetworkConfiguration:
            ```java
            NetworkConfiguration.setURL("http://192.168.1.10/samplers/upload.php");
            NetworkConfiguration.setPARAM_NAME("sample");
            ```
    
    - You can create your own Main Activity and start the TakeSampleActivity like this:
        ```java
        Workflow workflow = new Workflow();
        // ... populate the workflow as desired
        
        Intent intent = new Intent(this, TakeSampleActivity.class);        
        intent.putExtra(TakeSampleActivity.EXTRA_WORKFLOW, workflow);
        startActivity(intent);
        ```
    You will need to set the NetworkConfiguration like the above example too.