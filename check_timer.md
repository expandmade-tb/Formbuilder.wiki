```PHP
public int $check_timer = 0;
```

This property determines the time, in seconds, between entering form data and submitting the form. If the given time has not been reached, the form validation will always return false, asuming it is a bot because a user cannot enter data in that short time. Setting this property to zero no check will be made.

```PHP
$form = new Formbuilder('demoform', ['wrapper'=>'bootstrap-h-sm']);
$form->check_timer = 3;
```
