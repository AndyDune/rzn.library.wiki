## Подготовка даты для вставки в базу
echo Date($DB->DateFormatToPHP(CLang::GetDateFormat("FULL")), time());
Замечено в коде для заказов (модуль sale)