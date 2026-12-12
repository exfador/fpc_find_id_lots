![ID лотов FunPay](https://raw.githubusercontent.com/exfador/exfador/fdb1a880080dd2e3558e6246f057c2256d9ee6ba/assets/cxh-fpc_find_id_lots.png)

# Поиск лотов FunPay по подкатегориям

Сохраните нужные подкатегории в Telegram один раз. Когда понадобятся ID лотов, запустите поиск по готовому списку.

## Первый поиск

1. Отправьте `/set_subcategories` и укажите номера через запятую.
2. Проверьте сохранённый список командой `/lots_ids`.
3. Отправьте `/lots_find_id`, чтобы собрать сведения о лотах.

## Как убрать подкатегорию

Используйте `/delete_lots_id`, затем снова вызовите `/lots_ids` и проверьте список.

> [!NOTE]
> Меняется только фильтр поиска. Все объявления остаются на FunPay.

[Код плагина](lots_find_id.py) · [Список активных заказов](https://github.com/exfador/check_active_orders)
