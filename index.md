---
title: DuPanel — Privacy Policy
---

# DuPanel — Политика конфиденциальности / Privacy Policy

Дата вступления в силу / Effective date: 2 декабря 2026 / December 2, 2026
Разработчик / Developer: U-Said · Контакт / Contact: support@dupanel.dev

---

## Русский

**DuPanel** — двухпанельный файловый менеджер для Android и Windows. Эта политика объясняет, какие данные использует приложение.

### Какие данные мы собираем (Android)
**Никаких.** Приложение не собирает, не передаёт и не продаёт персональные данные. В нём нет рекламы, аналитики, отчётов о сбоях, проверки обновлений, учётных записей и сторонних SDK для сбора данных. Разработчик не получает никаких сведений о вас или ваших файлах.

### Файлы на устройстве (Android)
Приложение запрашивает разрешение **«Доступ ко всем файлам»** (MANAGE_EXTERNAL_STORAGE; на Android 10 и более ранних версиях — разрешения на чтение и запись памяти), потому что его основная функция — просмотр, копирование, перемещение, переименование, упаковка в ZIP и удаление файлов и папок во внутренней памяти, на SD-карте и USB-накопителях. Все действия выполняются на вашем устройстве и только по вашей команде. Файлы покидают устройство только когда вы сами копируете их на подключённый вами сервер или передаёте в другое приложение («Поделиться», «Открыть с помощью»). Разработчик их не получает.

### Сетевые подключения (Android)
Приложение выходит в сеть **только** для связи с серверами, которые вы сами указываете (SMB, FTP/FTPS, SFTP), — например, с вашим роутером, NAS или хостингом. Данные передаются напрямую между вашим устройством и этим сервером, без участия разработчика. Чтобы не вводить данные повторно, на устройстве сохраняются адрес сервера, порт, общая папка, имя пользователя и путь к файлу ключа SSH (если вы его указали), а также отпечатки ключей и сертификатов серверов, которым вы решили доверять. **Пароли и пароли ключей SSH не сохраняются**: они хранятся только в памяти, пока открыто соединение. Сам файл ключа SSH приложение не копирует — читает его по указанному пути при подключении. При обычном FTP (без TLS) пароль и файлы передаются без шифрования; для защищённой передачи используйте FTPS или SFTP.

### Другие приложения (Android)
Чтобы показать «Избранные приложения» и открыть файл в выбранной программе, DuPanel получает от Android список установленных приложений, которые можно запустить или которые умеют открывать файлы. Этот список не сохраняется и не покидает устройство; сохраняются только названия пакетов приложений, которые вы сами добавили в избранное, на панель или выбрали для открытия файлов. Разрешение на установку пакетов (REQUEST_INSTALL_PACKAGES) используется только тогда, когда вы сами открываете APK-файл, — чтобы передать его системному установщику Android.

### Уведомление плеера (Android)
Когда встроенный плеер воспроизводит аудио или видео, DuPanel показывает уведомление с элементами управления воспроизведением; те же элементы управления доступны на экране блокировки и с кнопок наушников. Для этого приложение использует фоновую службу воспроизведения (FOREGROUND_SERVICE_MEDIA_PLAYBACK) и, на Android 13 и новее, разрешение на уведомления (POST_NOTIFICATIONS) — его можно не давать, воспроизведение работает и без него. В уведомлении видны имя файла, название папки и обложка, если она есть в самом файле; эти сведения берутся из файла на устройстве, никуда не передаются и не сохраняются. Уведомление может быть видно на экране блокировки; скрыть его содержимое можно в настройках уведомлений Android.

### Хранение и удаление (Android)
Настройки хранятся в личной папке приложения на устройстве: оформление, колонки, панели и кнопки, избранные папки и приложения, открытые в панелях папки и сохранённая позиция, последние маски поиска и выделения, данные серверов (см. выше). Если в Android включено резервное копирование, система может сохранить эти настройки в вашем аккаунте Google; разработчик к ним доступа не имеет. Кнопки «Выход» и «Перезапуск» удаляют временные копии файлов и кеш приложения и очищают буфер обмена; история переходов по папкам хранится только в памяти и пропадает при закрытии. Все данные приложения удаляются при его удалении или через «Настройки Android → Приложения → DuPanel → Хранилище → Очистить хранилище». Ваши файлы в памяти устройства и на серверах при этом не затрагиваются.

### Windows

Этот раздел относится к DuPanel для Windows — к версии из Microsoft Store и к zip-версии, если не сказано иное.

