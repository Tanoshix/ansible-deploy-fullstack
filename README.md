# Проект 3: Автоматизация развёртывания стека с помощью Ansible

## О проекте
Третий проект портфолио. Автоматизация развёртывания full-stack приложения с помощью Ansible.

## Технологии
- **ОС**: Red Hat Enterprise Linux 9
- **Автоматизация**: Ansible
- **Сервисы**:
  - Nginx (Reverse Proxy)
  - Node.js + Express
  - PostgreSQL
- **Инструменты**: systemd, dnf, npm

## Что автоматизировано
- Обновление системы
- Установка Node.js и Nginx
- Копирование файлов приложения
- Установка npm-зависимостей
- Создание systemd-сервиса для Node.js
- Настройка Nginx как Reverse Proxy
- Запуск и включение сервисов

## Структура проекта
	Project3/
	├── inventory/
	│   └── hosts
	├── roles/
	│   ├── common/
	│   ├── postgres/
	│   ├── app/
	│   └── nginx/
	├── site.yml
	└── README.md
