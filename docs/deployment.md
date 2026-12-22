# cpp-tcp-server-thread-pool на новом компьютере

Руководство для разработки в VS Code и запуска сервера без IDE. Для разработки выберите свою ОС в разделе 1, затем выполните общие шаги 2–6. Для запуска без VS Code на Windows сразу перейдите в раздел 9 или используйте [краткую инструкцию](windows-quick-start.md). Раздел 7 содержит диагностику.

| Где выполняется команда | Как распознать |
|---|---|
| Хост | Terminal на Mac, терминал Linux или Ubuntu в WSL 2 на Windows. Здесь находятся Git и Docker CLI |
| Контейнер | Терминал VS Code после подключения к Dev Container. Рабочий каталог `/workspace` |
| PowerShell | На Windows используется для установки WSL, проверки TCP и самостоятельного запуска проекта через Docker CLI без IDE |

Сервер использует Linux epoll. Docker предоставляет Linux, GCC, CMake, Ninja, GDB, clangd и netcat. Устанавливать эти инструменты сборки на хосте отдельно не требуется. Для первого запуска нужен интернет. На диске оставьте место для Docker, базового образа, пакетов и сборок.

## 1. Подготовьте свою операционную систему

### Windows с WSL 2

1. Проверьте [требования Docker Desktop для Windows](https://docs.docker.com/desktop/setup/install/windows-install/), включая аппаратную виртуализацию. Установите [VS Code для Windows](https://code.visualstudio.com/download).
2. В PowerShell выполните `wsl --list --verbose`. Если уже есть Ubuntu с версией 2, переходите к шагу 4. Для новой установки откройте PowerShell от имени администратора и выполните [установку WSL](https://learn.microsoft.com/windows/wsl/install).

~~~powershell
wsl --install -d Ubuntu-24.04
~~~

На уже установленном WSL проверьте состояние и обновите его:

~~~powershell
wsl --status
wsl --version
wsl --update
wsl --set-default-version 2
~~~

Для сценария без IDE пользовательский дистрибутив Ubuntu не обязателен: см. раздел 9. Если WSL не запускается, см. диагностику гипервизора в разделе 7.

3. Перезагрузите компьютер, если система попросит. Откройте Ubuntu, создайте имя пользователя и пароль Linux. В PowerShell проверьте `wsl --list --verbose`. У Ubuntu в столбце VERSION должно стоять 2.
4. Установите Docker Desktop для Windows. Выберите движок WSL 2 и Linux containers. В **Settings → Resources → WSL Integration** включите Ubuntu и примените изменения. [Настройка Docker и WSL](https://docs.docker.com/desktop/features/wsl/). В этой схеме отдельный Docker Engine внутри Ubuntu не требуется.
5. В VS Code на Windows установите [WSL](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-wsl) и [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers). Запустите VS Code хотя бы один раз.
6. В терминале **Ubuntu** установите Git и клиент для проверки TCP, если они отсутствуют.

~~~sh
sudo apt update
sudo apt install git netcat-openbsd
~~~

Дальнейшие команды хоста выполняйте в Ubuntu. Рекомендуется клонировать в домашний каталог Linux, например `~/Projects`, для лучшей производительности файловых операций. Допустимо также хранить проект на диске Windows, например `C:\Projects\C++`, который в WSL доступен как `/mnt/c/Projects/C++`. Именно второй вариант проверен на Windows 21.12.2026. При выполнении `code .` в разделе 3 должно открыться окно **WSL: Ubuntu**. Из него откройте Dev Container. Если команда code не найдена, в палитре VS Code выберите **WSL: Connect to WSL** и откройте каталог клона через File → Open Folder.

### Linux

1. Установите [Git](https://git-scm.com/downloads/linux) и [VS Code](https://code.visualstudio.com/docs/setup/linux). Для Ubuntu или Debian пакеты Git и netcat устанавливаются командой `sudo apt install git netcat-openbsd` после `sudo apt update`.
2. Выберите свой дистрибутив в [инструкции Docker Engine](https://docs.docker.com/engine/install/). Установите Engine, CLI, Buildx и [плагин Compose](https://docs.docker.com/compose/install/linux/). Для Ubuntu используйте [инструкцию по подключению репозитория Docker](https://docs.docker.com/engine/install/ubuntu/). Если уже работает Docker Desktop для Linux, выберите его контекст и используйте один движок для терминала и VS Code.
3. Для систем с systemd и обычным Docker Engine проверьте `systemctl is-active docker`. Если служба установлена, но остановлена, запустите её через `sudo systemctl start docker`.
4. Проверьте `docker info` из учётной записи, под которой работает VS Code. Если доступ есть только через sudo, настройте [права доступа Docker](https://docs.docker.com/engine/install/linux-postinstall/) или [rootless mode](https://docs.docker.com/engine/security/rootless/). Группа docker даёт полномочия уровня root. Не открывайте сокет для записи всем пользователям. После изменения групп заново войдите в систему.
5. Установите в VS Code расширение [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers). Клонируйте проект от обычного пользователя в его домашний каталог.

### macOS на Apple Silicon или Intel

1. В Terminal выполните `uname -m`. Для arm64 выберите Apple Silicon, для x86_64 на Intel — Intel. При сомнении проверьте процессор в меню Apple → Об этом Mac.
2. Установите [Docker Desktop для своего Mac](https://docs.docker.com/desktop/setup/install/mac-install/), запустите его и дождитесь готовности движка. Оставьте автоматический выбор архитектуры. На Apple Silicon отладка GDB под эмуляцией AMD64 при проверке не работала.
3. Выполните `git --version`. Если Git отсутствует, выполните `xcode-select --install` и дождитесь установки инструментов командной строки.
4. Установите [VS Code](https://code.visualstudio.com/docs/setup/mac) и расширение [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers). Для команды `code .` нажмите Cmd+Shift+P и выберите **Shell Command: Install 'code' command in PATH**. Заново откройте Terminal. Можно также открывать папку через меню VS Code.

## 2. Проверьте Docker и получите проект

В терминале хоста выполните по очереди

~~~sh
git --version
docker version
docker compose version
docker info --format '{{.OSType}}/{{.Architecture}}'
~~~

Ожидаются версии клиента и сервера Docker, Compose v2 или новее и Linux на стороне движка. Если Docker показывает только Client, сначала запустите движок или проверьте `docker context ls`.

Основной вариант — клонирование из GitHub (при наличии доступа к репозиторию).

~~~sh
mkdir -p ~/Projects
cd ~/Projects
git clone --branch main https://github.com/alexanderefimtsev/cpp-tcp-server-thread-pool.git
cd cpp-tcp-server-thread-pool
git rev-parse --short HEAD
docker compose config --services
~~~

Для размещения на диске Windows вместо первых двух команд выполните в WSL `mkdir -p /mnt/c/Projects/C++` и `cd /mnt/c/Projects/C++`.

Альтернативный вариант без доступа к GitHub — Git Bundle. Скопируйте `cpp-tcp-server-thread-pool.bundle` в домашний каталог Linux и вместо команды клонирования из GitHub выполните:

~~~sh
git clone --branch main ~/cpp-tcp-server-thread-pool.bundle cpp-tcp-server-thread-pool
~~~

Ожидается сервис `dev`. Если проект уже скопирован, перейдите в каталог с `compose.yaml`, `CMakePresets.json`, `.devcontainer` и `.vscode`. При ручном переносе включите скрытые файлы. Оставьте на старом компьютере `build/`, кеши и локальный `.env`. Bundle содержит снимок Git. Для получения новых коммитов нужен новый bundle или настроенный удалённый репозиторий.

## 3. Настройте порт и откройте проект

Внутри контейнера сервер слушает **8080**, с хоста доступен по **127.0.0.1:18082**. Порт хоста можно изменить до открытия проекта. Для этого создайте файл `.env` рядом с `compose.yaml` и добавьте строку `THREAD_POOL_HOST_PORT=18083`. Подставляйте выбранный порт в команды хоста. По умолчанию файл не нужен.

1. Из корня клона выполните `code .` или откройте папку проекта через File → Open Folder. На Windows используйте окно WSL.
2. Нажмите Ctrl+Shift+P на Windows/Linux или Cmd+Shift+P на Mac. Выберите **Dev Containers: Reopen in Container**. Если VS Code спрашивает о доверии, проверьте путь и содержимое клона перед подтверждением.
3. Дождитесь сборки образа, установки расширений и завершения настройки CMake. Команда `postCreateCommand` автоматически добавляет `/workspace` в список доверенных каталогов Git для пользователя контейнера (`safe.directory`), затем выполняет `cmake --preset linux-debug`. Вручную запускать Compose для этого сценария не требуется.
4. В заголовке окна ищите **Dev Container: C++ TCP Server Thread Pool**. Пункт **Attach to Running Container** открывает прямое подключение и может пропустить проектные настройки.
5. Откройте **Terminal → New Terminal** в этом окне и выполните внутри контейнера

~~~sh
pwd
whoami
uname -s
test -w /workspace && echo writable
cmake --list-presets
git status
~~~

Ожидаются `/workspace`, `vscode`, `Linux`, `writable` и пресеты `linux-debug`, `linux-release`. Если нет прав на запись, проверьте владельца каталога на хосте и `id` внутри контейнера. На Linux проверьте, что клон создан текущим пользователем без sudo.

## 4. Соберите и запустите сервер

1. Откройте `Socket/src/socket_epoll.cpp`. В боковой панели **Run and Debug** выберите **Run SocketEpoll** из `.vscode/launch.json`. Если список скрыт, вызовите **Debug: Select and Start Debugging** и выберите эту конфигурацию. Такая команда сразу запускает отладку.
2. Если отладка ещё не запущена, нажмите **F5**. На некоторых клавиатурах Mac понадобится Fn+F5. Задача **Configure CMake** подготовит Debug, **Build SocketEpoll** соберёт цель, а GDB запустит `/workspace/build/linux/debug/socket_epoll`.
3. Дождитесь сообщения `Server is listening...` в терминале программы или проверьте процесс из нового терминала контейнера командой `pgrep -ax socket_epoll`. Работающий контейнер сам по себе не означает, что запущен сервер.
4. Для отдельной сборки всех целей без запуска выберите **Tasks: Run Task → Build All (Linux)** или **Build Release**. Для проверки из терминала контейнера доступны те же пресеты.

~~~sh
cmake --preset linux-debug
cmake --build --preset linux-debug
cmake --preset linux-release
cmake --build --preset linux-release
~~~

`ninja: no work to do` означает, что сборка актуальна. Для запуска Release остановите Debug по Shift+F5 и выполните `./build/linux/release/socket_epoll` в терминале контейнера. Завершите его через Ctrl+C перед следующим F5.

## 5. Проверьте соединение и отладку

Отправьте три целых числа и перевод строки. Для запроса `17 23 0` ожидается **RESULT 391**. Сервер закрывает соединение после ответа.

**В контейнере**, в новом терминале VS Code

~~~sh
printf '17 23 0\n' | nc -w 5 127.0.0.1 8080
~~~

**На Mac или Linux**, в отдельном терминале хоста из корня проекта

~~~sh
docker compose port dev 8080
printf '17 23 0\n' | nc -w 5 127.0.0.1 18082
~~~

Во второй команде подставьте порт из первой. Для Windows выполните первую команду в Ubuntu, затем проверьте доступ из **PowerShell на Windows**. В строке `$port` укажите полученный номер.

~~~powershell
$port = 18082
Test-NetConnection -ComputerName 127.0.0.1 -Port $port
~~~

Ожидается `TcpTestSucceeded : True`. Эта проверка открывает TCP-соединение без запроса; сообщение сервера о закрытии неполного запроса нормально. Для проверки протокола выполните:

~~~powershell
$port = 18082
$client = [System.Net.Sockets.TcpClient]::new()
try {
    $client.Connect("127.0.0.1", $port)
    $stream = $client.GetStream()
    $stream.ReadTimeout = 5000
    $data = [System.Text.Encoding]::ASCII.GetBytes("17 23 0`n")
    $stream.Write($data, 0, $data.Length)
    $reader = [System.IO.StreamReader]::new($stream)
    $reader.ReadLine()
} finally {
    $client.Dispose()
}
~~~

### Проверьте точку останова

1. Откройте `Socket/src/WorkerPool.cpp`. Поставьте точку останова клавишей F9 на строке `TaskResult result{task.connection_id, ...}` внутри WorkerPool::Worker. Запустите **Run SocketEpoll** по F5, если отладка ещё не запущена.
2. В новом терминале контейнера выполните `printf '17 23 0\n' | nc 127.0.0.1 8080`. Используйте целую команду, поскольку сервер даёт три секунды на чтение запроса. Пока программа на паузе, клиент ждёт.
3. В **Run and Debug → Variables → Locals** раскройте `task`. Проверьте `first = 17`, `second = 23`, `delay_ms = 0`. В стеке вызовов должен быть рабочий поток.
4. Снимите свою точку клавишей F9. Нажмите F5 для продолжения. Клиент должен получить `RESULT 391`.
5. Остановите отладку клавишами Shift+F5.

### Полный запуск тестов

Остановите сервер по Shift+F5. Тесты запускают свои экземпляры на порту 8080. Откройте палитру команд, выберите **Tasks: Run Task**, затем **Run All Tests**. Задача собирает все цели Debug и вызывает CTest. В конце ждите `100% tests passed, 0 tests failed out of 6`. Шесть групп объединяют 97 сценариев, включая стресс-тесты и проверку отказов. Команда `python3 tests/run_all_tests.py` охватывает только интеграционную группу.

Для запуска из терминала контейнера после сборки всех целей соответствующего профиля выполните

~~~sh
ctest --preset linux-debug -V
ctest --preset linux-release -V
~~~

### Проверка очереди

По умолчанию сервер создаёт три рабочих потока (`DEFAULT_WORKER_COUNT`). При необходимости их количество можно передать единственным аргументом запуска (от 1 до 100). Порт сервера задан константой `SERVER_PORT` в коде. Для этого примера используйте запуск без аргументов. Например, для одного потока можно выполнить `./build/linux/debug/socket_epoll 1` (не для текущего примера очереди). Остановите отладку и запустите в терминале контейнера `./build/linux/debug/socket_epoll`. В другом терминале выполните:

~~~sh
for i in 1 2 3; do
    printf '2 3 5000\n' | nc -w 15 127.0.0.1 8080 &
done
sleep 0.5
printf '17 23 0\n' | nc -w 15 127.0.0.1 8080
wait
~~~

Если все три рабочих потока заняты, четвёртый клиент получает `QUEUE 1`, затем `RESULT 391`. Первые три клиента получают `RESULT 6`. Порядок вывода параллельных клиентов может различаться. Если очередь не возникла, повторите проверку: она зависит от времени поступления запросов. Остановите сервер через Ctrl+C.

## 6. Повторный запуск в обычный рабочий день

1. Запустите Docker Desktop или убедитесь, что работает Docker Engine. Дождитесь успешного `docker info`.
2. Откройте VS Code. Если удалённое окно восстановилось, дождитесь подключения. Если оно отсутствует, выберите **File → Open Recent → workspace [Dev Container: C++ TCP Server Thread Pool …]**. При отсутствии этой записи снова откройте корень клона и выполните **Dev Containers: Reopen in Container**.
3. Проверьте выбор **Run SocketEpoll** и нажмите F5. Отправьте запрос из раздела 5.
4. Для остановки нажмите Shift+F5. Закрытие удалённого окна может остановить сервис Compose. Собирать образ вручную при каждом запуске не нужно.

## 7. Если запуск не удался

| Симптом | Что проверить |
|---|---|
| Git: detected dubious ownership | В доверенном контейнере выполните `git config --global --add safe.directory /workspace`, затем `git status`. При создании нового Dev Container это выполняется автоматически. Не используйте `safe.directory=*` |
| Docker недоступен | На хосте проверьте `docker version`, `docker context ls` и `docker compose version`. В Windows проверьте интеграцию именно с выбранной Ubuntu |
| Нет команды Reopen in Container | Установите Dev Containers в VS Code на хосте и откройте корень клона, где лежит `.devcontainer/devcontainer.json` |
| Открыт другой каталог или Workspace does not exist | Откройте корень проекта локально или из WSL и выполните Reopen in Container. В терминале контейнера проверьте `pwd` и `ls .vscode/launch.json` |
| F5 запрашивает файл, ищет clang++ | Проверьте выбор Run SocketEpoll. Профиль Debug Active File собирает отдельный файл |
| Нет отладчика cppdbg | Проверьте, что расширение Microsoft C/C++ установлено и включено в Dev Container. Для подсказок проект использует clangd |
| Порт занят при создании контейнера | Выберите свободный THREAD_POOL_HOST_PORT в .env. Из окна проекта выполните **Dev Containers: Rebuild Container**. Перед пересозданием сохраните файлы вне /workspace, если они нужны |
| Bind failed после F5 | В контейнере проверьте `pgrep -ax socket_epoll`. Остановите предыдущий экземпляр в его терминале или отладчике |
| Изнутри ответ есть, с хоста нет | Проверьте `docker compose ps` и `docker compose port dev 8080` из корня клона на хосте. Сверьте номер порта с командой клиента |
| Не работает сборка после переноса | В контейнере запустите `cmake --fresh --preset linux-debug`, затем `cmake --build --preset linux-debug`. Не копируйте каталоги сборки с другой машины |

Для разбора проблем подключения откройте **Dev Containers: Show Container Log**. [Руководство VS Code по Dev Containers](https://code.visualstudio.com/docs/devcontainers/containers).

### Прокси, VPN и загрузка JSON-схем

Если VS Code сообщает `Unable to load schema` и `Failed to establish a socket connection to proxies`, проверьте системный прокси Windows (Параметры → Сеть и Интернет → Прокси), настройки `http.proxy` в VS Code и переменные `HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY` в соответствующей среде. Адрес `127.0.0.1` внутри контейнера относится к самому контейнеру, а не к Windows. Убедитесь, что используемый прокси запущен и доступен из нужной среды. Если прокси не требуется, отключите ошибочную настройку; если требуется для доступа в интернет, настройте доступный адрес согласно конфигурации вашей сети. Не отключайте проверку TLS. После исправления выполните **Developer: Reload Window**. Ошибка загрузки схемы сама по себе не означает ошибку синтаксиса JSON.

### Windows: WSL не запускается / гипервизор отключён

На второй Windows-машине Docker Desktop не запускался, а Ubuntu возвращала HCS_E_HYPERV_NOT_INSTALLED, хотя аппаратная виртуализация и компоненты WSL были включены. В PowerShell от администратора:

~~~powershell
wsl --status
wsl --version
wsl --list --verbose
dism.exe /Online /Get-FeatureInfo /FeatureName:VirtualMachinePlatform
dism.exe /Online /Get-FeatureInfo /FeatureName:Microsoft-Windows-Subsystem-Linux
bcdedit /enum '{current}' | Select-String hypervisorlaunchtype
Get-CimInstance Win32_ComputerSystem | Select-Object HypervisorPresent
~~~

Если компоненты выключены, выполните установку WSL согласно [Microsoft Learn](https://learn.microsoft.com/windows/wsl/install) и перезагрузитесь. Если аппаратная виртуализация выключена, включите её в BIOS/UEFI. Если hypervisorlaunchtype = Off, а гипервизор нужен WSL 2, выполните:

~~~powershell
bcdedit /set '{current}' hypervisorlaunchtype auto
~~~

Сохраните работу и перезагрузите Windows. Повторите проверку bcdedit и HypervisorPresent (ожидается True). Если Ubuntu уже установлена, дополнительно проверьте wsl -d Ubuntu -- uname -a (укажите фактическое имя дистрибутива). Затем запустите Docker Desktop. Не меняйте параметры загрузки, если гипервизор намеренно отключён по требованиям другой системы. [Диагностика WSL](https://learn.microsoft.com/windows/wsl/troubleshooting).

### Windows: Docker из Ubuntu, VPN и доступ к сети

Если Docker доступен из PowerShell, но не из уже открытой Ubuntu, проверьте WSL Integration и выполните exit, затем снова откройте Ubuntu. При необходимости проверьте id и docker version. Не меняйте права сокета Docker без выяснения причины.

~~~powershell
docker run --rm hello-world
~~~

При TLS timeout сначала проверьте доступ в сеть и настройки VPN/прокси. В ходе проверки временное отключение VPN помогло. На Windows окно системного прокси открывается командой Start-Process 'ms-settings:network-proxy'. Не отключайте обязательный корпоративный прокси или TLS-проверку.

### Windows: посторонние контейнеры запускаются вместе с Docker

~~~powershell
docker ps -a
~~~

Это не обязательный шаг развёртывания. Для конкретного ненужного контейнера (замените NAME именем контейнера):

~~~powershell
docker update --restart=no NAME
docker stop NAME
~~~

Если намеренно хотите изменить политику **всех** контейнеров (влияет и на другие проекты), отдельно выполните:

~~~powershell
docker ps -aq | ForEach-Object { docker update --restart=no $_ }
~~~

Если также нужно остановить **все** запущенные контейнеры (прервёт их работу):

~~~powershell
docker ps -q | ForEach-Object { docker stop $_ }
~~~

У сервиса dev нашего проекта нет заданной политики restart. Для его обычной остановки используйте docker compose stop dev.

## 8. Результаты проверки

| Среда | Результат |
|---|---|
| macOS Apple Silicon + Docker + VS Code | Проверено ранее |
| Windows + WSL 2 (Ubuntu 24.04) + Docker + VS Code | Проверено 21.12.2026 |
| Debug, GCC 13.3.0, Windows через Linux-контейнер | Сборка успешна |
| CTest на Windows через контейнер | 6 из 6 групп, 61,18 с |
| TCP из Windows PowerShell | Порт 18082 доступен; запрос `12 15 1000` вернул `RESULT 180` |
| GDB в VS Code на Windows | F5, F10 и точки останова проверены |
| Завершение сервера через Ctrl+C | SIGINT, код выхода 0, оставшихся процессов нет |
| Windows, вторая машина, PowerShell + Docker, без VS Code | Проверено 22.12.2026 |
| Windows: Linux Release, Compose из PowerShell | Сборка успешна; контейнер vscode, /workspace |
| CTest Release без VS Code | 6 из 6 групп, 97 сценариев, 68,29 с |
| TCP Release без VS Code | 12 15 1000 → RESULT 180, через 127.0.0.1:18082 |
| Завершение Release без VS Code | Ctrl+C, код 0; процесс отсутствует, контейнер остаётся запущенным |
| Остановка и повторный запуск контейнера без IDE | Проверено: stop/start, без пересборки образа и компиляции |
| TCP после повторного запуска | 17 23 0 → RESULT 391 |
| Повторное завершение сервера и остановка контейнера | Успешно |
| Нативный Linux, macOS Intel | Отдельно не проверены |

Нативная сборка сервера под Windows не предусмотрена: используется Linux-контейнер. Обновлённый пример ручной проверки очереди отдельно ещё не проверен.

## 9. Развёртывание и запуск на Windows без VS Code

Все команды раздела выполняются в Windows PowerShell, а CMake, GCC, тесты и сервер — внутри Linux-контейнера. Compose запускает служебный процесс sleep infinity, а не сервер. Команда postCreateCommand из Dev Containers в этом сценарии не выполняется. При необходимости для Git внутри доверенного контейнера: docker compose exec dev git config --global --add safe.directory /workspace. Исходники и build находятся в каталоге проекта Windows, подключённом к /workspace. Проброшенный порт по умолчанию 18082, доступен только на localhost.

### 9.1. Подготовка Windows (однократно)

Включить аппаратную виртуализацию в BIOS/UEFI. PowerShell от администратора.

~~~powershell
# Только если WSL ещё не установлен
wsl --install --no-distribution
~~~

Перезагрузить Windows, если потребовалось.

~~~powershell
wsl --update
wsl --set-default-version 2
wsl --status
wsl --version
wsl --list --verbose
~~~

#### Если WSL или Docker не запускается

PowerShell от администратора.

~~~powershell
dism.exe /Online /Get-FeatureInfo /FeatureName:VirtualMachinePlatform
dism.exe /Online /Get-FeatureInfo /FeatureName:Microsoft-Windows-Subsystem-Linux
bcdedit /enum '{current}' | Select-String hypervisorlaunchtype
Get-CimInstance Win32_ComputerSystem | Select-Object HypervisorPresent
~~~

Только если гипервизор отключён (Off) и его требуется включить:

~~~powershell
bcdedit /set '{current}' hypervisorlaunchtype auto
~~~

Перезагрузить Windows и повторить диагностику.

### 9.2. Docker и Git (однократно)

Установить [Docker Desktop](https://docs.docker.com/desktop/setup/install/windows-install/) (WSL 2, Linux containers) и [Git for Windows](https://git-scm.com/download/win). Открыть новый PowerShell.

~~~powershell
Start-Process "C:\Program Files\Docker\Docker\Docker Desktop.exe"
~~~

Дождаться запуска Docker.

~~~powershell
git --version
docker version
docker compose version
docker info --format 'OS: {{.OSType}}, Architecture: {{.Architecture}}'
~~~

Ожидается OS: linux. Отдельная Ubuntu, VS Code, Qt Creator и компилятор на Windows не требуются.

### 9.3. Получение проекта (однократно)

~~~powershell
New-Item -ItemType Directory -Force 'C:\Projects\C++' | Out-Null
Set-Location 'C:\Projects\C++'
git clone --branch main https://github.com/alexanderefimtsev/cpp-tcp-server-thread-pool.git
Set-Location cpp-tcp-server-thread-pool
~~~

### 9.4. Контейнер и сборка Release

Из корня проекта.

~~~powershell
docker compose up -d --build dev
docker compose ps
docker compose exec dev cmake --preset linux-release
docker compose exec dev cmake --build --preset linux-release --parallel
~~~

### 9.5. Полное тестирование (необязательно, сервер остановлен)

~~~powershell
docker compose exec dev bash -c 'set -o pipefail; mkdir -p tests/logs && ctest --preset linux-release --output-on-failure 2>&1 | tee tests/logs/windows_standalone_release_ctest.log'
~~~

Ожидается: 6 из 6 групп, 97 сценариев.

### 9.6. Запуск сервера (первое окно PowerShell)

~~~powershell
docker compose exec dev ./build/linux/release/socket_epoll
~~~

### 9.7. Проверка TCP (второе окно PowerShell)

~~~powershell
$port = 18082
$client = [System.Net.Sockets.TcpClient]::new()
try {
    $client.Connect("127.0.0.1", $port)
    $stream = $client.GetStream()
    $stream.ReadTimeout = 5000
    $data = [System.Text.Encoding]::ASCII.GetBytes("12 15 1000`n")
    $stream.Write($data, 0, $data.Length)
    $reader = [System.IO.StreamReader]::new($stream)
    $reader.ReadLine()
} finally {
    $client.Dispose()
}
~~~

Ожидается: RESULT 180.

### 9.8. Остановка (первое окно)

Нажать Ctrl+C.

~~~powershell
$LASTEXITCODE
docker compose exec dev pgrep -a -x socket_epoll
docker compose stop dev
docker compose ps -a
~~~

Код выхода сервера 0; pgrep не выводит процессов (его собственный код 1 — нормально).

### 9.9. Повторный запуск без сборки

Docker Desktop запущен, контейнер и результаты сборки сохранены.

~~~powershell
Set-Location 'C:\Projects\C++\cpp-tcp-server-thread-pool'
docker compose start dev
docker compose exec dev ./build/linux/release/socket_epoll
~~~

Если контейнер был удалён, вместо start выполнить docker compose up -d dev. При изменении исходников повторить сборку из раздела 9.4.


Сценарий с установленными WSL, Docker и Git полностью проверен 22.12.2026: сборка, CTest, TCP, корректное завершение, остановка контейнера, повторный запуск без пересборки и компиляции, повторная проверка TCP (RESULT 391) и окончательная остановка. Установка WSL без пользовательского дистрибутива на чистой машине отдельно ещё не проверена. Для запуска на Linux и macOS без IDE нужны аналогичные команды Compose, но этот сценарий проверим отдельно.

## 10. Расширения VS Code на хосте (необязательно для запуска без IDE)

Для описанного варианта разработки через Ubuntu на Windows установите расширения WSL и Dev Containers. В контейнере проект автоматически устанавливает Microsoft C/C++ и clangd. Ниже полный список 21 локального расширения из рабочего окружения Mac, который был воспроизведён на Windows. Остальные расширения необязательны для этого проекта (в том числе Dart, Flutter и WitcherScript). Выполните в PowerShell на Windows после установки VS Code; не в контейнере. Если code не найден, откройте новый PowerShell после установки VS Code с добавлением в PATH.

~~~powershell
code --install-extension ms-vscode.cpptools
code --install-extension ms-vscode.cpptools-extension-pack
code --install-extension ms-vscode.cpptools-themes
code --install-extension ms-vscode.cpp-devtools
code --install-extension llvm-vs-code-extensions.vscode-clangd
code --install-extension ms-vscode.cmake-tools
code --install-extension vadimcn.vscode-lldb
code --install-extension herrfroehlich.codegen-cpp
code --install-extension formulahendry.code-runner
code --install-extension ms-azuretools.vscode-containers
code --install-extension ms-vscode-remote.remote-containers
code --install-extension ms-vscode-remote.remote-wsl
code --install-extension ms-vscode.hexeditor
code --install-extension pdconsec.vscode-print
code --install-extension yzane.markdown-pdf
code --install-extension feiskyer.chatgpt-copilot
code --install-extension openai.chatgpt
code --install-extension openai.codex-audio
code --install-extension dart-code.dart-code
code --install-extension dart-code.flutter
code --install-extension nicollasricas.vscode-witcherscript
code --list-extensions
~~~

Для C++-подсказок в контейнере используется clangd; не включайте одновременно конкурирующие механизмы IntelliSense. Qt Creator для этого проекта не требуется.
