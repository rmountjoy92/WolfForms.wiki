WolfForms can parse a form to convert values to what you have configured for each field. Here's an example:
```python
form = {
    "test_string": 1,
    "test_int": "1",
    "test_float": "1",
    "test_list": "1,2,3",
    "test_dict": '{"hello": "world"}',
    "test_bool": "true",
}
wolf_forms.add_form(
    "test_form",
    validators=[
        {"test_string": {"type": "str"}},
        {"test_int": {"type": "int"}},
        {"test_float": {"type": "float"}},
        {"test_list": {"type": "list"}},
        {"test_dict": {"type": "dict"}},
        {"test_bool": {"type": "bool"}},
    ]
)
parsed_form = wolf_forms.parse_form(form, "test_form")
print(parsed_form['test_string'])
print(parsed_form['test_int'])
print(parsed_form['test_float'])
print(parsed_form['test_list'])
print(parsed_form['test_bool'])
```
The output of the above would be:
```python
'1'
1
1.0
[1,2,3]
{"hello": "world"}
True
```