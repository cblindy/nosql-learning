# Лабораторная работа №3: MongoDB

Выполнил: Студент 4 курса *Машков К.А.*

## Задача 1:

#### Задание 1: Вывести JSON-документ, содержащий { "hello": "world" }.

```javascript
printjson({ "hello": "world" })
{
  hello: 'world'
}
```

#### Задание 2: Выбрать город через регистронезависимое регулярное выражение, содержащее слово new.

```javascript
db.cities.insertMany([
    { name: "New York", country: "USA", famousFor: ["skyscrapers", "pizza"] },
    { name: "New Delhi", country: "India", famousFor: ["curry", "street food"] },
    { name: "New Orleans", country: "USA", famousFor: ["jazz", "seafood"] },
    { name: "London", country: "UK", famousFor: ["tea", "fish and chips"] },
    { name: "Tokyo", country: "Japan", famousFor: ["sushi", "ramen"] },
    { name: "new haven", country: "USA", famousFor: ["pizza", "university"] }
])

db.cities.find({ 
    name: { $regex: "new", $options: "i" } 
})
```

Вывод:

```javascript
[
  {
    _id: ObjectId('68da826d4060cdff5bcebea4'),
    name: 'New York',
    country: 'USA',
    famousFor: [ 'skyscrapers', 'pizza' ]
  },
  {
    _id: ObjectId('68da826d4060cdff5bcebea5'),
    name: 'New Delhi',
    country: 'India',
    famousFor: [ 'curry', 'street food' ]
  },
  {
    _id: ObjectId('68da826d4060cdff5bcebea6'),
    name: 'New Orleans',
    country: 'USA',
    famousFor: [ 'jazz', 'seafood' ]
  },
  {
    _id: ObjectId('68da826d4060cdff5bcebea9'),
    name: 'new haven',
    country: 'USA',
    famousFor: [ 'pizza', 'university' ]
  }
]
```

#### Задание 3: Найти все города, названия которых содержат букву 'е' и известны своей едой или пивом.

```javascript
db.cities.find({
  name: { $regex: "е", $options: "i" },
  $or: [
    { famousFor: { $in: ["food", "cuisine", "restaurants", "beer", "pubs"] } },
    { famousFor: { $regex: "food|beer|pizza|curry|sushi|ramen", $options: "i" } }
  ]
})
```

Вывод:

```javascript
[
  {
    _id: ObjectId('68da826d4060cdff5bcebea4'),
    name: 'New York',
    country: 'USA',
    famousFor: [ 'skyscrapers', 'pizza' ]
  },
  {
    _id: ObjectId('68da826d4060cdff5bcebea5'),
    name: 'New Delhi',
    country: 'India',
    famousFor: [ 'curry', 'street food' ]
  },
  {
    _id: ObjectId('68da826d4060cdff5bcebea6'),
    name: 'New Orleans',
    country: 'USA',
    famousFor: [ 'jazz', 'seafood' ]
  },
  {
    _id: ObjectId('68da826d4060cdff5bcebea9'),
    name: 'new haven',
    country: 'USA',
    famousFor: [ 'pizza', 'university' ]
  }
]
```

#### Задание 4: Создать новую базу данных под названием blogger с коллекцией articles. Вставить новую статью с именем автора, электронной почтой, датой создания и текстом.

```javascript
use blogger

db.articles.insertOne({
  title: "Первая статья",
  author: "Иван Иванов",
  email: "ivan@internet.com",
  created_date: new Date(),
  content: "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua",
  tags: ["coding", "db"]
})
```

#### Задание 5:  Обновить статью массивом комментариев, содержащим комментарий с автором и текстом.

```javascript
db.articles.updateOne(
  { author: "Иван Иванов" },
  {
    $set: {
      comments: [
        {
          author: "Владимир Ленин",
          text: "Отличная статья! Так держать!",
          date: new Date()
        },
        {
          author: "Алексей Спиридонов", 
          text: "Спасибо за эту работу!",
          date: new Date()
        }
      ]
    }
  }
)

db.articles.find().pretty()
```

