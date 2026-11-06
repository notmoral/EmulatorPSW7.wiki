# Поддерживаемые SCPI-команды

## Общие команды (для всех приборов)
*   `*IDN?` — Запрос идентификации прибора.
*   `*OPC?` — Проверка завершения операций (возвращает `1`).
*   `SYSTem:ERRor?` — Чтение последней ошибки из очереди (например, `-222, Data out of range`).

## Защита (OVP / OCP)
*   `VOLTage:PROTection:STATe <ON|OFF>` — Включение/выключение защиты от перенапряжения.
*   `VOLTage:PROTection:TRIPped?` — Проверка срабатывания OVP (`1` — сработала).
*   `CURRent:PROTection:STATe <ON|OFF>` — Включение/выключение защиты от перегрузки по току (реализовано для PSW7).
*   `CURRent:PROTection:TRIPped?` — Проверка срабатывания OCP.

## Управление напряжением и током (пример для PSW7)
*   `SOURce:VOLTage:LIMit <значение>` — Установка лимита напряжения (В).
*   `SOURce:VOLTage:LIMit?` — Чтение лимита напряжения.
*   `SOURce:CURRent:LIMit <значение>` — Установка лимита тока (А).
*   `SOURce:CURRent:LIMit?` — Чтение лимита тока.

## Измерения
*   `MEASure:VOLTage:DC?` — Измерение напряжения.
*   `MEASure:CURRent:DC?` — Измерение тока.

## Управление многоканальными приборами (E36312A, DP832)
*   Для E36312A: `INSTrument:NSELect <1|2|3>` — выбор активного канала.
*   Для DP832: `:SOURce1:VOLTage`, `:OUTPut2:STATe`, `:MEASure:VOLTage? CH1` и т.д.