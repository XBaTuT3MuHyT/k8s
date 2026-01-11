# Sentiment Analysis REST API (Java SE) 🚀
Это простое REST API на **Java SE** с mock-анализом тональности текста и эндпоинтом `/api/v1/sentiment`. Приложение интегрировано с **Prometheus** для мониторинга метрик и поддерживает Docker.

---
## Оглавление 📑
- [Описание 📋](#описание)
- [Требования ⚙️](#требования)
- [Структура проекта 📁](#структура-проекта)
- [Установка и запуск 🚧](#установка-и-запуск)
- [Использование API 🔍](#использование-api)
- [Мониторинг и метрики 📊](#мониторинг-и-метрики)
- [Технологии 🛠️](#технологии)
- [Автор 🖋](#автор)

---
## Описание 📋
Простое REST API на **Java SE** (без Spring Boot) для анализа тональности текста. Логика анализа основана на mock-правилах:
- Если текст содержит "hello" — возвращается `"positive"`.
- В остальных случаях — `"neutral"`.

Приложение экспортирует метрики в **Prometheus** по эндпоинту `/` на 8081 порту.

---
## Требования ⚙️
- Java 17 или выше
- Maven 3.8+
- Docker (опционально)
- Minikube (для локального Kubernetes)

---

## Структура проекта 📁
```
sentiment-application/
├── pom.xml - pom c настройкой для Maven
├── Dockerfile - файл для сборки docker-образа
├── README.md
├── k8s/ - папка с манифестами для k8s
├── src/ - исходный код
│ ├── main/
│ │ ├── java/
│ │ │ └── sf/mephi/study/
│ │ │   └── Main.java
```

---

## Установка и запуск 🚧

### Вариант 1: Сборка из исходников

1. Клонируйте репозиторий

```
git clone https://github.com/vanhellthing93/sentiment-application.git
cd sentiment-application
```

---
2. Соберите проект с помощью Maven (нужен установленный Maven)

```
mvn clean package
```
3. Запустите приложение
```
java -jar target/sentiment-application-1.0.jar
```
4. Приложение будет доступно на `http://localhost:8080/api/v1/sentiment`.
---
### Вариант 2: Запуск через Docker 🐳

1. Скачайте Docker-образ из GitHub Container Registry:
```
docker pull ghcr.io/vanhellthing93/sentiment-application:1.0
```
2. Запустите контейнер с пробросом портов (например, 8080 и 8081):
```   
docker run -d -p 8080:8080 -p 8081:8081 ghcr.io/vanhellthing93/sentiment-application:1.0
```
3. Приложение будет доступно на `http://localhost:8080`. Promtheus на `http://localhost:8081`

---

## Использование API 🔍

### Анализ тональности

GET `/api/v1/sentiment?text=your_text`

Пример:
```
curl "http://localhost:8080/api/v1/sentiment?text=hello"
```

Ответ:

```
{ "sentiment": "positive" }
```

---

## Мониторинг и метрики 📊

- Метрики (Prometheus): `http://localhost:8081`

Запрос метрик:
```
curl http://localhost:8081
```
---

## Технологии 🛠️

- Java SE 17
- Prometheus Client (для экспорта метрик)
- Docker (для контейнеризации)

---

