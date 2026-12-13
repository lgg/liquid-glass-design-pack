# Liquid Glass — интерфейсы нового поколения

Статус: концепция, сформулированная пользователем 2026-12-13; первая версия для совместной визуальной приёмки. Не окончательная спецификация SDK. Цель: стильная кроссплатформенная система, которую приятно использовать и наблюдать, с рациональной инженерией и понятными состояниями.

## 1. Не просто стекло
Материал — оптика, форма, читаемость, свет, глубина. Движение — обратная связь, переходы и события. Они независимы: стекло/solid × обычный (Calm)/живой (Living). Обычный режим не лишён отклика, живой не обязан постоянно двигаться. «Leaf» — пользовательское обозначение живого направления, финальное имя ещё обсуждается. Дизайн не должен мешать основной задаче.

## 2. Платформы
Windows, macOS, iOS/iPadOS, Android, Web. Сохранять общий визуальный язык, адаптировать плотность, размеры касаний, навигацию, окна, системные жесты, клавиатуру, мышь/перо/тач, safe areas, контраст, масштабирование и системные предпочтения. Платформенные демонстрации в браузере — сравнение концепций, не заявление о нативной реализации. В будущем отдельные адаптеры и приложение-прототипы; не навязывать iOS-внешность всем платформам.

## 3. Отклик на пользователя
Каждое действие имеет понятную обратную связь: idle, pointer entry, focus, hover hold, exit, press, drag, release, cancellation, disabled, busy, success, error, retry, selected, loading, stale, offline. Семантические иконки имеют собственную механику; состояние можно прервать, восстановить, повторить. Соседние слои и родительская поверхность реагируют согласованно, без лишних повторов. Не путать декоративный эффект с фактическим результатом операции.

## 4. Living — события, а не декорации
Приложение на соседнем экране может быть приятным для наблюдения, потому что отражает своё реальное состояние. HomeRun: worker стартует, работает, завершается, ошибается и повторяет попытку. Music Widget: play/pause, смена трека, буферизация, позиция и источник. VPN: подключение, установлено, переподключение, потеря сети, отключение. Notifier MCP: входящее уведомление, накопление, просмотр, подтверждение, ошибка доставки. Демонстрационные полосы/частицы без события допустимы только как явно маркированные оптические тесты, не как признаки здоровья. Для стабильного сервиса — редкая мягкая реакция на актуальное подтверждение состояния, без навязчивого мигания. Устаревший/неизвестный статус не пульсирует как healthy. Никаких фиктивных progress bar; показывать indeterminate, если прогресс неизвестен. События в фоне/повторяющиеся события агрегировать, ограничивать частоту и не красть внимание; при скрытом окне и энергосбережении приостанавливать визуальную работу. Важное сообщение доступно текстом и остаётся до обработки.

## 5. Инженерные принципы
Сначала отзывчивость и корректность, затем графика. Профили Auto/High/Balanced/Low: ограничение разрешения карт, blur, количества слоёв, частиц, частоты обновления, площади перерисовки и фоновых эффектов. Экономный вариант сохраняет форму, контраст, типографику и состояние, не сваливается в случайный системный дизайн. Учитывать реальные показатели frame time, длительность задач, память/GPU, батарею, DPI, reduced motion/transparency; возможность ручного выбора. Не путать эвристику deviceMemory/hardwareConcurrency с измерением мощности. Бюджеты и пороги согласовать и замерить на устройствах. Кэшировать геометрические карты, переиспользовать буферы, объединять обновления в кадр, исключать постоянный пересчёт layout. По возможности compositor/GPU, тяжёлые независимые вычисления worker/offscreen или нативный render thread; не блокировать UI thread, не обещать без тестов. При потере WebGL/неподдерживаемом SVG — эстетичный fallback с той же семантикой. Стабильность при resize, смене DPI, скрытии, повторном входе и отмене. Уважать accessibility и системные предпочтения во всех профилях.

## 6. Матрица сценариев для дальнейшего Grill
- Навигация: tabs, segmented, sidebar, toolbar, dock, breadcrumbs, menus, back, deep links, focus restoration.
- Ввод: кнопки, switch, checkbox, radio, slider/range, search, text/password, autocomplete, select, date/time, validation, keyboard/IME.
- Окна: modal, sheet, popover, tooltip, context menu, window resize/minimize/maximize, multi-window, overlay, responsive layouts.
- Данные: list, grid, table, cards, trees, selection/multi-select, sorting/filter, virtual scroll, pagination, empty, skeleton, loading, partial/stale/offline.
- Манипуляции: drag/drop файлов и элементов, reorder, resize, swipe, pinch, scroll, long press, hover, undo/redo, copy/paste, clipboard, upload/download, invalid target, cancel/retry.
- События: toast, notifications, badges/counts, status, progress determinate/indeterminate, success/warning/error, recovery, confirmation, permissions.
- Медиа: play/pause, track change, seek, volume, queue, buffering, artwork, timeline; отклонённый Kube player не использовать.
- Системные/фоновые: workers, services, network/VPN, updates, sync, battery, heartbeat, background events, connection loss, shutdown/restart.
- Доступность: focus, keyboard, touch, screen reader, contrast, reduced motion/transparency, zoom, screen scaling, locale/RTL.
- Оптика: shape/radius, thickness/IOR, profile, tint, specular, shadow, motion, ordered layers, cross-layer refraction, overlap, fallback and render budgets.
Перечень расширяется на основе 227 кандидатов reference 002; ни один элемент не утверждён автоматически. Проверять состояния, переходы, ошибки, быстрые повторения и конкурентные события; отдельно согласовать визуальный результат.

## 7. Передача в другие проекты
В будущем: токены, формализованные состояния и переходы, параметры motion и оптики, реализация/адаптеры для платформ, тесты, примеры, таблица возможностей, гайд интеграции и AGENTS/skill для адаптации в целевой проект. Агент должен понять предметную область, привязать визуальные эффекты к настоящим событиям, сохранить поведение и доступность, выбрать разумный профиль, проверить нагрузку и не копировать HTML механически. Сначала визуальное утверждение текущей презентации, затем каталог Approved/Development и приложение-прототипы, после этого стабильные переиспользуемые пакеты.

## 8. Приёмка текущей версии
v0.2.1 — концептуальные интерактивные демки, не production renderer. Платформы — визуальные варианты, события — явная симуляция. Auto — эвристика, frame timing — измерение в браузере, не аппаратный benchmark. Нативные приложения, WebGL, точные оригинальные рендереры, межслойная DOM-композиция, полноценная каталогизация, переносимый SDK и реальные интеграции ещё не завершены. Не считать пользователем утверждённым до комментариев и Grill. [Общая задача #1](https://github.com/lgg/liquid-glass-design-pack/issues/1).

## Visual review correction (v0.3.0)

The guide itself must embody the design system: navigation, popovers, contents, notes, controls and interaction states must use the same material and artwork language. Use the already approved internal screen references and exact external component targets rather than generic approximations; verify in the browser. [Audit and corrections](audits/visual-recovery-v0.3.0.md).
