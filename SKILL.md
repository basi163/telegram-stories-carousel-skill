---
name: telegram-stories-carousel
description: Generate Telegram Stories carousel packs (1080x1350 PNG slides + archive) from a topic or draft thread using instagram-thread-carousel style tweet cards. Use when user asks for story-ready carousel files.
---

# Telegram Stories Carousel Skill

Создает готовую карусель для Telegram Stories из темы или текста.

## Вход
- Тема (или готовый текст по слайдам)
- Канал/персона (имя + handle)
- Тон (по умолчанию: коротко, резко, по делу)

## Что генерировать
1. Папку проекта: `workspace/YYYY-MM-DD/<slug>/`
2. `config.json` для `thread-to-carousel.py`
3. 6-10 слайдов PNG (1080x1350)
4. Архив `*.tar.gz` со слайдами

## Шаги
1. Подготовить слайды по структуре:
   - Slide 1: мощный hook (+image)
   - 2-3: где работает
   - 4-5: где маркетинг
   - 6: рабочая модель
   - 7: метрики/тест
   - 8: CTA
2. Подготовить 2-3 референс-изображения в `ref/` (cover-1/2/3).
3. Запустить генератор:

```bash
.venv/bin/python scripts/thread-to-carousel.py workspace/<date>/<slug>/config.json workspace/<date>/<slug>
```

4. Упаковать результат:

```bash
tar -czf workspace/<date>/<slug>/carousel-<slug>.tar.gz workspace/<date>/<slug>/slide-*.png workspace/<date>/<slug>/config.json workspace/<date>/<slug>/ref/*
```

## Выход
- Путь к архиву
- Кол-во слайдов
- Короткий summary по структуре

## Правила качества
- На слайде одна мысль
- Короткие фразы, без стен текста
- 1-й слайд обязательно с изображением
- Финал с конкретным CTA
