### Neue Tabs definieren


Die Ausgabe muss als String übergeben werden.


```php
<?php

use Drips\Debugbar\Debugbar;

Debugbar::on("create", function($debugbar){
    $buffer = new Drips\Utils\Outputbuffer;
    $buffer->start();
    phpinfo();
    $buffer->end();
    $debugbar->registerTab("phpinfo", "PHP Info", $buffer->getContent());

});
echo Debugbar::getInstance();

```
> erzeugt neuen Tab PHP Info


```php
<?php

use Drips\Debugbar\Debugbar;

Debugbar::on("create", function($debugbar){
    $debugbar->registerInfo("currentdate", date("d.m.Y"));
    $debugbar->registerInfo("currentweek", date("W"));
});

echo Debugbar::getInstance();
```

> erzeugt neuen Tab mit aktuellem Datum



```php
<?php

use Drips\Debugbar\Debugbar;

Debugbar::on("create", function($debugbar){ 
    $debugbar->appendTab("test", "<h1>Works!</h1>");
});

echo Debugbar::getInstance();
```

> appendTab: Inhalt wird an bestehende Tabs angehängt