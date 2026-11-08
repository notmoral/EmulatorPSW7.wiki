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
