Im Folgenden wird die Verwendung von Tabs und Infos beschrieben

## Verwendung

```php
<?php

include("vendor/autoload.php");

use Drips\Debugbar\Debugbar;

Debugbar::on("create", function($debugbar){
    $debugbar->registerTab("test", "TestTab", "<h1>Works!</h1>");
    $debugbar->registerTab("test2", "2. Tab", "<h1>Works ebenso!</h1>");
    $debugbar->registerInfo("currentdate", date("d.m.Y"));
});
echo Debugbar::getInstance();

```

## Tabs
+ [Tabs registrieren](Tabs registrieren)
+ [Tabs umbenennen](Tabs umbenennen)
+ [Tabs überprüfen](Tabs überprüfen)

## Infos
+ [Infos registrieren](Infos registrieren)
+ [Infos umbenennen](Infos umbenennen)
+ [Infos überprüfen](Infos überprüfen)