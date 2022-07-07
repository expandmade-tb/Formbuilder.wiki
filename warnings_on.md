```PHP
public bool $warnings_on = false;
```

Some methods are throwing warnings. This value can be set to true when you are testing / debugging.  

```PHP
$form = new Formbuilder('demoform', ['wrapper'=>'bootstrap-h-sm']);
$form->warnings_on = true;
```
