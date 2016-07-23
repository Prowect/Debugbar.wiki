### Tabs überprüfen
```php
<?php

    $tabs = $debugbar->getTabs();
    foreach($tabs as $tab){
        var_dump($tab);
    }
```
>  gibt alle registrierten Tabs aus



```php
<?php

$tab = $debugbar->getTabTitle("test");
var_dump($tab);
```
>  überprüft, ob der Tab bereits registriert wurde und gibt den Namen aus


```php
<?php

$tab = $debugbar->getTabContent("test");
var_dump($tab);

```
>  überprüft, ob der Tab bereits registriert wurde und gibt den Inhalt aus


```php
<?php

if($debugbar->hasTabs()){
 // Es sind bereits Tabs registriert
} else {
 // Es sind noch keine Tabs registriert
}
```
>  Überprüft, ob bereits Tabs registriert wurden

```php
<?php

if($debugbar->hasTab($name)){
 // Dieser Tab wurde bereits registriert
} else {
 // Dieser Tab wurde noch nicht registriert
}
```
>  überprüft, ob ausgewählter Tab bereits registriert wurde