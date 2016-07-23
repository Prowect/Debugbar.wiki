### Infos registrieren

```php
<?php

Debugbar::on("create", function($debugbar){
    $debugbar->registerInfo("currentdate", date("d.m.Y"));
});

echo Debugbar::getInstance();
```
> erzeugt neue Info mit aktuellem Datum