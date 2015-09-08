Задача: применить метод АПИ битрикса для инфоблоков `CIBlockElement::GetList`, но вернуть не результат запроса в базу, а подготовленный для этого SQL запрос.

Делаем так:

```php
    $element = new CIBlockElement;
    $element->strField = "ID";
    $res = $element->GetList(array(), $arElementFilter, false, false, array("ID"));
echo $res; // Напечатает SELECT ...
```

Сами битриксоиды могут использовать так:
```php

SELECT
	" . $select . "
FROM
	" . $element->sFrom . "
	INNER JOIN b_iblock_element_prop_s" . $IBLOCK_ID . " BEP ON BEP.IBLOCK_ELEMENT_ID = BE.ID
WHERE 1=1 " . $element->sWhere . "
ORDER BY
	BEP.IBLOCK_ELEMENT_ID
```
Это было замечено в умном фильтре.

Получается, что можно выбирать участки запроса для составления собственных SQL.