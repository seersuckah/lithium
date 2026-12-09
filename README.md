# Lithium 7

Lithium — бесплатная программа для Windows 11 в одном файле. Без установки, аккаунта и телеметрии. Код закрыт.

Она показывает состояние системы и даёт его менять: твики с откатом, службы, автозагрузка, обновления Windows, очистка диска, ассоциации файлов, сеть, отключение интернета для отдельных программ (NetBlock), светлая и тёмная тема по часам со своими обоями. Каждое действие пишется в журнал.

![Lithium 7: каталог твиков, тёмная тема](screenshot.png)

## Запуск

Нужна Windows 11 25H2 Pro или новее, x64, и права администратора. Видеокарта не нужна: без неё окно рисуется программно.

Скачайте `lithium.exe` и `lithium.exe.sha256` со страницы [Releases](../../releases) и сверьте хеш:

```powershell
Get-FileHash -Algorithm SHA256 .\lithium.exe
```

Если хеш не совпал, не запускайте файл. Если совпал, запустите программу и примите условия. В окне это правая кнопка мыши по кнопке «Принять». В консоли это команда `lithium eula` и слово `ПРИНИМАЮ`.

## Откат и удаление

Твики откатываются: до первого изменения Lithium запоминает исходное значение. Службы и автозагрузку можно включить обратно. Очистку диска и установленные обновления вернуть нельзя.

Согласие с условиями и настройки оформления лежат в `HKCU\Software\Lithium`. Исходные значения для отката лежат в `HKLM\SOFTWARE\Lithium\State`. Журнал пишется в `lithium.log` рядом с программой. Правила NetBlock в брандмауэре начинаются с `LithiumNB.`. Тема по часам ставит задачу планировщика `Lithium Appearance-…`.

Чтобы убрать всё, откатите твики, снимите правила NetBlock, выключите тему по часам, удалите обе ветки реестра и папку с программой.

## Условия

Программа бесплатна и поставляется как есть. Систему вы меняете на свой риск. Полные условия в [EULA.md](EULA.md).

## English

Lithium is a free Windows 11 tool in a single exe. No installer, no account, no telemetry. Closed source. It shows the system state and lets you change it: reversible tweaks, services, startup, Windows Update, disk cleanup, file associations, network, per-app internet blocking, and light or dark theme by the clock with its own wallpapers. Needs Windows 11 25H2 Pro or newer, x64, and admin rights. Check the SHA256 from the release page before running. Provided as is, see [EULA.md](EULA.md).