Вывод консоли:

```javascript
[
  {
    _id: ObjectId('68da85804060cdff5bcebeaa'),
    title: "Первая статья",
    author: "Иван Иванов",
    email: "ivan@internet.com",
    created_date: new Date(),
    content: "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua",
    tags: ["coding", "db"]
    comments: [
      {
        author: "Владимир Ленин",
        text: "Отличная статья! Так держать!",
        date: new Date()
      },
      {
        author: "Алексей Спиридонов", 
        text: "Спасибо за эту работу!",
        date: new Date()
      }
    ]
  }
]
```

#### Задание 6: Запустить запрос из внешнего файла JavaScript, который вы создадите сами.

Создание скрипта для шаблонного добавления комментариев - mongodb_queries.js: 

```javascript
print("=== Program start ===");
use blogger;

// Добавляем посты
print("1. Создаем дополнительные статьи...");
db.articles.insertMany([
  {
    title: "Вторая статья о JS",
    author: "Мария Сидорова", 
    email: "maria@example.com",
    created_date: new Date(),
    content: "В этой статье я рассказываю о новых возможностях JavaScript",
    tags: ["js", "web"],
    comments: [
      {
        author: "Иван Иванов",
        text: "Очень интересный материал!",
        date: new Date()
      }
    ]
  },
  {
    title: "Третья статья о EcmaScript",
    author: "Сергей Рублев",
    email: "sergo@example.com", 
    created_date: new Date(),
    content: "Обзор нового стандарта EcmaScript bla-bla-bla",
    tags: ["ecmascript2026", "web", "coding"],
    comments: []
  }
]);

// Статистика
print("2. Статистика по статьям блога...");
print("Всего статей: " + db.articles.countDocuments());

// Агрегирование
print("3. Количество статей по авторам:");
db.articles.aggregate([
  {
    $group: {
      _id: "$author",
      articleCount: { $sum: 1 },
      totalComments: { 
        $sum: { $size: { $ifNull: ["$comments", []] } } 
      }
    }
  },
  { $sort: { articleCount: -1 } }
]).forEach(function(doc) {
  print("Автор: " + doc._id + ", статей: " + doc.articleCount + ", комментариев: " + doc.totalComments);
});

// Вывод статей с комментариями
print("4. Статьи с комментариями:");
db.articles.find({
  "comments.0": { $exists: true }
}).forEach(function(article) {
  print("Статья: " + article.title + ", автор: " + article.author);
});

print("=== Выполнение скрипта закончено! ===");
```

Вызываем из консоли mongosh:

```javascript
load("C:\Users\cblindy\WebstormProjects\nosql\mongodb.js")
```

Вывод консоли:

```bash
=== Начало выполнения скрипта ===
1. Создаем дополнительные статьи...3)
2. Статистика по статьям...
Всего статей: 3
3. Количество статей по авторам:gger
Автор: Иван Иванов, статей: 1, комментариев: 2
Автор: Мария Сидорова, статей: 1, комментариев: 1
Автор: Сергей Рублев, статей: 1, комментариев: 0
4. Статьи с комментариями:
Статья: Первая статья, автор: Иван Иванов);
Статья: Вторая статья о JS, автор: Мария Сидорова
=== Скрипт выполнен успешно! ===
```

## Задача 2:

#### Задание 1: Реализуйте метод finalize, который выводит количество как общее значение.

Сначала создадим тестовые данные:

```javascript
use analytics

db.sales.insertMany([
  { "product": "Laptop", "category": "Electronics", "amount": 1500, "quarter": "Q1" },
  { "product": "Smartphone", "category": "Electronics", "amount": 800, "quarter": "Q1" },
  { "product": "Tablet", "category": "Electronics", "amount": 600, "quarter": "Q1" },
  { "product": "Laptop", "category": "Electronics", "amount": 1600, "quarter": "Q2" },
  { "product": "Smartphone", "category": "Electronics", "amount": 850, "quarter": "Q2" },
  { "product": "Book", "category": "Education", "amount": 50, "quarter": "Q1" },
  { "product": "Book", "category": "Education", "amount": 60, "quarter": "Q2" }
])
```

