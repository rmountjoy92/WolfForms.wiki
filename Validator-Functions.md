### Validator Functions
---

#### required
Check if the field has a value with length greater than 1.
> validator function: "required"

> validator function value: (bool) Options: True, False

Example:
```python
{"<field name>": {"required": True}}
```
---
#### type
Check if the field is a given data type. **Note:** this validator function will pretty much always fail unless you use `parse_form`. See [Form Parsing](https://github.com/rmountjoy92/WolfForms/wiki/Form-Parsing) for more details.
> validator function: "type"

> validator function value: (str) Options: "str", "int", "float", "list", "dict", "bool", "email"

Example:
```python
{"<field name>": {"type": "str"}}
```
---
#### regex_search
Check if the field passes a regular expression.
> validator function: "regex_search"

> validator function value: (str) regular expression

Example:
```python
{"<field name>": {"regex_search": r"^[a-z0-9]+[\._]?[a-z0-9]+[@]\w+[.]\w{2,3}$"}}
```
---
#### min_length
Check if the field has at least n length.
> validator function: "min_length"

> validator function value: (int) min number of chars

Example:
```python
{"<field name>": {"min_length": 8}}
```
---
#### max_length
Check if the field has less than n length.
> validator function: "max_length"

> validator function value: (int) max number of chars

Example:
```python
{"<field name>": {"max_length": 8}}
```
---
#### expression
Check if the field passes a boolean expression, the field's value can be accessed as `field_value` in your expression.
> validator function: "expression"

> validator function value: (str) boolean expression

Example:
```python
{"<field name>": {"expression": "field_value in [1,2,3]"}}
```
---
### Custom Validator Functions
---
Example:
```python
from wolf_forms import WolfForms, custom_validate_function, Response, Error

@custom_validate_function(WolfForms)
def is_groovy(form, response, field_name, validate_function, value):
    response = Response()
    field_value = form.get(field_name)
    if "groovy" not in field_value and value is True:
        response.valid = False
        response.errors.append(
            Error(
                "Value is not groovy",
                field_name=field_name,
                validate_function=validate_function,
                value=value,
            )
        )
    return response
```
Now you can make a validator like:
```python
{"<field name>": {"is_groovy": True}}
```