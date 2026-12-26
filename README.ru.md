[English](README.md) | **Русский**

# Restoid
Комплексный шифрованный бэкап данных Android с дедупликацией на базе [`restic`](https://github.com/restic/restic/).

[![Загрузки на F-Droid](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fhddq%2Frestoid%2Frefs%2Fheads%2Ffdroid-stats%2Ffdroid-downloads.json&query=%24.total_downloads&logo=fdroid&label=F-Droid%20downloads)](https://f-droid.org/packages/io.github.hddq.restoid)
[![Загрузки на GitHub](https://img.shields.io/github/downloads/hddq/restoid/total?logo=github&label=GitHub%20downloads)](https://github.com/hddq/restoid/releases)
[![GitHub Sponsors](https://img.shields.io/github/sponsors/hddq?logo=githubsponsors&label=Sponsor)](https://github.com/sponsors/hddq)
[![Liberapay](https://img.shields.io/liberapay/patrons/hddq.svg?logo=liberapay)](https://liberapay.com/hddq/)

Restoid — бесплатное приложение для создания бэкапов (резервного копирования) на Android с открытым исходным кодом, построенное на базе restic. Бэкапы шифруются, дедуплицируются и сохраняются в стандартный репозиторий restic, который можно открыть на любом компьютере через `restic` CLI.

## 📥 Скачать

<p align="center">
  <a href="https://f-droid.org/packages/io.github.hddq.restoid"><img src="assets/badges/get-it-on-fdroid.png" alt="Скачать в F-Droid" height="40"></a>&nbsp;
  <a href="https://github.com/hddq/restoid/releases"><img src="assets/badges/get-it-on-github.svg" alt="Скачать на GitHub" height="40"></a>&nbsp;
  <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22io.github.hddq.restoid%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2Fhddq%2Frestoid%22%2C%22author%22%3A%22hddq%22%2C%22name%22%3A%22Restoid%22%2C%22additionalSettings%22%3A%22%7B%5C%22apkFilterRegEx%5C%22%3A%5C%22app-standard-.%2A%5C%5C%5C%5C.apk%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Atrue%7D%22%7D"><img src="assets/badges/get-it-on-obtainium.png" alt="Скачать в Obtainium" height="40"></a>
</p>

<p align="center">
  Обновления в официальном F-Droid могут выходить с задержкой. Чтобы получать сборки сразу из CI, <a href="https://fdroid.link/#https://fdroid.hddq.org/repo?fingerprint=A0B4263C095D99C34423F4171D458930CD4167C154A79D38DFC9F6EC0925A595">добавьте пользовательский репозиторий</a>
</p>

## 📸 Скриншоты

<p align="center">
  <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/1.png" alt="Скриншот Restoid 1" width="32%" />
  <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/2.png" alt="Скриншот Restoid 2" width="32%" />
  <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/3.png" alt="Скриншот Restoid 3" width="32%" />
</p>

<details>
  <summary>Ещё скриншоты</summary>

  <p align="center">
    <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/4.png" alt="Скриншот Restoid 4" width="32%" />
    <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/5.png" alt="Скриншот Restoid 5" width="32%" />
    <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/6.png" alt="Скриншот Restoid 6" width="32%" />
  </p>

  <p align="center">
    <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/7.png" alt="Скриншот Restoid 7" width="32%" />
    <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/8.png" alt="Скриншот Restoid 8" width="32%" />
    <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/9.png" alt="Скриншот Restoid 9" width="32%" />
  </p>
</details>

## ✨ Возможности

**Что можно сохранять в бэкап**
* **Приложения** (с root или Shizuku): APK, OBB и разрешения через Shizuku; с root-доступом — также данные приложений, внешние и медиаданные, SSAID, сетевые ограничения, данные системных приложений и опциональные ключи [SoftKeystore](https://github.com/hddq/SoftKeystore).
* **Исключения для приложений**: пропуск выбранных файлов и папок внутри приложения (например, кэша медиафайлов мессенджера) с сохранением баз данных и настроек.
* **Предупреждения о Keystore** (root, Android 12+): приложения, чьи данные зашифрованы ключами Android Keystore, помечаются значком предупреждения при создании бэкапа или восстановлении, поскольку такие данные могут не работать на новом устройстве или в другом профиле пользователя.
* **Файлы**: любые папки на устройстве — фотографии, документы, загрузки.
* **Личные данные**: контакты, журнал вызовов, SMS, MMS, календари и обои.
* **Системные данные** (с root или Shizuku): Health Connect (Android 16+), настройки Android и сети Wi-Fi.

**Куда сохраняются бэкапы**
* Внутренняя память, SD-карта или USB-накопитель
* SFTP, REST-сервер и S3-совместимые хранилища (MinIO, Garage, Backblaze B2, Cloudflare R2, Wasabi)
* Google Диск, OneDrive, Dropbox, WebDAV, Nextcloud и десятки других сервисов через встроенный [`rclone`](https://rclone.org/)

**Как это работает**
* Загружаются только изменённые данные, а снимки используют общее хранилище.
* Пресеты и расписания запускают бэкапы автоматически — при желании только во время зарядки или в безлимитных сетях.
* Восстанавливайте всё целиком, данные одного приложения, отдельную папку или сообщения.
* Политики хранения и проверки поддерживают репозиторий в исправном состоянии.
* Никакой привязки к приложению: просматривайте, монтируйте (`restic mount`) или восстанавливайте снимки на Linux, macOS или Windows без телефона.
* Без рекламы, аналитики и трекеров.

## ⚠️ Ограничения

* **Android Keystore**: приложения, которые шифруют локальные данные с помощью аппаратного Android Keystore, невозможно восстановить после чистой прошивки или на новом устройстве. Эти ключи никогда не покидают защищённое хранилище устройства, поэтому зашифрованные ими данные не сможет расшифровать ни одно приложение для бэкапа — это ограничение платформы Android, а не ошибка Restoid. Restoid помечает такие приложения значком предупреждения в списке приложений. Чтобы сохранять и восстанавливать ключи Keystore через Restoid, используйте опциональный root-модуль [SoftKeystore](https://github.com/hddq/SoftKeystore), который хранит новые ключи выбранных приложений программно вместо аппаратного хранилища. Без него:
  * **Банковские и подобные защищённые приложения** после восстановления просто попросят войти в аккаунт заново.
  * **Мессенджеры со сквозным шифрованием** (например, Signal и аналоги) лучше настроить на создание локальных бэкапов или экспорта базы в их собственных настройках, а затем добавить эту папку в **«Выбранные файлы и папки»** в Restoid.

## 🤝 Как помочь проекту

Если вы нашли ошибку, хотите предложить функцию или улучшить код:

1. **Создайте Issue**, чтобы обсудить изменение.
2. Сделайте форк репозитория и отправьте Pull Request.

Будем рады любому вкладу!

## 🌐 Переводы

Переводы ведутся на [Crowdin](https://crowdin.com/project/restoid) и автоматически синхронизируются с репозиторием.

<a href="https://crowdin.com/project/restoid"><img src="https://badges.crowdin.net/restoid/localized.svg" alt="Статус переводов"></a>

## ❤️ Поддержка

Restoid — бесплатный проект с открытым исходным кодом без рекламы и трекеров. Если приложение оказалось полезным и вы хотите поддержать разработку:

* [GitHub Sponsors](https://github.com/sponsors/hddq)
* [Liberapay](https://liberapay.com/hddq/)

## 📜 Лицензия

Проект распространяется под лицензией **GNU General Public License v3.0**. Подробности см. в файле `LICENSE`.
