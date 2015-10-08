При использовании orm возникают задачи нестандартного запроса.

### Создание запроса в БД для выборки количества по фильтру
Делать запрос для получения данных и потом считать - не всегда то что надо.

Вот пример создания прямого запроса для выборки количества элементов в таблице. Используются стндартные для битрикса параметры.

```php
$query = MyOrmTable::query();
$query->setFilter(['status' => self::TASK_STATUS]); // Стандартным образом указываем фильтр
$query->addSelect(new ExpressionField('CNT', 'COUNT(id)')); // Основная фишка
//echo $query->getQuery(); // Проверить
$result = $query->exec()->fetch();

return $result['CNT']; // Нужное число

```

### Пример с самостоятельным указанием сортировки - не актуально теперь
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