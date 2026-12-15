# World Car Collector — Android-проект

Проект упаковывает мобильную игру в Android WebView. Интерфейс игры лежит локально в `app/src/main/assets/index.html`; интернет нужен для фотографий автомобилей.

## Сборка APK для установки на телефон
1. Установи актуальную Android Studio.
2. Открой папку `AndroidStudioProject` через **File → Open**. В проект включены скрипты `gradlew` и `gradlew.bat`: при первой сборке они загрузят Gradle 8.11.1 с официального сайта (нужен интернет).
3. Дождись синхронизации Gradle. Установи Android SDK Platform 36 и Android Build Tools 36, если Android Studio попросит.
4. Выбери **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. APK для тестирования появится в `app/build/outputs/apk/debug/app-debug.apk`.

## Сборка AAB для Google Play
1. Выбери **Build → Generate Signed Bundle / APK**.
2. Выбери **Android App Bundle**.
3. Создай release keystore и сохрани файл и пароли в двух безопасных местах. Не присылай ключ подписи никому и не теряй его: он понадобится для обновлений.
4. Собери release AAB.

## Параметры
- Название: World Car Collector
- Application ID: `com.worldcarcollector.game` — после первой публикации не менять.
- Версия: 1.0.0, versionCode 1.
- Ориентация: портретная.
- minSdk 23 (Android 6.0), targetSdk 36.
- Android Gradle Plugin 8.9.1, Gradle 8.11.1, Kotlin 2.1.10.
- WebViewAssetLoader открывает локальную игру через HTTPS-origin `appassets.androidplatform.net`.
- Игровой прогресс хранится в localStorage WebView.

## Что ещё обязательно сделать перед Google Play
- Проверить установку и игру на реальном Android-устройстве.
- Проверить открытие кейсов, гараж, продажу, улучшение гаража, сохранение после закрытия и перезапуска.
- Проверить фотографии и поведение без интернета.
- Проверить авторские права и условия использования изображений/источников.
- Разместить политику конфиденциальности из `PRIVACY_POLICY_DRAFT_RU.md` на публичной HTTPS-странице после проверки и заполнения контактов.
- Подготовить скриншоты, графику, описание, возрастной рейтинг и заполнить Data safety в Play Console.
- Проверить требования к аккаунту разработчика и обязательному тестированию в Play Console.

**Важно:** этот архив — исходный Android-проект, не APK/AAB. В среде подготовки нет Android SDK, Gradle и доступа к интернету для загрузки инструментов, поэтому собрать и проверить установочный файл здесь не получилось. Проект нужно открыть и собрать в Android Studio.
