# Casflow

**Голосовой P2P-чат для Windows 10 и 11. Соберите друзей в эфире на своём ПК или подключитесь через VPS.**

[![Скачать Casflow](https://img.shields.io/badge/%D0%A1%D0%BA%D0%B0%D1%87%D0%B0%D1%82%D1%8C-GitHub%20Releases-345B85?style=flat-square&logo=github&logoColor=white)](https://github.com/igorb05/casflow/releases)
![Windows 10 и 11, x64](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-2563A6?style=flat-square)
![Релиз](https://img.shields.io/badge/status-release-2E7D56?style=flat-square)
![Core: Rust](https://img.shields.io/badge/core-Rust-B85735?style=flat-square&logo=rust&logoColor=white)
![Frontend: WinUI 3](https://img.shields.io/badge/frontend-WinUI%203-2563A6?style=flat-square)

[English](README.en.md) · [Установка](#установка) · [Relay на VPS](#relay-на-своём-vps)

В эти тёмные времена ничего не бывает стабильно. Провайдеры часто режут соединения, и порой из-за этого не подключается даже голосовой чат Steam. Discord тоже бывает барахлит... и обходы не всегда спасают. Поэтому было решено создать свою независимую альтернативу для бесперебойной связи. Конечно же, с помощью ИИ – 90% работы было на нём. Скажем спасибо Claude за архитектуру приложения (а Anthropic — за бан), DeepSeek с его бесконечными лимитами — за всю грязную работу, а Codex — за рефакторинг и доработку проекта до идеала. На каждом этапе агенты руководствались скиллами – [$rust](https://github.com/leonardomso/rust-skills) и [$win-ui](https://github.com/microsoft/win-dev-skills).

В эфире пока что **пять мест**: пять человек или четыре человека и наш радиобот Бадди. Бадди был придуман как альтернатива музыкальным ботам из Discord, только немного попроще. Он живёт в панели «Эфир», танцует под музыку и засыпает после трёх минут паузы... как настоящий космический питомец! Встроенное шумоподавление приглушает клавиатуру и фоновый шум, чтобы друзья лучше слышали именно вас, а не кликанье мыши или иные помехи. После трёх минут без речи рядом с ником появляется бейдж **AFK** (больше не придётся кричать «Ты здесь?!»). Он исчезает, когда участник снова говорит. Чтобы собрать экипаж, достаточно выбрать имя, создать эфир и отправить приглашение.

Голос, радио и команды в защищённых прямых и облачных комнатах передаются через TLS 1.3. Зелёная точка в истории показывает, что сохранённая комната открыта. Для проверки нужен хост или relay.

<p align="center">
  <img src="screenshots/start-ru.jpg" width="49%" alt="Стартовый экран Casflow с кнопками создания эфира и входа по коду">
  <img src="screenshots/room-ru.jpg" width="49%" alt="Голосовой эфир Casflow с четырьмя участниками и радиоботом Бадди">
</p>

## Установка

1. Откройте [Releases](https://github.com/igorb05/casflow/releases) и скачайте `Casflow-Setup-<версия>.exe` из раздела **Assets** нужного выпуска.
2. Запустите установщик и откройте **Casflow** из меню «Пуск». Установка идёт для текущего пользователя и не требует прав администратора. Установщик не подписан, поэтому Windows может показать предупреждение SmartScreen.
3. Введите имя и нажмите **Создать эфир**. В комнате нажмите **Пригласить** и отправьте ссылку друзьям. Им нужно открыть **Войти по коду** и вставить её целиком.

При прямом подключении компьютер создателя должен оставаться включённым, а Casflow — запущенным. Чтобы друзья могли войти из другой сети, на домашнем роутере может понадобиться проброс порта `5555/TCP` на ПК. Если провайдер использует общий внешний IP (CGNAT) или входящие подключения недоступны, создайте комнату через relay или используйте «белый» IP-адрес.

## Локальные данные

Casflow не требует аккаунта и не отправляет телеметрию. Пинг и скорость передачи данных на экране эфира – локальные показатели соединения. По кнопке **Проверить обновления** приложение обращается к GitHub, а при включении радио хост или relay подключается к выбранной станции.

| Что хранится | Где искать |
| --- | --- |
| Приложение | `%LOCALAPPDATA%\Programs\Casflow` по умолчанию |
| Имя, тема, настройки звука и история комнат | В профиле Windows, в `HKCU\Software\Casflow\Casflow`. Если запись в реестр недоступна, ищите `settings.json` рядом с приложением, в `%LOCALAPPDATA%\Casflow` или `casflow-settings.json` в `%TEMP%`. |
| Локальный журнал для диагностики | `%LOCALAPPDATA%\Casflow\core.log` |

Радио воспроизводится потоком и не создаёт кэш записей на диске. Чтобы обновиться, запустите установщик новой версии. При удалении Casflow предложит отдельно стереть настройки из реестра.

## Relay на своём VPS

Для защищённого эфира нужен Casflow **v1.0.0 или новее** на каждом ПК и Linux relay. Команды рассчитаны на Ubuntu 22.04 или новее, x86-64, с systemd. Установите `openssl`, если его ещё нет. Скачайте [`Casflow-Relay-v1.0.0-linux-x86_64.tar.gz`](deploy/Casflow-Relay-v1.0.0-linux-x86_64.tar.gz), передайте на VPS и распакуйте.

### 1. Установите relay и создайте ключ TLS

```bash
sudo install -m 755 casflow-relay /usr/local/bin/casflow-relay
id -u voicechat-relay >/dev/null 2>&1 || sudo useradd --system --no-create-home --shell /usr/sbin/nologin voicechat-relay
sudo install -d -o root -g voicechat-relay -m 750 /etc/casflow-relay
sudo sh -c 'umask 077; test -s /etc/casflow-relay/tls-key.der ||
  openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:prime256v1 |
  openssl pkcs8 -topk8 -nocrypt -outform DER -out /etc/casflow-relay/tls-key.der'
sudo chown root:voicechat-relay /etc/casflow-relay/tls-key.der
sudo chmod 640 /etc/casflow-relay/tls-key.der
```

Сохраните файл TLS-ключа между обновлениями. Если сменить ключ, старые приглашения этого relay перестанут проходить проверку подлинности.

### 2. Задайте ключ создания комнат и запустите службу

Создайте файл `/etc/casflow-relay.env` с правами `600` и строкой `CASFLOW_RELAY_KEY=ваш_ключ`. Значение можно получить через `openssl rand -hex 16`. Служба из архива слушает `5556/TCP`. Откройте этот порт в панели VPS и брандмауэре.

```bash
sudo install -m 644 casflow-relay-tls.service /etc/systemd/system/casflow-relay-tls.service
sudo systemctl daemon-reload
sudo systemctl enable --now casflow-relay-tls.service
sudo journalctl -u casflow-relay-tls.service -n 25 --no-pager
```

### 3. Создайте эфир

Скопируйте отпечаток из строки `TLS 1.3 fingerprint:` в журнале. В Casflow выберите **К серверу**, вставьте `tls://адрес_VPS:5556#отпечаток`, введите ключ создания комнат и выберите **Создать новую комнату на сервере**. Отправьте друзьям приглашение `casflow:v3:…`. Им достаточно вставить ссылку целиком.

TLS защищает канал до VPS. Relay принимает и пересылает аудио, поэтому оператор VPS остаётся доверенной стороной.
