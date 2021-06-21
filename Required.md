### required

- The field under validation must be present in the input data and not empty. A field is considered "empty" if one of
  the following conditions are true:
    - The value is null.
    - The value is an empty string.

Example 

```
data = %{    
        first_name: "Majid"
 }

rules = [
      %{
        field: "first_name",
        validate: ["required"]
      }
    ]
```

- rules defined by "name" but data defined by "first name"
- it returns error:  "The name is not exist"


```
data = %{
      name: "" 
}
rules = [
      %{
        field: "name",
        validate: ["required"]
      }
    ]
```
***
- rules defined "required" so null , empty string not excepted
- it returns error:  "The name field is required."
***
# these sections are Under Develop 

### Required If

required_if:anotherfield

The field under validation must be present and not empty if the anotherfield field exist and has any value.

```
data = %{    
    first_name: "Majid", 
    last_name: "Ahmadi" ---> if first_name exist and has value last_name field is required
 }

rules = [
      %{
        field: "first_name",
        validate: ["nullable", "string" , "max:50"]
      },
     %{
        field: "last_name",
        validate: ["required_if:first_name"]
      }
    ]
```

### Required Unless

required_unless:anotherfield
The field under validation must be present and not empty unless the anotherfield field not exist or has null or empty value.

```
data = %{    
    email: "email@example.com", 
    phone: "+123456789" ---> if email not exist or has null or "" value the phone field is required
 }

rules = [
      %{
        field: "email",
        validate: ["nullable" , "email"]
      },
     %{
        field: "phone",
        validate: ["required_unless:email"]
      }
    ]
```