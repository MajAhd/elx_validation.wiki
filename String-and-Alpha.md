### string

- The field under validation must be a string. If you would like to allow the field to also be null, you should assign
  the nullable rule to the field.

### alpha

- The field under validation must be entirely alphabetic characters.

data = %{ 

     p1: "John Doe",

     p1: "James 007",   ---> return error 

   }

rules = [

      %{

        field: "p1",

        validate: ["alpha"]

      },

     %{

        field: "p2",

        validate: ["alpha"]

      }

    ]

### starts_with:foo,bar,...

- The field under validation must start with one of the given values.

### ends_with:foo,bar,...

- The field under validation must end with one of the given values

