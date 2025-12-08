![alt](url)# Архитектура / HLD — StyleBuddy

## Акторы:
- Пользователь
- Администратор

## Компоненты системы:
1. Мобильное приложение (React Native)
2. Backend сервер (FastAPI / Django)
3. AI-модуль (распознавание вещей)
4. База данных (PostgreSQL)
5. Внешние сервисы:
   - Weather API
   - Marketplace API

## Взаимодействие:

Пользователь → Мобильное приложение → Backend → База данных  
Backend → AI модуль  
Backend → Weather API / Marketplace API  

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/a8005e21-cb6b-47f3-9bad-bfc7f65e056f" />

## Описание
Пользователь отправляет изображение. Backend передаёт в AI модуль. 
Результат сохраняется в БД и возвращается пользователю.

