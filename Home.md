# Welcome to the elx validation wiki!
### Validator 

example_data = %{

    first_name: "Majid"

}


rules = [

     %{
        field: "first_name",  --> field name

        as: "first name", --> field name in response message

        validate: ["required", "string", "max:128"].  --> validation roles

      },
 ]

***
- field : The Field name that need to validate
- as :  its optional and use for response error
- validate : list of rules and validations

ElxValidation.make(example_data ,  rules)

if it has error:
     
    %{errors: [
       name: ["Error Message" , "Error Message"]
      ], 
      failed: true
    }

Or if it hasnt error :
     
     %{errors: [], failed: false}




