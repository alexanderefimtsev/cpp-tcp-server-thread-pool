# Windows — запуск cpp-tcp-server-thread-pool без VS Code

Все команды — в PowerShell. Выполнять блоки по порядку, только при выполнении указанных условий.

## 1. Подготовка Windows (однократно)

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

### Если WSL или Docker не запускается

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

## 2. Docker и Git (однократно)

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

## 3. Получение проекта (однократно)

~~~powershell
New-Item -ItemType Directory -Force 'C:\Projects\C++' | Out-Null
Set-Location 'C:\Projects\C++'
git clone --branch main https://github.com/alexanderefimtsev/cpp-tcp-server-thread-pool.git
Set-Location cpp-tcp-server-thread-pool
~~~

## 4. Контейнер и сборка Release

Из корня проекта.

~~~powershell
docker compose up -d --build dev
docker compose ps
docker compose exec dev cmake --preset linux-release
docker compose exec dev cmake --build --preset linux-release --parallel
~~~

## 5. Полное тестирование (необязательно, сервер остановлен)

~~~powershell
docker compose exec dev bash -c 'set -o pipefail; mkdir -p tests/logs && ctest --preset linux-release --output-on-failure 2>&1 | tee tests/logs/windows_standalone_release_ctest.log'
~~~

Ожидается: 6 из 6 групп, 97 сценариев.

## 6. Запуск сервера (первое окно PowerShell)

~~~powershell
docker compose exec dev ./build/linux/release/socket_epoll
~~~

## 7. Проверка TCP (второе окно PowerShell)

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

## 8. Остановка (первое окно)

Нажать Ctrl+C.

~~~powershell
$LASTEXITCODE
docker compose exec dev pgrep -a -x socket_epoll
docker compose stop dev
docker compose ps -a
~~~

Код выхода сервера 0; pgrep не выводит процессов (его собственный код 1 — нормально).

## 9. Повторный запуск без сборки

Docker Desktop запущен, контейнер и результаты сборки сохранены.

~~~powershell
Set-Location 'C:\Projects\C++\cpp-tcp-server-thread-pool'
docker compose start dev
docker compose exec dev ./build/linux/release/socket_epoll
~~~

Если контейнер был удалён, вместо start выполнить docker compose up -d dev. При изменении исходников повторить сборку из шага 4.

---

Проверено 22.12.2026: сборка, CTest, TCP (RESULT 180), корректное завершение, остановка контейнера, повторный запуск без сборки, TCP (RESULT 391) и окончательная остановка. Установка WSL без отдельного дистрибутива на чистой машине отдельно не проверена. Подробности и диагностика: [deployment.md](deployment.md).
