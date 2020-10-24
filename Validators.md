A validator is a dict that is used for validating a single field in a form. It's structure is:
```python
{"<field name>": {"<validator function>": "<validator function value>"}}
```
`<field name>` being the field in the form you are checking, `<validator function>` being the [validator function](https://github.com/rmountjoy92/WolfForms/wiki/Validator-Functions), and `<validator function value>` being the value to pass to the the validator function. You can pass in any number of `<validator function>`:`<validator function value>` pairs as you wish.

For example:
```python
{"test_string": {"type": "str", "required": True}}
```
would check `test_string` in your form using the `type` validator function and providing the validator function value of `"str"`, it would also check `test_string` in your form using the `required` validator function and providing the validator function value of `True`. See [validator functions](https://github.com/rmountjoy92/WolfForms/wiki/Validator-Functions) for more info.