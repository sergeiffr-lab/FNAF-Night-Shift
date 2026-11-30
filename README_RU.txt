FNAF: Ночная смена — Android-проект

Это проект-оболочка Android WebView: HTML-игра находится внутри приложения в app/src/main/assets/index.html.
Интернет для запуска игры не нужен.

Как получить APK:
1. Установи Android Studio на компьютер.
2. Распакуй архив.
3. Открой в Android Studio папку FNAF_Night_Shift_Android.
4. Дождись синхронизации Gradle (потребуется интернет для загрузки Android Gradle Plugin и SDK, если их нет).
5. Выбери Build → Build Bundle(s) / APK(s) → Build APK(s).
6. APK появится в app/build/outputs/apk/debug/app-debug.apk.

Настройки проекта:
- Минимальная версия Android: 6.0 (API 23).
- Ориентация: альбомная.
- Полноэкранный режим.
- Веб-игра встроена локально, отдельный браузер не открывается.

Примечание:
В этой среде нет Android SDK и Gradle, поэтому готовый APK здесь не скомпилирован.
