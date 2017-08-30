## The Steps objects
The steps objects are used to configure the steps of the workflow used to take the sample. 
Each one has a **type** field (String) that define the kind of step, and depending on it the step object has other fields.
You can combine steps objects of diferents types and repeat step obejcts of the same type with diferent values.

- **id** : **Int**
- **type** : **String**
- **nextStepId** : **Int** OPTIONAL.