### nullable

- The field under validation may be null.


 data = %{

      optional_name: "majid",

}

rules = [

      %{

        field: "optional_name",

        validate: ["nullable" , "alpha" , "min:3"] --> nullable rule as first rule of validation

      },

]