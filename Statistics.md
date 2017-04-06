Перед использование API, пожалуйста, ознакомьтесь с [правилами](https://github.com/DmytryiStriletskyi/Rutetider/wiki/Rutetider-API#%D0%9F%D1%80%D0%B0%D0%B2%D0%B8%D0%BB%D0%B0-%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F-%D1%84%D1%80%D0%B5%D0%B9%D0%BC%D0%B2%D0%BE%D1%80%D0%BA%D0%B0).

Ниже представлены таблицы, разделенные на четыре колонки, первая пара из которых относится к REST-API (метод и путь), вторая к Python-библиотеке (класс и метод класса).

Параметр «point», который вы встретите в дальнейшем, это произвольное текстовое значение,
передавать на месте которого необходимо какое-либо действие. Например, если вы хотите, чтобы
велась статистика по факультетам, то используйте метод добавления статистики и передавайте на место
этой переменной что-то вроде 'faculty', в итоге по этому же значению вы эту статистику и получите.

## **create_statistics**

Используйте этот метод для инициализации таблици для статистики, использовать данный метод в Python-библиотеке не обязательно, при создании объекта класса таблица создается автоматически.

 method| url | class | method
 --------    | ----------------- | --------    | -----------------
 POST | statistics/ | Statistics | create_statistics()

**Parameters:** database_url

***

## **clear_statistics**

Используйте данный метод для полного очищения таблицы.

 method| url | class | method
 --------    | ----------------- | --------    | -----------------
 DELETE | statistics/clear_statistics | Statistics | clear_statistics()

**Parameters:** database_url

***

## **add_statistics**

Используйте данный метод для добавления статистики.

 method| url | class | method
 --------    | ----------------- | --------    | -----------------
 PUT | statistics/add_statistics | Statistics | add_statistics()

**Parameters:** database_url, user_id, point, date

***

## **get_statistics_general**

Используйте данный метод для получения общей статистики вашего приложения.

 method| url | class | method
 --------    | ----------------- | --------    | -----------------
 POST | statistics/get_statistics_general | Statistics | get_statistics_general()

**Parameters:** database_url

***

## **get_statistics_counts**

Используйте данный метод для получения количества записанных вами point`ов в соответстии к каждому типу (например, для факультета, курса и подписки).

 method| url | class | method
 --------    | ----------------- | --------    | -----------------
 POST | statistics/get_statistics_counts | Statistics | get_statistics_counts()

**Parameters:** database_url

***

## **get_statistics_between_dates**

Используйте данный метод для получения статистики за определенный период (от и до какого-то дня).

 method| url | class | method
 --------    | ----------------- | --------    | -----------------
 POST | statistics/get_statistics_between_dates | Statistics | get_statistics_between_dates()

**Parameters:** database_url, date_from, date_from

***

## **get_statistics_by_point**

Используйте данный метод для получения статистики по определенному point`у.

 method| url | class | method
 --------    | ----------------- | --------    | -----------------
 POST | statistics/get_statistics_by_point | Statistics | get_statistics_by_point()

**Parameters:** database_url, point

***

## **point_between_dates**

Используйте данный метод для получения статистики по определенному point`у в определенный период (от и до какого-то дня).

 method| url | class | method
 --------    | ----------------- | --------    | -----------------
 POST | statistics/point_between_dates | Statistics | point_between_dates()

**Parameters:** database_url, point, date_from, date_to

***