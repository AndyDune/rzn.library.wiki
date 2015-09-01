### Создание таблицы, если ее нет
```php
        $db = Bitrix\Main\Application::getConnection();
        $sql = 'SHOW TABLES FROM ' . $db->getDatabase() . ' LIKE "table_name"';
        $res = $db->query($sql)->fetch();
        if ($res and count($res)) {
            return;
        }
        $sql = '
        CREATE TABLE `table_name` 
                ...
        ';
        $db->query($sql);
```
### Добавление строкового свойства или обновление
```php
        $config = Registry::getServiceManager()->get('config');
        $iblock = $config['infoblocks']['ids']['catalog'];

        $props = [
            "PROPERTY_TYPE" => "S",
            "NAME" => "Категория",
            "LIST_TYPE" => "",
            'SMART_FILTER' => 'Y',
            'FILTRABLE' => 'Y',
            'CODE' => 'CATEGORY',
            "ACTIVE" => "Y",
            "SORT" => "165",
            "IBLOCK_ID" => $iblock
        ];

        $helper = new IblockHelper();
        $result = $helper->updateProperty($iblock , 'CATEGORY', $props);
        if (!$result) {
            $helper->addPropertyIfNotExists($iblock, $props);
        }
```
### Добавление свойства типа список и одного варианта, если нет вообще вариантов

Здесь допустим повторный запуск - ничего страшного не произойдет. Новые варианты не будут созданы.
```php
    public function up(){
        $config = Registry::getServiceManager()->get('config');

        $iblock = $config['infoblocks']['ids']['shops'];

        $props = [
            "PROPERTY_TYPE" => "L",
            "NAME" => "Включен",
            "LIST_TYPE" => "C", // Чекбокс
            'SMART_FILTER' => 'N',
            'FILTRABLE' => 'Y',
            'CODE' => 'is_on',
            "ACTIVE" => "Y",
            "SORT" => "100",
            "IBLOCK_ID" => $iblock
        ];

        $helper = new IblockHelper();
        $result = $helper->updateProperty($iblock , 'is_on', $props);
        if (!$result) {
            $helper->addPropertyIfNotExists($iblock, $props);
        }
        $id = $helper->getPropertyId($iblock, 'is_on');
        $ibpenum = new CIBlockPropertyEnum();
        if ($ibpenum->GetList([], ['PROPERTY_ID' => $id])->Fetch()) {
            return true;
        }
        $ibpenum->Add(
            [
                'PROPERTY_ID' => $id,
                'VALUE' => 'Да',
                'XML_ID' => 'Y',
                'EXTERNAL_ID' => 'Y',
                'DEF' => 'N',
                'SORT' => 100
            ]
        );
    }

```