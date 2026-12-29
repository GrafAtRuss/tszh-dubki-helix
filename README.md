# ТСЖ «Дубки» — тема для Helix Ultimate (Joomla 6)

**Версия:** 2.0.0  
**Дата:** 2026-12-29  
**Автор репозитория:** GrafAtRuss  

Жёлто-зелёная оболочка сайта товарищества собственников жилья «Дубки»  
(г. Химки, ул. Лавочкина, д. 13, корпуса).

## Важно про Helix Ultimate

Настройка дизайна выполняется **только через панель Helix Ultimate**  
(Template Options: Basic, Presets, Layout, Menu, Typography, Blog, Custom Code, Advanced).

В архив **не** входит сам фреймворк Helix Ultimate. Его нужно установить с сайта JoomShaper (бесплатно, GPLv2+).  
Этот пакет — логотип, `custom.css`, инструкция по **всем** разделам Helix и данные по объекту.

## Состав

```
tszh-dubki-helix/
├── VERSION
├── README.md
├── css/custom.css
├── images/logo-oak-leaves.svg
├── docs/HELIX-SETTINGS.md
├── docs/SITE-CONTENT.md
└── settings/README.txt
```

## Установка

1. Joomla 6 + Helix Ultimate (template + system plugin).
2. Система → Стили шаблонов → shaper_helixultimate → Template Options.
3. Presets → Custom Style — цвета из docs/HELIX-SETTINGS.md.
4. Basic → Logo — images/logo-oak-leaves.svg (дубовые листья).
5. custom.css → templates/shaper_helixultimate/css/custom.css или Custom Code.
6. Layout / Menu / Typography / Advanced — по чеклисту в docs/HELIX-SETTINGS.md.
7. Advanced → Export Settings → сохраните JSON в settings/.

## Версии

| Версия | Дата | Изменения |
|--------|------|-----------|
| 2.0.0 | 2026-12-29 | Лавочкина 13, логотип дубовые листья, полный чеклист Helix |
| 1.0.0 | 2026-12-28 | Первый макет |

## Ссылки

- Сайт ТСЖ: https://tsj-dubki.ru/
- Helix Ultimate: https://www.joomshaper.com/joomla-templates/helixultimate
