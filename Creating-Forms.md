Forms are a collection of [validators](https://github.com/rmountjoy92/WolfForms/wiki/Validators) that can be used to validate a form. Forms are added to your `wolf_forms` instance using `wolf_forms.add_form`. The form must be added to the instance before it can be used by `validate`. To add a form, do like so:
```python
wolf_forms.add_form(
    "test_form",
    validators=[
        {'test_string': {"type": "str", "required": True}},
        {'test_int': {"type": "int", "required": True}},
    ]
)
```
See [validators](https://github.com/rmountjoy92/WolfForms/wiki/Validators) for setting up your validators for the form fields.