#### Какие данные мы собираем
Никаких. Разработчик не собирает, не получает и не продаёт персональные данные через DuPanel для Windows. В нём нет рекламы, аналитики, отчётов о сбоях, проверки обновлений, учётной записи DuPanel и сторонних SDK для сбора данных. Ваши данные — файлы, имена пользователей и пароли — DuPanel передаёт только туда, куда вы сами укажете: на серверы, к которым вы подключаетесь, и в программы, которыми вы открываете файлы (см. «Сетевые подключения»). Ни разработчику, ни кому-либо ещё он ничего не отправляет. Microsoft Store и Windows могут по своим правилам передавать разработчику через Partner Center обобщённую статистику установок и отчёты о сбоях (в зависимости от ваших настроек диагностических данных Windows); DuPanel сам для этого ничего не отправляет.

#### Файлы на компьютере
DuPanel работает с файлами и папками на ваших дисках, съёмных носителях и в сетевых папках с правами вашей учётной записи Windows и только по вашей команде: просмотр, правка, копирование, перемещение, переименование, удаление, упаковка и распаковка, поиск, сравнение и синхронизация. Сам DuPanel не запрашивает прав администратора и никуда не отправляет ваши файлы. Они попадают только туда, куда вы их копируете или перемещаете (на другой диск, в сетевую папку или на подключённый вами сервер), или в программу, которой вы их передаёте (открытие файла, «Открыть с помощью», буфер обмена). Разработчик их не получает.

#### Сетевые подключения
DuPanel выходит в сеть только для связи с файловыми серверами, которые выбрали вы: сетевыми папками SMB, серверами FTP/FTPS и SFTP, которые вы сами указываете (например, с вашим роутером, NAS или хостингом), и сетевыми дисками, уже подключёнными в Windows. Данные передаются напрямую между вашим компьютером и этим сервером, без участия разработчика. Сетевые папки SMB открывает сама Windows. Без имени пользователя она входит под вашей текущей учётной записью Windows или с сохранёнными в Windows учётными данными, так же, как Проводник. Если вы ввели имя и пароль, DuPanel передаёт их Windows (команде «net use»). Windows держит это подключение до выхода из учётной записи и не восстанавливает его при следующем входе. Пока подключение открыто, этой сетевой папкой могут пользоваться и другие ваши программы, как после входа через Проводник. Если сервер FTP не поддерживает TLS, пароль и файлы передаются без шифрования; для защищённой передачи используйте FTPS или SFTP.

#### Что DuPanel хранит на компьютере
Один файл настроек — DuPanel.json (если он повреждён, DuPanel оставляет рядом его копию DuPanel.json.bad). В нём:
- язык, оформление, колонки, панели кнопок, горячие клавиши и другие настройки программы;
- избранные папки и папки, добавленные вами на полосу дисков, добавленные вами внешние программы, внешний редактор и то, какой программой или каким видом открывается каждый тип файлов;
- открытые в панелях папки — последнего сеанса и сохранённой позиции (с именем файла под курсором и именами до 2000 выделенных файлов), положение окна;
- последние маски поиска и выделения;
- настройки просмотра и проигрывателя (размер шрифта, громкость, скорость);
- место остановки в последних (до 50) воспроизведённых аудио- и видеофайлах длительностью от 2 минут (путь к файлу и время);
- данные серверов: протокол, название (если вы его дали), адрес, порт, общая папка, имя пользователя и путь к файлу ключа SSH, если вы его указали;
- отпечатки ключей и сертификатов серверов, которым вы решили доверять.

Пароли и пароли ключей SSH не сохраняются: они хранятся только в памяти, пока открыто соединение. Сам файл ключа SSH приложение не копирует — читает его по указанному пути при подключении. История переходов по папкам хранится только в памяти. DuPanel.json — обычный текстовый файл без паролей. В версии из Microsoft Store и в %APPDATA%\DuPanel его защищают права доступа вашей учётной записи Windows; рядом с DuPanel.exe он защищён только правами этой папки, а на флешке с FAT32 или exFAT — никак. Сохранённые подключения можно удалить в «Настройки → Сохранённые подключения», сохранённую позицию — командой «Забыть сохранённую позицию»; если удалить DuPanel.json, все настройки вернутся к исходным.

#### Где хранятся настройки
- Версия из Microsoft Store: %LOCALAPPDATA%\DuPanel. Windows обычно держит эту папку в личных данных пакета DuPanel (в %LOCALAPPDATA%\Packages\NoteForce.DuPanel_603epfywbe6m0) и удаляет её вместе с программой.
- Zip-версия: DuPanel.json рядом с DuPanel.exe. Если в эту папку нельзя записывать, файл лежит в %APPDATA%\DuPanel; при установке через winget, Scoop или Chocolatey — тоже в %APPDATA%\DuPanel. Если вы носите zip-версию на флешке, файл настроек с адресами серверов и именами пользователей переносится вместе с ней. Чтобы удалить данные zip-версии, удалите вместе с программой файл DuPanel.json или папку %APPDATA%\DuPanel.

