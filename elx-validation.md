# Data Validation with Elixir

### required

- The field under validation must be present in the input data and not empty. A field is considered "empty" if one of
  the following conditions are true:
    - The value is null.
    - The value is an empty string.
    - The value is an empty array or empty Countable object.
    - The value is an uploaded file with no path.

### nullable

- The field under validation may be null.

### accepted

- The field under validation must be "yes", "on", 1, or true. This is useful for validating "Terms of Service"
  acceptance or similar fields.

### boolean

- The field under validation must be able to be cast as a boolean. Accepted input are true, false, 1, 0, "1", and "0".

### string

- The field under validation must be a string. If you would like to allow the field to also be null, you should assign
  the nullable rule to the field.

### alpha

- The field under validation must be entirely alphabetic characters.

### starts_with:foo,bar,...

- The field under validation must start with one of the given values.

### ends_with:foo,bar,...

- The field under validation must end with one of the given values

### email

- The field under validation must be formatted as an email address.

### url

- The field under validation must be a valid URL.

### ip

- The field under validation must be an IP address.

### ipv4

- The field under validation must be an IPv4 address.

### ipv6

- The field under validation must be an IPv6 address.

### max:value

- The field under validation must be less than or equal to a maximum value.Strings and numerics are evaluated in the
  same fashion as the size rule.

### min:value

- The field under validation must have a minimum value. Strings and numerics are evaluated in the same fashion as the
  size rule.

### confirmed

- The field under validation must have a matching field of {field}_confirmation. For example, if the field under
  validation is password, a matching password_confirmation field must be present in the input.

### numeric

- The field under validation must be numeric.

### digits:value

- The field under validation must be numeric and must have an exact length of value.

### digits_between:min,max

- The field under validation must be numeric and must have a length between the given min and max.

### between:min,max

- The field under validation must have a size between the given min and max. Strings and numerics and files are
  evaluated in the same fashion as the size rule.

### in:foo,bar,...

- The field under validation must be included in the given list of values.

### not_in:foo,bar,...

- The field under validation must not be included in the given list of values.

### date

- The field under validation must be a valid, non-relative date.

### date_equals:date

- The field under validation must be equal to the given date.

### timezone

- The field under validation must be a valid timezone identifier

### after:date

- The field under validation must be a value after a given date.

### after_or_equal:date

- The field under validation must be a value after or equal to the given date. For more information, see the after rule.

### before:date

- The field under validation must be a value preceding the given date.

### before_or_equal:date

- The field under validation must be a value preceding or equal to the given date.

### uuid

- The field under validation must be a valid RFC 4122 (version 1, 3, 4, or 5) universally unique identifier (UUID).

### different:field

- The field under validation must have a different value than field.

### gt:field

- The field under validation must be greater than the given field. The two fields must be of the same type. Strings,
  numerics, Date, and files are evaluated using the same conventions as the size rule.

### gte:field

- The field under validation must be greater than or equal to the given field. The two fields must be of the same type.
  Strings, numerics, Date, and files are evaluated using the same conventions as the size rule.

### lt:field

- The field under validation must be less than the given field. The two fields must be of the same type. Strings,
  numerics, arrays, and Date are evaluated using the same conventions as the size rule.

### lte:field

- The field under validation must be less than or equal to the given field. The two fields must be of the same type.
  Strings, numerics, Date, and files are evaluated using the same conventions as the size rule.
