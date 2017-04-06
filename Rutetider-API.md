# **Rutetider API**

В зависимости от выбора технологий, языка программирования, сервера и прочих параметров, вам будет ноебходимо выбрать для себя — с каким интерфейсом вы будете работать, они отличаются в зависимости от направления. 
Примеры кода вы уже видели [здесь](https://github.com/DmytryiStriletskyi/Rutetider/wiki/%D0%9A%D0%BE%D0%BC%D0%BF%D0%BE%D0%BD%D0%B5%D0%BD%D1%82%D1%8B-%D1%81%D1%82%D1%80%D1%83%D0%BA%D1%82%D1%83%D1%80%D1%8B).



## **Python**

Данный путь подойдет разработчикам, которые имеют возможность работать с Python-библиотекой напрямую, например,
Telegram-Bot. Библиотека доступна по ссылке - [«Rutetider API wrapper»](https://pypi.python.org/pypi).

```python
from rutetider import Timetable

timetable = Timetable(database_url)
timetable.add_lesson('IT', '3', 'PD-31', '18.10', 'Программирование', 
                     '451', '2', 'Шевченко Т.Г.')
# params: faculty, course, group_name, lesson_date, lesson_title, 
#         lesson_classroom, lesson_order, lesson_teacher
```

## **REST-API**

Пример на Objective-C.
```objective-c
@IBAction func subscribeAction(_ sender: Any) {
        let headers = ["content-type": "application/x-www-form-urlencoded"]
        
        let postData = NSMutableData(data: "url=\(databaseURL)".data(using: .utf8)!)
        postData.append("&faculty=IT".data(using: .utf8)!)
        postData.append("&course=3".data(using: .utf8)!)
        postData.append("&group_name=PD-31".data(using: .utf8)!)
        postData.append("&lesson_date=18.10".data(using: .utf8)!)
        postData.append("&lesson_title=Программирование".data(using: .utf8)!)
        postData.append("&lesson_classroom=451".data(using: .utf8)!)
        postData.append("&lesson_order=2".data(using: .utf8)!)
        postData.append("&lesson_teacher=Шевченко Т.Г.".data(using: .utf8)!)

        let request = NSMutableURLRequest(url: NSURL(string: "\(apiURL)/timetable/add_lesson")! as URL,
                                          cachePolicy: .useProtocolCachePolicy,
                                          timeoutInterval: 10.0)
        request.httpMethod = "PUT"
        request.allHTTPHeaderFields = headers
        request.httpBody = postData as Data
        
        let session = URLSession.shared
        let dataTask = session.dataTask(with: request as URLRequest, completionHandler: { (data, response, error) -> Void in
            if (error != nil) {
                print(error)
            } else {
                let httpResponse = response as? HTTPURLResponse
                print(httpResponse)
            }
        })
        
        dataTask.resume()
    }
```

Пример на Python.
```python

r = requests.put('http://api.rutetiderframework.com/timetable/add_lesson', data=json.dumps({
	'url': database_url, 'faculty': 'IT', 'course': '3', 'group_name': 'PD-31,
        'lesson_date': '18.10', 'lesson_title': 'Программирование',
        'lesson_classroom': '451', 'lesson_order': '2', 'lesson_teacher': 'Шевченко Т.Г.'}), 
        headers={'content-type': 'application/json'})
```

Вы можете обратить внимание, что отличий в методах почти нет, за исключением подхода программирования, то есть название функции и аргументов через библиотеку соотвествует пути и параметрам в запросе.

## **Правила использования фреймворка**

1. Запрос к REST-API всегда требует параметр «database_url», работа через Python-библиотеку — только при инициализации объекта.
2. Ответ на метод всегда в формате **JSON**.
3. Обращаться к АПИ необходимо по заданому пути:
```
http://api.rutetiderframework.com
```

То есть, если вы хотите использовать метод «add_lesson», в документации сказано, что к которому надо прописывать «/timetable/add_lesson», у вас должно получиться следующее.
```
http://api.rutetiderframework.com/timetable/add_lesson
```
4. Вы можете заносить даты (и время) только в строковом формате (ничего не мешает вам заносить строковый объект формата даты, а потом конвертировать), но давайте согласуемся, что отмечать только дату будем в таком виде — "26.04.2017" (день.месяц.год).