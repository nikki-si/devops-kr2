# Проверки контрольной работы № 2

Вывод Docker и curl записан на проверочном стенде Docker Desktop. В проверочном профиле HTTP и HTTPS опубликованы только через Nginx. Связь между Nginx и приложениями идёт по внутренним сетям Docker. Целевая конфигурация для Ubuntu использует проксирование к 127.0.0.1:8004 внутри сервера.

- [UID процесса, команда запуска и health](desktop-image.txt)
- [Повторная сборка с кешем](desktop-cached-build.txt)
- [Данные о процессе Redis и проверка аутентификации](desktop-compose.txt)
- [Сохранность счётчика](desktop-persistence.txt)
- [Проверка HTTPS и заголовков](desktop-https.txt)
- [Права файлов и отсутствие секрета](desktop-security.txt)

На изолированном сервере Ubuntu с systemd и отдельным Docker Engine дополнительно подтверждены [состояние Compose](systemd-compose.txt), [сохранение данных Redis](systemd-persistence.txt), [HTTPS с точной конфигурацией Nginx](systemd-https.txt) и [аудит с кодом 0 и неизменившиеся правила UFW](systemd-audit.txt).

[Открытый Pull Request](https://github.com/nikki-si/devops-kr2/pull/1).
