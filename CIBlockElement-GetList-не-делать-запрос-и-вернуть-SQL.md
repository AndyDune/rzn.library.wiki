Задача: применить метод АПИ битрикса для инфоблоков `CIBlockElement::GetList`, но вернуть не результат запроса в базу, а подготовленный для этого SQL запрос.

Делаем так:

```php
$elem = new CIBlockElement();
$elem->strField = true;
$res = $elem->GetList([], ['IBLOCK_ID' => 3], ['PROPERTY_cucumber'], fasle, ['PROPERTY_cucumber']);
echo $res; // Напечатает SELECT ...
```