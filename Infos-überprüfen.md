### Infos überprüfen
```php
<?php

$infos = $debugbar->getInfos();
foreach($infos as $info){
    var_dump($info);
}
```
>  gibt alle registrieren Infos aus


```php
<?php

$info = $debugbar->getInfo("currentdate");
var_dump($info);
```
>  überprüft, ob Info bereits registriert wurde und gibt den Namen aus



```php
<?php

if($debugbar->hasInfo($name)){
 // Diese Info wurde bereits registriert
} else {
 // Diese Info wurde noch nicht registriert
}
```
>  Überprüft, ob ausgewählter Info bereits registriert wurde


```php
<?php

if($debugbar->hasInfos()){
 // Es sind bereits Infos registriert
} else {
 // Es sind noch keine Infos registriert
}
```
>  Überprüft, ob bereits Infos registriert wurden