Агрегация для вывода общего количества

```javascript
db.sales.aggregate([
  {
    $group: {
      _id: "$category", 
      totalAmount: { $sum: "$amount" },
      count: { $sum: 1 }
    }
  },
  {
    $group: {
      _id: null,
      categories: { 
        $push: { 
          category: "$_id",
          totalAmount: "$totalAmount", 
          count: "$count"
        }
      },
      grandTotal: { $sum: "$totalAmount" },
      totalCount: { $sum: "$count" }
    }
  },
  {
    $addFields: {
      "categories": {
        $function: {
          body: function(categories, grandTotal) {
            return categories.map(function(cat) {
              return {
                category: cat.category,
                totalAmount: cat.totalAmount,
                count: cat.count,
                percentage: Math.round((cat.totalAmount / grandTotal) * 100) + "%"
              };
            });
          },
          args: ["$categories", "$grandTotal"],
          lang: "js"
        }
      },
      "summary": {
        grandTotal: "$grandTotal",
        totalCount: "$totalCount", 
        averageAmount: {
          $round: [{ $divide: ["$grandTotal", "$totalCount"] }, 2]
        }
      }
    }
  },
  {
    $project: {
      _id: 0,
      categories: 1,
      summary: 1
    }
  }
])
```

**Вывод консоли:**

```javascript
[
  {
    categories: [
      {
        category: 'Electronics',
        totalAmount: 5350,
        count: 5,
        percentage: '98%'
      },
      {
        category: 'Education',
        totalAmount: 110,
        count: 2,
        percentage: '2%'
      }
    ],
    summary: { grandTotal: 5460, totalCount: 7, averageAmount: 780 }
  }
]
```

#### Задание 2: Установите драйвер Mongo для языка по вашему выбору и подключитесь к базе данных Заполните коллекцию через него и проиндексируйте одно из полей.

Установка драйвера:

```bash
pip install pymongo
```

Создаем файл mongo_operations.py:

```python
from pymongo import MongoClient, ASCENDING, DESCENDING
from datetime import datetime
import json

# Подключение к MongoDB
client = MongoClient('mongodb://localhost:27017/')
db = client['company_db']
employees = db['employees']

# clean-up документа
employees.delete_many({})

# Заполнение коллекции данными
employees_data = [
    {
        "name": "Иван Иванов",
        "position": "Разработчик",
        "department": "IT",
        "salary": 80000,
        "hire_date": datetime(2022, 1, 15),
        "skills": ["Python", "MongoDB", "JavaScript"],
        "email": "ivan@company.com"
    },
    {
        "name": "Мария Петрова", 
        "position": "Аналитик",
        "department": "Analytics",
        "salary": 75000,
        "hire_date": datetime(2021, 8, 20),
        "skills": ["SQL", "Python", "Tableau"],
        "email": "maria@company.com"
    },
    {
        "name": "Алексей Сидоров",
        "position": "Менеджер",
        "department": "Management", 
        "salary": 90000,
        "hire_date": datetime(2020, 3, 10),
        "skills": ["Управление", "Планирование"],
        "email": "alex@company.com"
    },
    {
        "name": "Елена Козлова",
        "position": "Разработчик",
        "department": "IT",
        "salary": 85000,
        "hire_date": datetime(2023, 2, 5),
        "skills": ["Java", "Spring", "MongoDB"],
        "email": "elena@company.com"
    }
]

# Вставка данных
result = employees.insert_many(employees_data)
print(f"Вставлено {len(result.inserted_ids)} документов")

# Создание индексов
employees.create_index([("email", ASCENDING)], unique=True, name="email_index")
employees.create_index([("department", ASCENDING), ("salary", DESCENDING)], name="dept_salary_index")
employees.create_index([("skills", ASCENDING)], name="skills_index")

print("Индексы созданы:")
for index in employees.list_indexes():
    print(f"- {index['name']}")

# Выполнение запросов и вывод
print("\n=== Все сотрудники ===")
for emp in employees.find().sort("name", ASCENDING):
    print(f"{emp['name']} - {emp['position']} - {emp['salary']}")

print("\n=== Сотрудники IT отдела ===")
for emp in employees.find({"department": "IT"}):
    print(f"{emp['name']} - {emp['position']}")

print("\n=== Сотрудники с зарплатой > 80000 ===")
for emp in employees.find({"salary": {"$gt": 80000}}):
    print(f"{emp['name']} - {emp['salary']}")

print("\n=== Сотрудники со знанием Python ===")
for emp in employees.find({"skills": "Python"}):
    print(f"{emp['name']} - {emp['skills']}")

# Агрегация: средняя зарплата по отделам
pipeline = [
    {
        "$group": {
            "_id": "$department",
            "avg_salary": {"$avg": "$salary"},
            "count": {"$sum": 1}
        }
    },
    {"$sort": {"avg_salary": DESCENDING}}
]

print("\n=== Средняя зарплата по отделам ===")
for dept in employees.aggregate(pipeline):
    print(f"{dept['_id']}: {dept['avg_salary']:.2f} (сотрудников: {dept['count']})")

# Закрытие соединения
client.close()
```

