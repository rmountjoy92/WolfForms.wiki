To prevent CSRF attacks, you can enable CSRF protection in your form validation. The `generate_csrf` method of the WolfForms class returns a CSRF token with a set expiration time. By default, CSRF tokens created by `generate_csrf` are valid for 10 minutes, this can be changed for all forms when initializing WolfForms, or for each token created by `generate_csrf`.

### Providing Tokens
---

If you are using Flask, WolfForms provides a context processor for use in your templates. In your template, you can simply use:
```html
<form>
    {{ wf_csrf_token }}
</form>
```
this will create a new token with the class's default ttl.

---


If you want to control the expiration duration of a token in your template, you can do:
```html
<form>
    <input name="csrf_token" value="{{ wolf_forms.generate_csrf(ttl=1) }}" style="display: none">
</form>
```
`ttl` being number of seconds before expiration. For this method, don't forget to pass your `wolf_forms` object into your template.

---

To change the expiration duration of your tokens for all forms, when you initialize WolfForms:
```python
wolf_forms = WolfForms(app, csrf_ttl=1)
```
this would set a ttl for all of your tokens for 1 second. The tokens would expire and validation would fail after 1 second of the token being generated.

---

### Validating tokens
---
CSRF validation is checked automatically if `validate` is called like so:
```python
token = wolf_forms.generate_csrf()
form = {"csrf_token": token}
response = wolf_forms.validate(form, None, csrf=True)
print(response)
```
You can check it manually like so:
```python
token = wolf_forms.generate_csrf()
if wolf_forms.validate_token(token):
    print('Valid')
else:
    print('Not Valid')
```