#### Временные копии
Чтобы показать, изменить или открыть файл с сервера или из архива, DuPanel делает временную копию во временной папке Windows (%TEMP%). Копии удаляются, когда больше не нужны, и обычно — при закрытии DuPanel. Копии, оставшиеся в %TEMP%\DuPanel после сбоя, удаляются при одном из следующих запусков, если им больше суток; прочие остатки в %TEMP% можно удалить «Контролем памяти» или «Очисткой диска» Windows.

#### Буфер обмена
В Windows команды «Выход» и «Перезапуск» не очищают буфер обмена: скопированные файлы и пути остаются доступными для вставки в другие программы.

#### Ссылки
В окне «О программе» DuPanel для Windows есть ссылки на сайт dupanel.dev, на эту политику и на страницу добровольного доната стороннего платёжного сервиса. Они открываются в вашем браузере, и дальше действуют правила и политика конфиденциальности открытого сайта. DuPanel не добавляет к этим ссылкам никаких сведений о вас. Донат добровольный и ничего в программе не открывает.

#### Удаление
При удалении версии из Microsoft Store Windows удаляет программу и, как правило, её настройки (см. «Где хранятся настройки»). Ваши файлы на дисках и серверах при этом не затрагиваются.

### Дети
Приложение не предназначено для детей и не собирает данные детей.

### Изменения
При изменении политики новая версия будет опубликована по этой же ссылке с новой датой.

### Контакты
Вопросы о конфиденциальности: **support@dupanel.dev**

---

## English

**DuPanel** is a dual-pane file manager for Android and Windows. This policy explains what data the app uses.

### Data we collect (Android)
**None.** The app does not collect, transmit or sell any personal data. It contains no ads, no analytics, no crash reporting, no update checks, no accounts and no third-party data-collection SDKs. The developer receives no information about you or your files.

### Files on your device (Android)
The app requests **All files access** (MANAGE_EXTERNAL_STORAGE; on Android 10 and earlier, the storage read/write permissions) because its core purpose is to browse, copy, move, rename, zip and delete files and folders in internal storage, on SD cards and USB drives. All operations run on your device and only when you ask for them. Files leave the device only when you yourself copy them to a server you connected to, or hand them to another app ("Share", "Open with"). The developer never receives them.

### Network connections (Android)
The app uses the network **only** to connect to servers you enter yourself (SMB, FTP/FTPS, SFTP) — for example your router, NAS or web hosting. Data goes directly between your device and that server; the developer is not involved. So that you don't have to type them again, the app stores on the device the server address, port, shared folder, user name and the path to your SSH key file (if you set one), and the fingerprints of server keys and certificates you chose to trust. **Passwords and SSH key passphrases are not stored**: they are kept in memory only while the connection is open. The app does not copy your SSH key file; it reads it from the path you gave when connecting. Plain FTP (without TLS) sends the password and files unencrypted; use FTPS or SFTP for protected transfers.

### Other apps (Android)
To show "Favorite apps" and to open a file in an app you choose, DuPanel gets from Android the list of installed apps that can be launched or can open files. This list is not saved and never leaves the device; only the package names of apps you add to favorites or a toolbar, or choose for opening files, are saved. The install-packages permission (REQUEST_INSTALL_PACKAGES) is used only when you open an APK file yourself, to hand it to the Android system installer.

### Player notification (Android)
While the built-in player plays audio or video, DuPanel shows a notification with playback controls; the same controls work on the lock screen and from headset buttons. For this the app uses a media playback foreground service (FOREGROUND_SERVICE_MEDIA_PLAYBACK) and, on Android 13 and later, the notification permission (POST_NOTIFICATIONS) — you may refuse it, playback works without it. The notification shows the file name, the folder name and the cover picture if the file itself contains one; this information is read from the file on your device and is neither sent anywhere nor stored. The notification may be visible on the lock screen; you can hide its content in Android's notification settings.

### Storage and deletion (Android)
Settings are stored in the app's private folder on the device: appearance, columns, toolbars, favorite folders and apps, the folders open in the panels and the saved panel position, recent search and selection masks, and server details (see above). If Android backup is turned on, the system may back these settings up to your Google account; the developer has no access to them. The "Exit" and "Restart" buttons delete temporary file copies and the app cache and clear the clipboard; the folder navigation history is kept in memory only and is gone when the app closes. All app data is removed when you uninstall the app or via Android Settings → Apps → DuPanel → Storage → Clear storage. Your own files on the device and on servers are not affected.

### Windows

This section is about DuPanel for Windows: the Microsoft Store version and the zip version, unless stated otherwise.

#### Data we collect
None. The developer does not collect, receive or sell any personal data through DuPanel for Windows. It contains no ads, no analytics, no crash reporting, no update checks, no DuPanel account and no third-party data-collection SDKs. DuPanel sends your data (files, user names and passwords) only where you direct it: to the servers you connect to and to the programs you open files with (see "Network connections"). It never sends anything to the developer or to anyone else. Microsoft Store and Windows may, under Microsoft's own terms, give the developer aggregated install statistics and crash reports through Partner Center (depending on your Windows diagnostic data settings); DuPanel itself sends nothing for this.