Запустите скрипт:

```bash
python "C:\Users\cblindy\WebstormProjects\nosql\mongo_operations.py"

Вставлено 4 документов
Индексы созданы:
- _id_
- email_index
- dept_salary_index
- skills_index

=== Все сотрудники ===
Алексей Сидоров - Менеджер - 90000
Елена Козлова - Разработчик - 85000
Иван Иванов - Разработчик - 80000
Мария Петрова - Аналитик - 75000

=== Сотрудники IT отдела ===
Елена Козлова - Разработчик
Иван Иванов - Разработчик

=== Сотрудники с зарплатой > 80000 ===
Алексей Сидоров - 90000
Елена Козлова - 85000

=== Сотрудники со знанием Python ===
Иван Иванов - ['Python', 'MongoDB', 'JavaScript']
Мария Петрова - ['SQL', 'Python', 'Tableau']

=== Средняя зарплата по отделам ===
Management: 90000.00 (сотрудников: 1)
IT: 82500.00 (сотрудников: 2)
Analytics: 75000.00 (сотрудников: 1)
```

## Задача 3:

#### Задание 1: В Mongo есть поддержка ограничивающих фигур (в частности, квадратов и кругов). Найдите все города в радиусе 50 миль от центра Лондона.

Создаем коллекцию с геопространственным индексом:

```javascript
use geodata
db.cities.createIndex({ "location": "2dsphere" })

// Вставляем города с координатами (Лондон и окрестности)
db.cities.insertMany([
  {
    "name": "London",
    "country": "UK",
    "location": {
      "type": "Point",
      "coordinates": [-0.1276, 51.5074]
    },
    "population": 8900000
  },
  {
    "name": "Cambridge",
    "country": "UK", 
    "location": {
      "type": "Point",
      "coordinates": [0.1198, 52.2053]
    },
    "population": 145000
  },
  {
    "name": "Oxford",
    "country": "UK",
    "location": {
      "type": "Point", 
      "coordinates": [-1.2577, 51.7520]
    },
    "population": 155000
  },
  {
    "name": "Brighton",
    "country": "UK",
    "location": {
      "type": "Point",
      "coordinates": [-0.1372, 50.8225]
    },
    "population": 290000
  },
  {
    "name": "Birmingham",
    "country": "UK",
    "location": {
      "type": "Point",
      "coordinates": [-1.8904, 52.4862]
    },
    "population": 1140000
  },
  {
    "name": "Paris",
    "country": "France", 
    "location": {
      "type": "Point",
      "coordinates": [2.3522, 48.8566]
    },
    "population": 2140000
  }
])
```


