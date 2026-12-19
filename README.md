# WSUniversalLib

Библиотека классов .NET Framework 4.8 для расчёта закупочного объёма с учётом категории, цены, скидки и страхового запаса поставщика.

## Сборка

Открыть `WSUniversalLib.sln` в Visual Studio 2022 с пакетом разработки .NET Framework 4.8. Выбрать Release и собрать решение. DLL находится в `WSUniversalLib/bin/Release/net48/WSUniversalLib.dll`; её можно подключить к основному проекту как ссылку.

## Использование

```csharp
using WSUniversalLib;

var calculation = new Calculation();
int quantity = calculation.GetQuantityForOrder(3, 1, 15, 200f, 10f); // 5552
```

Метод возвращает округлённый вверх результат или -1 для недопустимых данных/переполнения. Скидка передаётся в процентах (10 означает 10%).
Коэффициенты категорий: 1 — 1.15, 2 — 1.4, 3 — 2.05. Потери поставщиков: 1 — 0.3%, 2 — 0.12%.

