![ID лотов FunPay](https://raw.githubusercontent.com/exfador/exfador/fdb1a880080dd2e3558e6246f057c2256d9ee6ba/assets/cxh-fpc_find_id_lots.png)

# Поиск лотов FunPay по подкатегориям

Сохраните нужные подкатегории в Telegram один раз. Когда понадобятся ID лотов, запустите поиск по готовому списку.

## Первый поиск

1. Отправьте `/set_subcategories` и укажите номера через запятую.
2. Проверьте сохранённый список командой `/lots_ids`.
3. Отправьте `/lots_find_id`, чтобы собрать сведения о лотах.

Сохранённые подкатегории и результаты поиска хранятся отдельно. Плагин записывает сведения о лотах в `storage/cache/lots.json`.

## Как убрать подкатегорию

Используйте `/delete_lots_id`, затем снова вызовите `/lots_ids` и проверьте список.

> [!NOTE]
> Меняется только фильтр поиска. Все объявления остаются на FunPay.

[<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-kod-plagina-1544.svg" alt="Код плагина" align="middle">](lots_find_id.py) [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-spisok-aktivnyh-zakazov-926e.svg" alt="Список активных заказов" align="middle">](https://github.com/exfador/check_active_orders)
