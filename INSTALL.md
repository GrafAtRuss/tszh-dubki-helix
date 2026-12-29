# Установка шаблона ТСЖ Дубки 2.0.1

## Важно

Архив `tszh_dubki-2.0.1.zip` — **полноценный шаблон Joomla** с файлом `templateDetails.xml`.
Его ставят через **Система → Установка → Расширения**.

Предыдущий пакет `tszh-dubki-helix-2.0.0.zip` был набором CSS/документации для Helix и **не** содержал манифест — поэтому Joomla выдавала «Не удалось найти файл XML».

## Шаги

1. Скачайте `tszh_dubki-2.0.1.zip`.
2. Админка Joomla → **Система → Установка → Расширения** → загрузить файл.
3. **Система → Стили шаблонов сайта** → назначить **tszh_dubki** стилем по умолчанию.
4. В параметрах стиля задайте телефон, e-mail, адрес (уже заполнены для Лавочкина 13).
5. Модуль меню назначьте на позицию `menu`.

## Позиции модулей

topbar, logo, menu, search, banner, breadcrumbs, top-a…top-d, sidebar-left, sidebar-right, bottom-a…bottom-d, footer, debug.

## Helix Ultimate

Если нужен именно layout builder Helix: установите Helix Ultimate отдельно с JoomShaper, затем используйте CSS и логотип из этого репозитория (`css/custom.css`, `images/logo-oak-leaves.svg`) через Template Options Helix. Сам Helix в zip не входит.
