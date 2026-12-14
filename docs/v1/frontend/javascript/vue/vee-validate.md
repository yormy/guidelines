# Field names

Field names are in camelCase

```
const schema = {
    loginName: useField('loginName', 'required'),
    newPasswordMain: useField('newPasswordMain', 'required|min:8'),
    newPasswordConfirm: useField('newPasswordConfirm', 'required|same:newPasswordMain')
};
```

Laravel standard uses snake_case
... hmmm
laravel stays in snake !

