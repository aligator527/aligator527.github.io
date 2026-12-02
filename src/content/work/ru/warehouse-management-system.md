---
locale: ru
translation:
  source: en
glossary: [daiwa-house, frameworx, wms, wcs, logistics-shortage]
code: P01
title: Система управления складом
summary: 'Техническое планирование и архитектура системы управления складом (WMS): прикладные слои, облако, безопасность и интеграция с системой управления складским оборудованием.'
description: 'Tech Lead системы управления складом: техническое планирование и архитектура — прикладные слои, облако, безопасность, интеграция WMS/WCS.'
role: Tech Lead
organization: Frameworx, Daiwa House Group
startDate: '2026-09'
endDate: null
status: active
domains: [Логистика, Управление складом, Корпоративное ПО]
capabilities: [architecture, security, integration, standards]
technologies: []
featured: true
order: 1
publicVisibility: anonymized
depth: brief
heroVariant: scope-map
sourceNote: facts.md — Current role (publicly approved scope from CV). No product, roadmap, or architecture detail is approved. The scope stated here is deliberately narrower than the CV; CLAUDE.local.md records why. Do not widen it from the CV without reading that first.
diagram:
  caption: 'Области технической ответственности. Это карта охвата работ, а не архитектура системы: архитектура не раскрывается.'
  layers:
    - label: Приложение
      items: [Фронтенд, Бэкенд]
    - label: Платформа
      items: [Облако, Безопасность]
    - label: Интеграция
      items: [Интеграция WMS/WCS]
    - label: Технологическое управление
      items:
        [
          Выбор технологий,
          Архитектурные стандарты,
          Инженерные гайдлайны,
          Архитектурные решения,
        ]
---

## 00 / Обзор

В сентябре 2026 года я пришёл в Frameworx (Daiwa House Group) на роль Tech Lead для системы управления складом (WMS). WMS ведёт операционную работу внутри склада: приёмку, хранение, отбор и отгрузку. Как правило, ей нужно обмениваться командами и статусами с системой управления складским оборудованием (WCS), которая приводит в действие автоматику.

Работа продолжается. Детали продукта, архитектура и сроки поставки не публичны, поэтому здесь описана только зона ответственности.

## 01 / Ответственность

Моя зона ответственности — техническое планирование и архитектура на уровнях фронтенда, бэкенда, облака и безопасности, а также граница интеграции между WMS и WCS.

## 02 / Объём работ

- Выбор технологий.
- Стандартизация архитектуры и инженерные регламенты.
- Архитектурные решения.
