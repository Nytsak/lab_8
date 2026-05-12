# 📚 Library API Mock (Lab 8 – Stoplight Prism)

## 🚀 Опис

У цій лабораторній роботі реалізовано **mock API для бібліотеки** з використанням **Stoplight Prism**.

Mock API дозволяє тестувати клієнт або інші сервіси **без реального бекенду**, використовуючи OpenAPI специфікацію.

---

## ⚙️ Технології

* 🐍 Python (FastAPI — основний API)
* ⚡ Stoplight Prism (Mock API)
* 🐘 PostgreSQL
* 🔴 Redis
* 🐳 Docker & Docker Compose

---

## 🧠 Що реалізовано

* OpenAPI специфікація (`openapi.yaml`)
* Mock API через Prism
* Docker Compose для запуску всіх сервісів
* Паралельна робота:

  * реального API
  * mock API

---

## 📂 Структура проєкту

```
project/
│
├── app/                 # основний API (FastAPI)
├── prism/
│   └── openapi.yaml     # OpenAPI специфікація
├── docker-compose.yml
├── Dockerfile
└── README.md
```

---

## 🐳 Запуск проєкту

### 1. Клонування:

```bash
git clone https://github.com/<your-username>/lab_8.git
cd lab_8
```

---

### 2. Запуск Docker:

```bash
docker-compose up -d --build
```

---

## 🌐 Доступ до сервісів

| Сервіс         | URL                         |
| -------------- | --------------------------- |
| FastAPI        | http://localhost:8081       |
| Swagger        | http://localhost:8081/docs  |
| Prism Mock API | http://localhost:4010/books |

---

## 🧪 Перевірка роботи Mock API

### Через браузер:

```
http://localhost:4010/books
```

---

### Через PowerShell:

```powershell
(Invoke-WebRequest http://localhost:4010/books -UseBasicParsing).Content
```

---

### Очікуваний результат:

```json
{
  "items": [
    {
      "id": "1",
      "title": "Alice in Wonderland",
      "author": "Lewis Carroll"
    },
    {
      "id": "2",
      "title": "1984",
      "author": "George Orwell"
    }
  ]
}
```

---

## ⚙️ Як працює Prism

* Зчитує OpenAPI YAML файл
* Автоматично генерує відповіді
* Не потребує бекенду
* Підтримує mock та validation режими

---

## 🧠 Переваги Mock API

* Швидка розробка frontend
* Тестування без бекенду
* Симуляція різних відповідей (200, 404, тощо)
* Незалежність від сервера

---

## 📌 Висновок

У цій лабораторній роботі було:

* створено OpenAPI специфікацію
* підключено Prism через Docker
* реалізовано mock API
* протестовано роботу через HTTP запити

---

## 👨‍💻 Автор

Nytsak
