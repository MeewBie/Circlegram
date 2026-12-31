# Circlegram 1.1.0 — details-ui5

## ⬇ Скачать приложение / Download app

[![Скачать Circlegram для Windows / Download Circlegram for Windows](https://img.shields.io/badge/⬇_Скачать_Circlegram_для_Windows_·_Download-100_MB-238636?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/MeewBie/Circlegram/releases/download/v1.1.0/Circlegram-1.1.0-windows-x64-portable-details-ui5.zip)

**[⬇ Скачать готовое приложение / Download ready-to-run app (~100 MB)](https://github.com/MeewBie/Circlegram/releases/download/v1.1.0/Circlegram-1.1.0-windows-x64-portable-details-ui5.zip)**

> **До публикации / Before publication:** постоянная кнопка выше заработает после публикации `v1.1.0`. Пока владелец может **[скачать приложение из черновика / download the app from the draft](https://github.com/MeewBie/Circlegram/releases/download/untagged-92ad0e34f691b8d9de65/Circlegram-1.1.0-windows-x64-portable-details-ui5.zip)**, войдя в GitHub. The permanent button above becomes available when `v1.1.0` is published; the draft download requires the owner's GitHub session.

**Скачайте только / Download only:** `Circlegram-1.1.0-windows-x64-portable-details-ui5.zip` (**~100 MB**).

**RU:** Это готовое приложение. Распакуйте весь архив и запустите `Circlegram.exe`. Отдельно скачивать GIF, инструкцию или исходники не нужно. **Code → Download ZIP — не приложение**, а содержимое репозитория. Пока выпуск находится в черновике, загрузки видны только владельцу.

**EN:** This is the ready-to-run app. Extract the entire archive and run `Circlegram.exe`. You do not need to download GIFs, instructions or source code separately. **Code → Download ZIP is not the app**; it downloads repository files. While the release is a draft, downloads are visible only to the owner.

---

[English](#english) · [Русский](#русский)

## English

An unofficial Windows x64 client based on Telegram Desktop 7.5.4, with an enhanced video-message player. Uses the Telegram API. Not affiliated with Telegram and not an official Telegram release.

### What's changed

Circlegram changes dated December 31, 2026:
- Enlarge, move and resize round video messages in chats.
- Detailed playback with seeking, pause, volume and playback-speed controls.
- An always-on-top mini-player with navigation between video messages.
- Improved playback smoothness in the detailed player and mini-player.

### Demos / Демонстрации

**1. In-chat video message: move and resize / Кружок в чате: перемещение и изменение размера**

![In-chat video message: move and resize / Кружок в чате](https://github.com/MeewBie/Circlegram/raw/main/media/test_1.gif)

**2. Detailed player / Детальный просмотр**

![Detailed player / Детальный просмотр](https://github.com/MeewBie/Circlegram/raw/main/media/test_2.gif)

**3. Mini-player above other apps / Мини-плеер поверх других приложений**

![Always-on-top mini-player / Мини-плеер поверх приложений](https://github.com/MeewBie/Circlegram/raw/main/media/test_3.gif)

### Download and setup

1. Open [Releases](https://github.com/MeewBie/Circlegram/releases) and download `Circlegram-1.1.0-windows-x64-portable-details-ui5.zip`.
2. Extract the **entire** ZIP into a writable folder. Keep the `modules` folder and included license files.
3. Run `Circlegram.exe` and sign in to your own account.

The source archive is for building or inspecting the app; it is not required to run it. `SHA256SUMS.txt` contains the checksums of the two release ZIPs.

### Controls and profile

- **In chat:** move and resize the enlarged video message with the mouse.
- **Detailed player:** W/↑ selects the previous video message; S/↓ selects the next.
- **Mini-player:** use the ↑/↓ buttons. The lock is closed by default.
- **Open lock:** enables global ↑/↓ shortcuts, including while using other apps. Close the lock to restore normal arrow-key behavior. W/S do not work in the mini-player.
- **Pause:** use the pause button, Space, or click the video. **Close:** Esc or the close button.
- Video-message size and position are remembered until the app closes.

Your profile is stored in `CirclegramData` beside the EXE. **Do not share a used portable folder**, and do not copy your official Telegram profile into it. To move your installation, close Circlegram and move the whole folder. The `-workdir` parameter is ignored.

### Limitations and licenses

The EXE is unsigned, so Windows SmartScreen may show a warning. Do not disable Windows security. Automatic updates and crash-report submission are disabled. A clean Windows installation and every DPI configuration have not been tested.

Circlegram is distributed under **GPL-3.0-or-later with the OpenSSL exception**; see [LICENSE](LICENSE) and [LEGAL](LEGAL). Full license texts and third-party notices are included in the ZIPs. Libraries, fonts and Microsoft DLLs retain their own license terms.

Corresponding sources are supplied as `Circlegram-1.1.0-source-details-ui5.zip` alongside the portable ZIP in Releases. The repository currently contains documentation and demos; the source ZIP contains the source bundle. Building requires your own Telegram API credentials. A full rebuild from the supplemented source archive has not been performed.

## Русский

Неофициальный клиент для Windows x64 на базе Telegram Desktop 7.5.4 с расширенным плеером видеокружков. Использует Telegram API. Не связан с Telegram и не является официальным выпуском.

### Что изменено

Изменения Circlegram от 31.12.2026:
- Увеличение, перемещение и изменение размера видеокружков в чате.
- Детальный просмотр с перемоткой, паузой, громкостью и скоростью.
- Мини-плеер поверх других приложений с переключением кружков.
- Улучшена плавность воспроизведения детального и мини-плеера.

Три GIF с демонстрациями находятся выше, в разделе **Demos / Демонстрации**: кружок в чате, детальный просмотр и мини-плеер поверх приложений.

### Скачивание и запуск

1. Откройте [Releases](https://github.com/MeewBie/Circlegram/releases) и скачайте `Circlegram-1.1.0-windows-x64-portable-details-ui5.zip`.
2. **Полностью** распакуйте ZIP в папку с правом записи. Сохраните папку `modules` и файлы лицензий.
3. Запустите `Circlegram.exe` и войдите в свой аккаунт.

Архив исходников нужен для сборки или изучения приложения; для запуска скачивать его необязательно. `SHA256SUMS.txt` содержит контрольные суммы двух ZIP релиза.

### Управление и профиль

- **В чате:** перемещайте увеличенный кружок и меняйте его размер мышью.
- **Детальный просмотр:** W/↑ — предыдущий кружок, S/↓ — следующий.
- **Мини-плеер:** кнопки ↑/↓; замок по умолчанию закрыт.
- **Открытый замок:** включает глобальные ↑/↓, в том числе в других приложениях. Закройте замок для обычной работы клавиш. W/S в мини-плеере не действуют.
- **Пауза:** кнопка, пробел или нажатие на видео. **Закрытие:** Esc или крестик.
- Размер и положение кружка сохраняются до закрытия приложения.

Профиль хранится в `CirclegramData` рядом с EXE. **Не передавайте использованную portable-папку другим людям** и не копируйте в неё профиль официального Telegram. Для переноса закройте Circlegram и переместите всю папку. Параметр `-workdir` игнорируется.

### Ограничения и лицензии

EXE не подписан: возможен SmartScreen. Не отключайте защиту Windows. Автообновление и отправка отчётов о сбоях отключены. Чистая Windows и все варианты DPI не проверены.

Circlegram распространяется по **GPL-3.0-or-later с исключением для OpenSSL**; см. [LICENSE](LICENSE) и [LEGAL](LEGAL). Полные тексты лицензий и сторонние уведомления включены в ZIP. Библиотеки, шрифты и DLL Microsoft сохраняют свои условия лицензирования.

Соответствующие исходники доступны в `Circlegram-1.1.0-source-details-ui5.zip` рядом с portable ZIP в Releases. Сейчас репозиторий содержит документацию и демонстрации; комплект исходников находится в source ZIP. Для сборки нужны собственные Telegram API credentials. Полная пересборка из дополненного архива исходников не выполнялась.
