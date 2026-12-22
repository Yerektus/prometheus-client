# Prometheus Client

Веб-панель мониторинга пожарных датчиков: список датчиков, графики показаний, карта и управление пользователями. Работает с бэкендом [prometheus-core-api](https://github.com/Yerektus/prometheus-core-api).

## Возможности

- Таблица датчиков и карточка каждого датчика.
- Показания температуры, влажности и газа: графики и место датчика на карте.
- Управление пользователями.
- Вход и защищённые страницы.

## Стек

React 18, TypeScript, Vite, TanStack Query и Table, Zustand, React Hook Form и Zod, MapLibre GL, Recharts, Tailwind CSS 4.

## Запуск

```bash
npm install
echo "VITE_API_URL=http://localhost:8080" > .env
npm run dev            # http://localhost:5173
```

Сборка: `npm run build`. Проверка кода: `npm run lint`.

## Структура

```
src/
  common/     API-клиент, общие компоненты, макеты, утилиты
  features/   auth, fire-sensors, sensor-readings, users и другие разделы
```
