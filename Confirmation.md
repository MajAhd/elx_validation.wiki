### confirmed

- The field under validation must have a matching field of {field}_confirmation. For example, if the field under
  validation is password, a matching password_confirmation field must be present in the input.
```elixir
data = %{
      password: "123456",
      password_confirmation: "123456",
}

rules = [
      %{
        field: "password",
        validate: ["confirmed"]
      },
]
```