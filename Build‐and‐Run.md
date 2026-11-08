# 🐳 Сборка и запуск

## 💻 Сборка под Windows (GUI)
**Требования:**
*   Visual Studio 2022 (MSVC)
*   Qt 6.10.2 (msvc2022_64)
*   CMake 3.16+

**Инструкция:**
Откройте `x64 Native Tools Command Prompt`:
```cmd
cd C:\путь\к\EmulatorPSW7
cmake -S . -B build -DCMAKE_PREFIX_PATH="C:\Qt\6.10.2\msvc2022_64" -G "NMake Makefiles" -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

Запуск:

```cmd
set PATH=C:\Qt\6.10.2\msvc2022_64\bin;%PATH%
build\EmulatorPSW7.exe
```

## 🐧 Запуск в Docker (Headless)
Эмулятор поддерживает работу без графического интерфейса на Linux-серверах.

Сборка:

```cmd
docker build -t emulatorpsw7 .
```

Запуск:

```cmd
docker run -d --name emulator -p 5025:5025 -p 5025:5025/udp -p 8080:8080 -p 8081:8081 emulatorpsw7
(Логи можно посмотреть командой docker logs emulator)
```

### Страница 6: `Testing` (Тестирование)
*Новая страница `Testing`:*

## 🧪 Тестирование

Проект покрыт автоматическими тестами с использованием фреймворка **Qt Test**. При каждом пуше в репозиторий запускается пайплайн в **GitHub Actions**, который собирает код и прогоняет все тесты.

## Виды тестов
1.  **Unit-тесты физики (`EmulatorPSW7Tests`):**
    *   Проверка генерации напряжения.
    *   Проверка закона Ома (режимы CV/CC).
    *   Проверка граничных значений (нулевой лимит, максимальный лимит).
2.  **Тесты БД (`EmulatorPSW7DatabaseTests`):**
    *   Проверка миграции схемы (добавление колонок).
    *   Проверка сохранения и чтения команд.
3.  **Интеграционные тесты (`UdpTests`, `HttpTests`, `ImporterTests`):**
    *   Подключение по TCP/UDP/HTTP.
    *   Проверка Basic Auth.
    *   Импорт команд из файла.

## Запуск тестов локально
Перед запуском интеграционных тестов **необходимо запустить сам эмулятор** в отдельном окне.

```cmd
build\EmulatorPSW7Tests.exe
build\EmulatorPSW7DatabaseTests.exe
build\EmulatorPSW7UdpTests.exe
build\EmulatorPSW7HttpTests.exe
Все тесты должны выдать Totals: X passed, 0 failed.
```