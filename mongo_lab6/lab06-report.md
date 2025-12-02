# Лабораторна робота 6 Робота з СУБД MongoDB та реалізація операцій

## Загальна інформація

**Здобувач освіти:** Кондратюк Орест Юрійович
**Група:** [32]
**Обраний рівень складності:** [1-2]


## Виконання завдань


## I. Рівень 1: Базові Операції та Індексування
## 1. Створити базу даних library з колекціями books, authors, users.


Були створені три основні колекції:

* **`authors`**
* **`books`**
* **`users`**

authors:

```
[
  {"_id": 1, "name": "Тарас Шевченко", "birth_year": 1814, "nationality": "український"},
  {"_id": 2, "name": "Леся Українка", "birth_year": 1871, "nationality": "українська"},
  {"_id": 3, "name": "Іван Франко", "birth_year": 1856, "nationality": "український"},
  {"_id": 4, "name": "Михайло Коцюбинський", "birth_year": 1864, "nationality": "український"},
  {"_id": 5, "name": "Панас Мирний", "birth_year": 1849, "nationality": "український"},
  {"_id": 6, "name": "Григорій Квітка-Основ'яненко", "birth_year": 1778, "nationality": "український"},
  {"_id": 7, "name": "Василь Стефаник", "birth_year": 1871, "nationality": "український"},
  {"_id": 8, "name": "Ольга Кобилянська", "birth_year": 1863, "nationality": "українська"},
  {"_id": 9, "name": "Джордж Орвелл", "birth_year": 1903, "nationality": "британський"},
  {"_id": 10, "name": "М. Булгаков", "birth_year": 1891, "nationality": "російський"}
]
```
![скріншот](<screenshots/Колекція авторів.png>)


books:

```
[
  {"title": "Кобзар", "author_id": 1, "publication_year": 1840, "pages": 238, "genres": ["поезія", "романтизм"], "available": true, "ratings": [5, 4, 5]},
  {"title": "Лісова пісня", "author_id": 2, "publication_year": 1911, "pages": 128, "genres": ["драма", "феєрія"], "available": true, "ratings": [5, 5, 4]},
  {"title": "Захар Беркут", "author_id": 3, "publication_year": 1883, "pages": 256, "genres": ["роман", "історична проза"], "available": false, "ratings": [4, 5]},
  {"title": "Тіні забутих предків", "author_id": 4, "publication_year": 1911, "pages": 96, "genres": ["повість", "модернізм"], "available": true, "ratings": [5]},
  {"title": "Хіба ревуть воли...", "author_id": 5, "publication_year": 1880, "pages": 384, "genres": ["роман", "реалізм"], "available": true, "ratings": [4, 4, 5, 3]},
  {"title": "Каменярі", "author_id": 3, "publication_year": 1878, "pages": 64, "genres": ["поезія", "реалізм"], "available": true, "ratings": [3, 4]},
  {"title": "Конотопська відьма", "author_id": 6, "publication_year": 1837, "pages": 112, "genres": ["повість", "містика"], "available": false, "ratings": [5, 4]},
  {"title": "Камінний хрест", "author_id": 7, "publication_year": 1900, "pages": 48, "genres": ["новела", "реалізм"], "available": true, "ratings": [4, 5, 4]},
  {"title": "Земля", "author_id": 8, "publication_year": 1902, "pages": 300, "genres": ["роман", "модернізм"], "available": true, "ratings": [5]},
  {"title": "1984", "author_id": 9, "publication_year": 1949, "pages": 328, "genres": ["антиутопія", "роман"], "available": true, "ratings": [5, 5, 5, 5]}
]
```
![скріншот](<screenshots/колекція книг.png>)

users: 

```
[
  {
    "username": "ivan_p",
    "registration_date": { "$date": "2024-01-15T00:00:00.000Z" },
    "contact": { "email": "ivan@lib.ua", "phone": "098-111-11-11" },
    "status": "active"
  },
  {
    "username": "maria_k",
    "registration_date": { "$date": "2024-02-20T00:00:00.000Z" },
    "contact": { "email": "maria@lib.ua" },
    "status": "active"
  },
  {
    "username": "oleksandr_s",
    "registration_date": { "$date": "2024-03-10T00:00:00.000Z" },
    "contact": { "email": "olex@lib.ua" },
    "status": "active"
  },
  {
    "username": "anna_m",
    "registration_date": { "$date": "2023-11-05T00:00:00.000Z" },
    "contact": { "email": "anna@lib.ua" },
    "status": "active"
  },
  {
    "username": "dmytro_b",
    "registration_date": { "$date": "2024-01-28T00:00:00.000Z" },
    "contact": { "email": "dmytro@lib.ua", "phone": "093-555-55-55" },
    "status": "suspended"
  },
  {
    "username": "vika_t",
    "registration_date": { "$date": "2024-04-01T00:00:00.000Z" },
    "contact": { "email": "vika@lib.ua" },
    "status": "active"
  },
  {
    "username": "serhiy_l",
    "registration_date": { "$date": "2023-10-01T00:00:00.000Z" },
    "contact": { "email": "serhiy@lib.ua" },
    "status": "active"
  },
  {
    "username": "olena_z",
    "registration_date": { "$date": "2024-05-15T00:00:00.000Z" },
    "contact": { "email": "olena@lib.ua" },
    "status": "active"
  },
  {
    "username": "petro_v",
    "registration_date": { "$date": "2024-06-25T00:00:00.000Z" },
    "contact": { "email": "petro@lib.ua" },
    "status": "inactive"
  },
  {
    "username": "nataliya_r",
    "registration_date": { "$date": "2024-07-01T00:00:00.000Z" },
    "contact": { "email": "nataliya@lib.ua" },
    "status": "active"
  }
]
```
![скріншот](<screenshots/колекція користувачів.png>)


