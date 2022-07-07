```PHP
public bool $use_session = false;
```

A CSRF check will automatically added to the form. If *use_session* is set to true, the _csrf-token_ will be stored in a session, which means a session has to be available. By default a stateless token will be used.

```PHP
$form = new Formbuilder('demoform', ['wrapper'=>'bootstrap-h-sm']);
$form->use_session = true;
```