#### Files on your computer
DuPanel works with files and folders on your drives, removable media and network folders with the permissions of your Windows user account, and only when you ask it to: view, edit, copy, move, rename, delete, pack and unpack, search, compare and sync. DuPanel itself never asks for administrator rights and never sends your files anywhere on its own. They go only where you copy or move them (another drive, a network folder or a server you connected to) or to a program you hand them to (opening a file, "Open with", the clipboard). The developer never receives them.

#### Network connections
DuPanel uses the network only to reach file servers you choose: SMB network folders, FTP/FTPS and SFTP servers you enter yourself (for example your router, NAS or web hosting), and network drives already connected in Windows. Data goes directly between your computer and that server; the developer is not involved. SMB network folders are opened by Windows itself. Without a user name, Windows uses your current Windows account or credentials saved in Windows, just as File Explorer does. If you enter a user name and password, DuPanel passes them to Windows (the "net use" command). Windows keeps this connection until you sign out of Windows and does not restore it at your next sign-in. While it is open, your other programs can use this network folder too, as after signing in through File Explorer. If an FTP server does not support TLS, the password and files are sent unencrypted; use FTPS or SFTP for protected transfers.

#### What DuPanel keeps on your computer
One settings file, DuPanel.json (if it is damaged, DuPanel keeps a copy next to it, DuPanel.json.bad). It holds:
- language, appearance, columns, toolbars, keyboard shortcuts and other program settings;
- favorite folders and folders you added to the drive bar, the external programs you added, your external editor, and which program or view opens each file type;
- the folders open in the panels, for the last session and the saved position (including the name of the file under the cursor and the names of up to 2,000 marked files), and the window position;
- recent search and selection masks;
- viewer and player preferences (font size, volume, speed);
- where you stopped in up to 50 recently played audio or video files that are 2 minutes or longer (file path and time);
- server details: protocol, name (if you gave one), address, port, shared folder, user name, and the path to your SSH key file if you set one;
- fingerprints of server keys and certificates you chose to trust.

Passwords and SSH key passphrases are not stored: they are kept in memory only while the connection is open. The app does not copy your SSH key file; it reads it from the path you gave when connecting. The folder navigation history is kept in memory only. DuPanel.json is a plain-text file with no passwords in it. In the Microsoft Store version and in %APPDATA%\DuPanel it is protected by the permissions of your Windows user account; next to DuPanel.exe it is protected only by that folder's permissions, and on a FAT32 or exFAT USB stick not at all. You can delete saved connections in Settings → Saved connections, and the saved position with "Forget the saved position"; if you delete DuPanel.json, all settings return to their defaults.

#### Where the settings are
- Microsoft Store version: %LOCALAPPDATA%\DuPanel. Windows normally keeps this folder in DuPanel's private package data (under %LOCALAPPDATA%\Packages\NoteForce.DuPanel_603epfywbe6m0) and deletes it when you uninstall DuPanel.
- Zip version: DuPanel.json next to DuPanel.exe. If that folder cannot be written to, the file is in %APPDATA%\DuPanel; when DuPanel is installed with winget, Scoop or Chocolatey, it is also in %APPDATA%\DuPanel. If you carry the zip version on a USB stick, the settings file with your server addresses and user names travels with it. To remove the zip version's data, delete DuPanel.json or the %APPDATA%\DuPanel folder together with the program.

#### Temporary copies
To view, edit or open a file from a server or from an archive, DuPanel makes a temporary copy in the Windows temporary folder (%TEMP%). Copies are deleted when no longer needed, and normally when you close DuPanel. Copies left in %TEMP%\DuPanel after a crash are deleted on a later start, once they are a day old; other leftovers in %TEMP% can be removed with Windows Storage Sense or Disk Cleanup.

#### Clipboard
On Windows, "Exit" and "Restart" do not clear the clipboard: files and paths you copied stay available for pasting in other programs.

#### Links
The About window of DuPanel for Windows contains links to the website dupanel.dev, to this policy and to a voluntary donation page of a third-party payment service. They open in your web browser, and the terms and privacy policy of the website you open then apply. DuPanel adds no information about you to these links. The donation is voluntary and unlocks nothing in the app.

#### Uninstalling
When you uninstall the Microsoft Store version, Windows removes the program and, as a rule, its settings (see "Where the settings are"). Your own files on disks and servers are not affected.

### Children
The app is not directed at children and does not collect children's data.

### Changes
If this policy changes, the new version will be published at the same address with a new date.

### Contact
Privacy questions: **support@dupanel.dev**