## 2. Виконати базові CRUD операції:
* **`Вставка одного та багатьох документів`**
* **`Пошук документів з різними умовами (рівність, порівняння, логічні оператори)`**
* **`Оновлення полів документів`**
* **`Видалення документів за умовами`**

Вставка одного документа:
![скріншот](<screenshots/вставка одного документа.png>)

```
{
  "title": "Майстер і Маргарита",
  "author_id": 10,
  "publication_year": 1967,
  "pages": 480,
  "genres": ["роман", "містика", "сатира"],
  "available": true
}
```

Оновлення одного документа:
![скріншот](<screenshots/Оновлення одного документа.png>)

Оновлення багатьох документів:
![скріншот](<screenshots/Оновлення багатьох документів.png>)

Пошук(Рівність)
![скріншот](<screenshots/Пошук (Рівність).png>)

```
{"available": false}
```
Пошук(Порівняння):
![скріншот](<screenshots/Пошук (Порівняння).png>)

```
{"pages": {"$gt": 200}}
```

Пошук(Логічний):
![скріншот](<screenshots/Пошук (Логічний $or).png>)

```
{"$or": [{"genres": "поезія"}, {"publication\_year": 1911}]}
```

Видалення одного документа:
![скріншот](<screenshots/Видалення одного документа.png>)

Видалення багатьох документів:
![скріншот](<screenshots/Видалення багатьох документів.png>)

Оновлення одного документа:
![скріншот](<screenshots/Оновлення одного документа.png>)

Оновлення багатьох документів:
![скріншот](<screenshots/Оновлення багатьох документів.png>)

```
{"$set": {"category": "Класика XIX століття"}}
```


## 3. Створити три різних індекси для оптимізації пошуку

Перший:
![скріншот](<screenshots/Створення індексів.png>)

Другий(Compound)
![скріншот](<screenshots/Створення другого індекса(складений).png>)

Текстовий індекс:
![скріншот](<screenshots/Створення текстового індекса.png>)

### 4. Аналіз Швидкості Запитів

Без індекса:
![скріншот](<screenshots/без індекса.png>)

З індексом:
![скріншот](<screenshots/З індексом.png>)

| **З Індексом** | **`IXSCAN`** (Index Scan) | 1 | MongoDB використовує індекс для миттєвого пошуку. |

| **Без Індексу** | **`COLLSCAN`** (Collection Scan) | 9 (всі документи) | MongoDB сканує всю колекцію, що є повільним. |


## II. Рівень 2: Складні Запити та Агрегаційний Pipeline
### 5. Реалізувати складні запити з використанням операторів $and, $or, $in, $regex

Оператори $and, $or:
![скріншот](<screenshots/оператори $or та $and.png>)

```
{"$and": [{"available": true}, {"$or": [{"genres": "роман"}, {"publication_year": {"$gt": 1940}}]}]}
```

Оператор $regex:
![скріншот](<screenshots/оператор $regex .png>)

```
{"title": {"$regex": "^Коб", "$options": "i"}}
```

Оператор $in:
![скріншот](<screenshots/оператор  $in.png>)

```
{"publication_year": {"$in": [1840, 1911]}}
```

### 6. Виконати агрегаційні запити з використанням pipeline:
* **`Підрахунок кількості документів за категоріями`**
* **`Обчислення середніх значень`**
* **`Групування та сортування результатів`**

1. Розгортання масиву ratings:
![скріншот](<screenshots/Розгортання масиву ratings.png>)

```
{ "path": "$ratings" }
```

2. Групування та Обчислення:
![скріншот](<screenshots/Групування та обчислення.png>)

```
{
  "_id": "$author_id",
  "avg_rating": { "$avg": "$ratings" },
  "total_ratings_count": { "$sum": 1 }
}
```

3. Сортування:
![скріншот](<screenshots/Сортування.png>)

```
{ "avg_rating": -1 }
```

### 7. Використати оператор $lookup для об'єднання даних з різних колекцій (аналог JOIN)

1. Об'єднання Колекцій:
![скріншот](<screenshots/об'єднання .png>)

```
{
  "from": "authors",
  "localField": "author_id",
  "foreignField": "_id",
  "as": "author_details"
}
```

2. Розгортання:
![скріншот](<screenshots/Розгортання.png>)

```
{
  "path": "$author_details"
}
```

3. Проєкція:
![скріншот](<screenshots/Проєкція.png>)

```
{
  "_id": 0,
  "book_title": "$title",
  "author_name": "$author_details.name",
  "publication_year": 1
}
```

### 8. Створити представлення (view) для часто використовуваних запитів

Логіка View:
![скріншот](<screenshots/логіка View_1.png>)
![скріншот](<screenshots/логіка View_2.png>)

```
[
  { "$match": { "publication_year": { "$gt": 1900 } } },
  { "$sort": { "publication_year": -1 } }
]
```


**Висновок**:
Лабораторна робота підтвердила успішне засвоєння основ роботи з MongoDB та її інструментарієм.









