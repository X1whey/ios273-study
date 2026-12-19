# iOS 27.3 firmware study

Разбор прошивки iOS 27.3 (24C69 и 24C65) для iPhone 13 Pro: пути кэшей, контейнеры, что можно менять без джейлбрейка.

Запуск: Actions → study → Run workflow.

## Что уже известно (24C69, извлечённый TelephonyUI)

- Кэш темы код-пароля/клавиатуры Телефона остался прежним: `NSCachesDirectory` процесса + `TelephonyUI-10`. Путь собирает `-[TPFileStorageManager urlForFileSystem]` из `NSSearchPathForDirectoriesInDomains(13, 1, 1)` и строк `"TelephonyUI"` и `"%@-%d"` (число 10). Для процесса MobilePhone это `<контейнер MobilePhone>/Library/Caches/TelephonyUI-10`.
- `TPFileStorageManager` также умеет `urlsForLegacyFileSystem`, `imageWithName:`, `saveImage:withName:`, `clearCacheWithCompletion:`, `deleteStorageAtURLs:`.
- Имя картинки клавиши собирается в `+[TPNumberPadButton imageForCharacter:highlighted:whiteVersion:digitFontSizeOverride:letterFontSizeOverride:]` по формату `%@-%@-%@-%@-%@%@%@.png`.
- Части имени: `hi` для highlighted, иначе пусто; `white` или `mask`; `-bold` для жирного текста; `-carplay` для CarPlay; `-df%.0f-lf%.0f` при переопределении размера шрифта цифр/букв.
- Старые имена вида `en-2-A B C--white.png` и `en-2-A B C--white-bold.png` этому формату соответствуют (пустые `hi`, `-carplay`, `-df..`).
- В TelephonyUI нет строк `TelephonyUI-8/9/10` или `--mask.png` целиком: путь и имена строятся кодом.
- `+[TPNumberPadButton outerCircleDiameter]`, `imageForCharacter:` и `imageForCharacter:highlighted:` в 24C69 возвращают 0/nil, реальная загрузка идёт через вариант с `whiteVersion` и размерами шрифта.

## Что проверить дальше

- Какой именно набор имён запрашивает MobilePhone для 12-клавишной клавиатуры (0–9, `*`, `#`) и языка `ru`/`en`.
- Нужны ли для iOS 27 варианты `-df..-lf..` при стандартном размере текста и `mask` вместе с `white`.
- Почему после записи старых имён в контейнер MobilePhone тема не появляется: проверить в `imageWithName:` приоритет файла из кэша и бандла.