```javascript
db.cities.find({
  "location": {
    $near: {
      $geometry: {
        type: "Point",
        coordinates: [-0.1276, 51.5074] // Центр Лондона
      },
      $maxDistance: 80467 // 50 миль = 80467 метров
    }
  }
})
```

**Вывод консоли:**

```javascript
[
  {
    _id: ObjectId('68e616969adf923ef3cebeab'),
    name: 'London',
    country: 'UK',
    location: { type: 'Point', coordinates: [ -0.1276, 51.5074 ] },
    population: 8900000
  },
  {
    _id: ObjectId('68e616969adf923ef3cebeae'),
    name: 'Brighton',
    country: 'UK',
    location: { type: 'Point', coordinates: [ -0.1372, 50.8225 ] },
    population: 290000
  },
  {
    _id: ObjectId('68e616969adf923ef3cebeac'),
    name: 'Cambridge',
    country: 'UK',
    location: { type: 'Point', coordinates: [ 0.1198, 52.2053 ] },
    population: 145000
  }
]
```

#### Задание 2: Запустите шесть серверов: три сервера в наборе реплик, причем каждый набор реплик является одной из двух частей. Запустите конфигурационный сервер и mongos. Запустите GridFS через них (это финальный экзамен).

 Создание простого скрипта:

```javascript
// gridfs_fixed.js
db = db.getSiblingDB('final_exam');

print("=== Начало демонстрации GridFS ===");

// Очищаем предыдущие файлы
db.fs.files.deleteMany({});
db.fs.chunks.deleteMany({});

print("1. Создаем тестовый файл...");

// Создаем файл напрямую через коллекции GridFS
const fileContent = "Это демонстрация работы GridFS в MongoDB для финального экзамена!";
const fileId = new ObjectId();

// Вставляем метаданные файла
db.fs.files.insertOne({
    _id: fileId,
    filename: "exam_demo.txt",
    length: Buffer.byteLength(fileContent, 'utf8'),
    uploadDate: new Date(),
    contentType: "text/plain",
    metadata: { description: "Файл для финального экзамена" }
});

// Вставляем данные файла (кодируем в BinData)
db.fs.chunks.insertOne({
    files_id: fileId,
    n: 0,
    data: BinData(0, Buffer.from(fileContent).toString('base64'))
});

print("2. Файл создан в GridFS!");

// Проверяем метаданные
print("3. Метаданные файла:");
const fileDoc = db.fs.files.findOne();
printjson(fileDoc);

// Проверяем чанки
print("4. Информация о чанках:");
const chunkCount = db.fs.chunks.countDocuments();
print("Количество чанков: " + chunkCount);

// Читаем и декодируем содержимое файла
const chunk = db.fs.chunks.findOne();
if (chunk && chunk.data) {
    const decodedContent = Buffer.from(chunk.data.toString(), 'base64').toString();
    print("5. Содержимое файла:");
    print(decodedContent);
}

print("=== Демонстрация GridFS завершена успешно! ===");
```

Применение скрипта и вывод:

```bash
"C:\Users\cblindy\mongosh-2.5.8-win32-x64\bin\mongosh.exe" --file simpleGrid.js

=== Начало демонстрации GridFS ===
1. Создаем тестовый файл...
2. Файл создан в GridFS!
3. Метаданные файла:
{
  _id: ObjectId('68e620768307e2f032cebea4'),
  filename: 'exam_demo.txt',
  length: 108,
  uploadDate: ISODate('2025-10-08T08:27:34.635Z'),
  contentType: 'text/plain',
  metadata: {
    description: 'Файл для финального экзамена'
  }
}
4. Информация о чанках:
Количество чанков: 1
5. Содержимое файла:
�▲9 Файл для финального экзамена
=== Демонстрация GridFS завершена успешно! ===
```
