
Представляю две программы для избавления от предустановленного мусора на устройствах Android.

![[Android Debloater.png|500]] ![[Android TV Debloater.png|500]]

Программы проверены на:

- **Телефонах:**
  - Xiaomi Redmi 14C (HyperOS)
  - Xiaomi Redmi Note 13 Pro 5G (MIUI, HyperOS)
  - Xiaomi Redmi 10C (MIUI, LineageOS)
  - Xiaomi Redmi 9 (MIUI, LineageOS)
  - Xiaomi Redmi 8 (MIUI, LineageOS)
  - Xiaomi Redmi 7A (MIUI)
  - Xiaomi Redmi 4X (MIUI)

- **Планшетах:**
  - Lenovo Idea Tab Pro TB373FU / Lenovo Xiaoxin Pad Pro 12.7 2025 (ZUI)
  - Lenovo Idea Tab TB336FU / Lenovo Xiaoxin Pad 11 2025 (ZUI)
  - Lenovo Yoga Tab 13 (ZUI)
  - Lenovo Yoga Tab 3 Plus (ZUI)

- **TV-приставках:**
  - Xiaomi Mi TV Box S (Android TV)
  - Xiaomi Mi TV Box 3 (Android TV)

- **Smart TV:**
  - Xiaomi MiTV P1E 43 (Android TV)

### Подготовка

1. **Сброс устройства**
   По возможности, сбросьте Android-устройство до заводских настроек:
   `Настройки -> Системные параметры -> Сброс настроек -> Удалить все данные`
   После этого пройдите первоначальную настройку, **не подключаясь к Интернет**.

2. **Включите отладку по USB**
   - Откройте `Настройки -> Мое устройство / О телефоне / О планшете`
   - Нажмите **7 раз** в поле `Версия MIUI / Номер сборки / Версия ОС / Версия ПО`
   - Появится сообщение: "Теперь вы разработчик"
   - Включите в меню `Для разработчиков`:
     - Отладка по USB
     - Отладка по WiFi (WLAN)

3. **Отключите проверку приложений** (для беспроблемной установки APK через ADB)

   **На Android:**
   `Для разработчиков` -> отключите:
   - [ ] Проверять приложения при установке
   - [ ] Проверять байт-код приложений, доступных для отладки

   **На Android TV:**
   `Настройки -> Настройки устройства -> Безопасность и ограничения -> Проверка приложений` -> **Выкл**

4. **Установите ADB-драйверы**
   Подключите Android-устройство к ПК по USB и установите [ADB-драйверы](https://adb.clockworkmod.com/).

5. **Установите программу**
   - Скачайте архив (Android Debloater или Android TV Debloater)
   - Распакуйте в каталог, например `C:\Downloads\`
   - Запустите `install.bat` **с правами администратора**

### Использование

1. **Запустите ярлык** Android Debloater или Android TV Debloater с рабочего стола.

2. **Подключение по WiFi/LAN**
   Сначала подключитесь по USB хотя бы раз. Затем:
   - Отключите USB-кабель
   - Нажмите `Connect via Network`
   - Введите `IP-адрес:порт` из пункта отладки по WiFi (WLAN)

3. **Установка необходимых приложений**
   - Нажмите `Install APK's` для установки приложений из папки `Files`
   - Если есть проблемы, нажмите `Copy Files` и установите вручную из папки `Download` на устройстве

   Т.к. предустановленные клавиатуры и Проводник могут быть удалены, проверьте, что вы установили альтернативы, например:
   - **Клавиатура:**
     - [FlorisBoard](https://florisboard.org/) или [Hackers Keyboard](https://play.google.com/store/apps/details?id=org.pocketworkstation.pckeyboard) (Android)
     - [LeanKey Keyboard](https://play.google.com/store/apps/details?id=org.liskovsoft.androidtv.rukeyboard) (Android TV)
   - **Проводник:**
     - [Cx Проводник](https://play.google.com/store/apps/details?id=com.cxinventor.file.explorer&hl=ru) (Android и Android TV)

4. **Бэкап приложений**
   Запустите на устройстве: `Cx Проводник -> Программы -> Все -> выбрать все -> Резервное копирование`
   Копии сохранятся в `/backups/apps/`

5. **Проверка списков**
   Нажмите `Edit` и проверьте, всё ли нужно удалить. Списки разбиты на группы. Закомментированные приложения не удаляются.

6. **Очистка**
   Нажмите `Debloat`.

7. **Перезагрузка**
   Перезагрузите устройство и проверьте работу. **Отключите режимы отладки по USB и WiFi (WLAN)**, чтобы никто не смог получить доступ к данным устройства в случае его потери или кражи.

8. **Встроенные инструменты**
   - [UAD NG](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation) - универсальный деблоатер
   - [AYA](https://github.com/liriliri/aya) - ADB-оболочка
   - [SCRCPY](https://github.com/Genymobile/scrcpy) - удаленное управление устройством

### Скачать

- [Android Debloater](https://43ce011ea4e9.sn.mynetname.net:47391/Silent/Android%20Debloater/)
- [Android TV Debloater](https://43ce011ea4e9.sn.mynetname.net:47391/Silent/Android%20TV%20Debloater/)
