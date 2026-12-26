# UnhobbleX (форк с поддержкой Mafia II: Definitive Edition)

Форк [villevu/UnhobbleX](https://github.com/villevu/UnhobbleX). Проект ускоряет старый CPU PhysX 2.x в играх: раскладывает расчёт частиц и ткани на несколько потоков, не меняя математику. В форке добавлена 64-битная Mafia II: Definitive Edition.

Публичные документы проекта (на английском): `README.md` для игроков, `DEVELOPMENT.md` для сборки и релиза. Этот файл в релизный список `release/source-files.txt` не добавлять: там разрешены ровно три .md: эти два и `CONTRIBUTING.md`.

## Стек

- Загрузчик: C/C++, MSVC (Visual Studio 2022 или Build Tools новее, находит `vswhere`). `PhysXLoader.dll` 32-битный, `version.dll` для Definitive Edition 64-битный.
- Панель: C# WinForms, .NET Framework 4.x. Пакетного менеджера и внешних зависимостей нет.
- Релизные скрипты и проверки: Python 3 и Windows PowerShell 5.1.

## Команды

Из корня репозитория, в cmd:

- Сборка всего: `.\BuildAll.bat --no-pause` → `loader\PhysXLoader.dll`, `loader\mafia2de\version.dll`, `dist\UnhobbleX.exe`
- Только модуль Definitive Edition: `.\loader\build_mafia2de.bat`
- Запуск: `dist\UnhobbleX.exe`, вкладка Games / install → Install у нужной игры
- Проверки:
  - `python -B -m unittest discover -s scripts -p test_release.py`
  - `python -B -m unittest discover -s scripts -p test_release_privacy.py`
  - `powershell -NoProfile -ExecutionPolicy Bypass -File release/run_checks.ps1`
  - `powershell -NoProfile -ExecutionPolicy Bypass -File scripts/test_shortcuts.ps1`
  - `.\scripts\build_shortcuts_test.bat`
  - `.\scripts\build_mafia2de_cloth_test.bat "<папка игры>\pc"` — ткань Definitive Edition против кода игры. Запускает копию exe в `scripts/results`, вместо `WinMain` выполняется тест; саму игру не запускает и не меняет.
- Мод для Nexus (только Definitive Edition, без панели): zip с `pc/version.dll`, `pc/physx_par.txt`, `UnhobbleX-readme.txt` и `UnhobbleX-LICENSE.txt` (это `LICENSE`). Тексты и настройка лежат в `release/nexus-mafia2de/`, там же описание страницы. Без `physx_par.txt` модуль стартует выключенным.
- Релиз (локальный, ничего не публикует): `python tools/release.py --version <версия> --ref HEAD`

## Mafia II: Definitive Edition — как устроено

- PhysX 2.8.3 и APEX вкомпилированы в 64-битный exe. Подменять PhysXLoader.dll бесполезно: игра её не загружает. Физика всегда на CPU, настройка PhysX в панели NVIDIA не влияет.
- Поэтому `loader/mafia2de.c` собирается как `version.dll`: exe её импортирует, а вызовы version API передаются системной библиотеке. Занимать `winmm.dll`, `dinput8.dll` и `dxgi.dll` нельзя, их используют популярные моды (Gyro4All, ReShade).
- Модуль сверяет время линковки exe, размер образа и первые 16 байт каждой нужной функции. Не совпало хоть что-то — ничего не патчит. Те же время и размер проверяет панель (`Mafia2DeExe` в `Games.cs`): при поддержке новой сборки менять в обоих местах.
- Частицы: хук на этап столкновений (`0x178A910`). Пакеты режутся на те же куски по 300 частиц, что и в оригинале, у каждого потока своя копия рабочего контекста, поэтому результат совпадает побитово.
- Ткань: хук на `ClothSystem::simulate` (`0x1489B80`). Каждая ткань считается одним потоком, поэтому выигрыш есть, только когда активны две и больше. Параллельно идут pre-step, контакты и solver разных тканей, а подготовка и завершение остаются последовательными: они обращаются к broadphase сцены, который не потокобезопасен.
- Панель общается с модулем через ту же общую память `PhysXParCtl_<pid>` (`loader/par_ctl.h`), поэтому режимы и число потоков меняются на ходу.

## Состояние проверки

- Частицы: во встроенном бенчмарке 34 000 параллельных шагов сверены с оригинальным кодом, расхождений нет. На Ryzen 5 7500F при 8 потоках тяжёлый шаг занимает около 3,3 мс вместо 15 мс.
- FPS в том же бенчмарке (2560×1440, RTX 5060 Ti, по одному прогону): минимум 23,8 → 55,6, среднее 63,8 → 341,1. Среднему с модулем не доверять: оно выше показанного игрой максимума (250).
- Ткань: на стенде (`scripts/build_mafia2de_cloth_test.bat`) 14 тканей, 14 107 частиц, 2/4/8/12 потоков — все частицы побитово совпадают с оригинальным кодом. Шаг ткани на 8 потоках 3,7 мс вместо 11,8 мс. Стенд работает на коде из exe, но со стандартным аллокатором; аллокатор игры проверен по дизассемблеру, он под критической секцией. В игре с включённым хуком ткани пользователь играл 26.12.2026, проблем нет; выигрыш в самой игре не измерен, во встроенном бенчмарке активной ткани нет.
- Поддерживается только сборка Steam (appid 1030830). GOG и Epic не проверены; если exe другой, модуль его не тронет.
- Не сделано для Definitive Edition: UnhobbleX+, оверлей, счётчик FPS, горячие клавиши, тестовые сцены.

## Диагностика

Пустые файлы рядом с `version.dll` в папке `pc` игры, читаются при запуске:

- `par_verify.txt` — каждый параллельный шаг частиц пересчитывается оригинальным кодом и сравнивается, итог в `physx_loader.log`. Медленно, FPS в этом режиме не мерить.

## Договорённости

- Бинарники NVIDIA и игр не коммитить.
- Новый файл исходников добавлять в `release/source-files.txt`; файл, который едет в релиз, — в `SceneFiles` (`tools/UnhobbleX/Scenes.cs`).
- Незнакомую сборку PhysX всегда оставлять на оригинальном коде.
- Смещения общей памяти в `par_ctl.h` и `UnhobbleX.cs` менять только вместе.

## Ветки

- `main` — чистая копия автора (`upstream/main`), своих коммитов в ней нет. Обновить: `git fetch upstream`, затем в `main` — `git merge --ff-only upstream/main` и `git push origin main`.
- `mine` — наша рабочая версия, из неё собираем и ставим в игру. Новое от автора: `git merge upstream/main` в `mine`.
- Каждая доработка — в своей ветке от `main`, в `mine` вливается через `git merge --no-ff`. PR автору идёт из ветки доработки, а не из `mine`.
- `CLAUDE.md` живёт только в `mine`: в PR его не класть, у автора разрешены ровно три .md.
- PR с Definitive Edition идёт из ветки `mafia2-definitive-edition`.

## Подводные камни

- `tools\vsenv.bat` ничего не делает, если окружение VS уже настроено (`VSCMD_VER`). Для 64-битной сборки переменную сбрасывают в `build_mafia2de.bat`.
- Если задана `NoDefaultCurrentDirectoryInExePath`, .bat надо запускать с `.\`.
- Игра без фокуса засыпает: физика в фоне не считается, и счётчики стоят на месте.
- Файлы в рабочей копии с CRLF; при правке скриптами сохранять переводы строк.
