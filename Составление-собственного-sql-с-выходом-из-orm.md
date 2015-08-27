При использовании orm возникают задачи нестандартного запроса.

Пример с самостоятельным указанием сортировки
```php
use use Rzn\Library\BitrixTrial\Main\Entity\Query;

        // Такой способ вызова списка нужен для применения сортировки для поля в нижнем регистре.
        $main_query = new Query($this->getTableClass());

        $filter = [
            'status' =>self::STATUS_READY
        ];

        $main_query->setFilter($filter);

        $query = 'SELECT * FROM ' . $this->getTableName()
            . $main_query->buildWhere()
            . ' ORDER BY `datetime_start`';
        $query .= ' LIMIT 1';
        $data = $main_query->query($query)->fetch();

```

Групповое удаление (штатно нужно сначала записи выбрать, а потом только удалить по одной):
```php
        $query = 'DELETE FROM `' . MyTable::getTableName()
            . '` WHERE `datetime` < "' . date('Y-m-d H:i:s', time() - $minute * 60) . '"';

        $connection = \Bitrix\Main\Application::getConnection();

        $result = $connection->query($query);
```