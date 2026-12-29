# Настройка ТСЖ «Дубки» полностью через Helix Ultimate

Версия пакета: **2.0.0**  
Требования: **Joomla 6**, **Helix Ultimate 2.2.x** (шаблон `shaper_helixultimate` + system plugin).

Helix Ultimate **не входит** в этот архив (JoomShaper / GPLv2).  
Скачайте: https://www.joomshaper.com/joomla-templates/helixultimate

Вся настройка дизайна:  
**Система → Стили шаблонов сайта → shaper_helixultimate → Параметры шаблона**

## 1. Basic

### Logo
- Logo type: Image  
- Logo image: `images/logo-oak-leaves.svg` (дубовые листья)  
- Mobile logo: тот же файл  
- Logo height: 48–56 px  

### Header
- Sticky header: On  
- Header style: Logo left + Menu  
- Full width  

### Footer
- Copyright: `© {YEAR} ТСЖ «Дубки». г. Химки, ул. Лавочкина, д. 13`  

### Contact Info
- Phone: +7 (495) 544-49-11  
- Email: alexeikh@mail.ru  
- Address: 141407, Московская область, г. Химки, ул. Лавочкина, д. 13, к. 2  

## 2. Presets → Custom Style

| Зона | Значение |
|------|----------|
| Top Bar фон | `#173026` |
| Top Bar текст | `#F3F0E4` |
| Header фон | `#FBFAF4` |
| Header текст | `#173026` |
| Body фон | `#F3F0E4` |
| Body текст | `#173026` |
| Link | `#2F6A3A` |
| Link Hover | `#1C4630` |
| Footer фон | `#173026` |
| Footer текст | `#F3F0E4` |
| Primary button | `#2F6A3A` |
| Accent yellow | `#E2B12A` |
| Yellow-green | `#8FB03A` |

## 3. Layout Builder

Ряды: Top bar → Header (logo/menu/search) → Banner → Breadcrumbs → Top1–4 → Main (left | component | right) → User1–4 → Bottom1–4 → Footer1–2 → Copyright.

Для каждого ряда: fluid/boxed, padding, responsive hide. Sticky sidebar для left/right по необходимости.

## 4. Menu

- Mega menu 2–4 колонки для «Жителям»  
- Off-canvas: On (logo, search, phone)  
- Структура: Главная, О доме, Новости, Документы, Тарифы, Жителям, Правление, Контакты  

## 5. Typography

- Body: Manrope 400–500  
- Headings: Literata 560–680  
- Menu: Manrope 700  

## 6. Blog

Image leading/intro On; 2 колонки desktop, 1 phone.

## 7. Custom Code

Custom CSS = содержимое `css/custom.css`.

## 8. Advanced

CSS/JS compression, SCSS compile, lazy load, GA4, Import/Export settings.

Joomla 6: проверьте плагин Behaviour — Backward Compatibility (рекомендация JoomShaper для Helix).

## Чеклист всех функций Helix

| Раздел | Использован |
|--------|-------------|
| Basic → Logo | ✓ дубовые листья |
| Basic → Header / Sticky | ✓ |
| Basic → Body / Footer | ✓ |
| Basic → Social / Contact | ✓ |
| Basic → Coming soon / Error | ✓ через пресет |
| Presets → Custom Style | ✓ |
| Layout Builder | ✓ |
| Menu → Mega menu | ✓ |
| Menu → Off-canvas | ✓ |
| Typography | ✓ |
| Blog | ✓ |
| Custom Code | ✓ |
| Advanced (compression, SCSS, lazy, GA, export) | ✓ |

## Объект: Лавочкина, 13

ТСЖ «ДУБКИ», Химки, ул. Лавочкина, 13 к.2.  
Тел. +7 (495) 544-49-11. Сайт https://tsj-dubki.ru/  
Председатель: Хольнов Алексей Игоревич. ИНН 5047071905.

Корпус 1: ~24 эт., 1 подъезд, ~195 кв.  
Корпус 2: 8–21 эт., несколько подъездов, ~190 кв.  
Сводно: до 25 эт., до 8 подъездов, ~385–386 квартир.
