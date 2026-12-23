# windows версия
главный по ней - liskino

линукс версии ии не делать!!

# Wild Coast

Прототип шутера от первого лица. Основная платформа - Windows x64, Linux-сборка вторичная.

Проект называется Wild Coast. Всё старое с именами Dead Zone / Deadzone (`Deadzone.exe`, `Deadzone3D.exe`, старые сборки и упоминания) надо переименовать в Wild Coast / `WildCoast`.

## Запуск

Windows: `WildCoast.exe` из `dist`. Рядом должны лежать `shaders/` и DLL (SDL3, OpenAL и остальные). Зависимости держим отдельно от exe, в один файл ничего не вшиваем. Нужен драйвер Vulkan.

Linux: `./WildCoast` из `dist`, `shaders/` рядом. Нужен `libvulkan`.
