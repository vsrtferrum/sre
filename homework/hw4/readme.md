# HW4. Деградация checkout при миграции склада

9 декабря 2026 проведён контролируемый эксперимент на отдельном Docker Compose стенде. Переименование столбца журнала складских движений ломает резервирование. Сценарий отличается от случаев HW3 с таймаутом банка и отказом карты.

## Безопасность

[Стенд](compose.yaml) использует отдельную сеть, временную БД в tmpfs, тестовые товары и payment. Backend доступен только на loopback со случайным портом. Радиус воздействия ограничен checkout стенда. Остановить эксперимент при подключении к другой БД, неожиданном изменении остатков, ошибке отката или недоступности каталога. Восстановление выполняется обратным переименованием столбца. Остановка стенда уничтожает временные данные.

## Timeline

UTC, 2026-12-09, отметки скрипта с точностью до миллисекунды.

| Время | Сигнал и действие | Влияние |
|---|---|---|
| 18:26:23.253 | Контрольный checkout HTTP 200, заказ 1 paid | Покупка проходит |
| 18:26:23.409 | Переименован stock_movements.request_id в request_ref | Новые покупки попадают в несовместимую схему |
| 18:26:23.412 | Контрольный checkout HTTP 500 | Покупатель получает ошибку оформления |
| 18:26:23.548 | Каталог HTTP 200, лог inventory.reserve failed, SQLSTATE 42703 | Каталог доступен, покупка не проходит |
| 18:26:23.702 | Обратное переименование | Схема восстановлена |
| 18:26:23.708 | Checkout HTTP 200, заказ 2 paid | Покупка снова проходит |
| 18:26:23.875 | Повтор миграции через проверку отклонён, заказ 3 paid | Несовместимое изменение откатилось |
| 18:26:24.049 | Совместимое добавление столбца прошло, заказ 4 paid | Покупка проходит |

MTTD составило 3 мс от подтверждения миграции до получения HTTP 500 (23.412 − 23.409). От обнаружения до запуска отката в 18:26:23.548 прошло 136 мс. Восстановление от подтверждения миграции до ответа с оплаченным заказом заняло 299 мс (23.708 − 23.409). Интервалы измерены в одном автоматическом прогоне. Оповещение дежурного не проверялось.

## Улики

Лог backend для request_id hw4-migration-failure и trace_id 47c55421c22f01d66f6a0c3b0624360c содержит inventory.reserve failed и ошибку отсутствия столбца request_id, SQLSTATE 42703. Access log подтверждает HTTP 500. Оба события backend имеют один trace_id. Tempo в минимальном стенде не запускался.

После восстановления backend_http_requests_total показал два HTTP 200 и один HTTP 500 для POST /api/orders. Техническая ошибка резервирования не учитывается в backend_checkout_attempts_total, поэтому существующие checkout-алерты могут не заметить этот случай.

## Улучшение

[Скрипт миграции](../hw3/db/apply-inventory-migration.psql) выполняет транзакционную миграцию и до COMMIT проверяет планирование INSERT с колонками резервирования. В эксперименте переименование отклонено с ошибкой 42703, транзакция откатилась и заказ 3 оплачен. Добавление необязательного столбца прошло, заказ 4 оплачен. Проверка покрывает конкретный SQL-контракт и требует запуска миграций через этот скрипт.

## Воспроизведение

Из корня репозитория запустить стенд:

```bash
docker compose -p sre-hw4-drill -f homework/hw4/compose.yaml up --build -d
docker compose -p sre-hw4-drill -f homework/hw4/compose.yaml port backend 8081
```

Создать сессию через POST /api/session с JSON {"name":"drill"}, передать полученный token в X-Session-Token при POST /api/orders с телом {"items":[{"product_id":1,"quantity":1}]}. Инъекцию и возврат выполнять только в БД стенда:

```bash
docker compose -p sre-hw4-drill -f homework/hw4/compose.yaml exec -T postgres psql -U sre -d store -c 'ALTER TABLE stock_movements RENAME COLUMN request_id TO request_ref'
docker compose -p sre-hw4-drill -f homework/hw4/compose.yaml logs backend
docker compose -p sre-hw4-drill -f homework/hw4/compose.yaml exec -T postgres psql -U sre -d store -c 'ALTER TABLE stock_movements RENAME COLUMN request_ref TO request_id'
```

Повторить checkout до и после каждого изменения. Проверить защиту:

```bash
docker compose -p sre-hw4-drill -f homework/hw4/compose.yaml exec -T postgres sh -c "printf '%s\n' 'ALTER TABLE stock_movements RENAME COLUMN request_id TO request_ref;' > /tmp/change.sql"
docker compose -p sre-hw4-drill -f homework/hw4/compose.yaml exec -T postgres psql -X -U sre -d store -v migration=/tmp/change.sql -f /checks/apply-inventory-migration.psql
```

Ожидается ошибка и откат транзакции, повторный checkout вернёт 200. Для проверки совместимого изменения использовать ALTER TABLE stock_movements ADD COLUMN hw4_check text; ожидается COMMIT и успешный checkout. Миграция должна поддерживать транзакции и не выполнять COMMIT самостоятельно. По окончании выполнить docker compose -p sre-hw4-drill -f homework/hw4/compose.yaml down.

