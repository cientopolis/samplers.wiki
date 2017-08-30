### Step object: SelectOne
- **type** : "SelectOne"
- **title** : String. The text to show as a title or instructions
- **options** : Array of [SelectOption](#selectoption-object) objects. The options to select

Example:
```
{
  "id" : 1,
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
  ],
  "nextStepId" : 2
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