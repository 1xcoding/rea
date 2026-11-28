<div align="center">

[English](../../README.md) · **Русский** · [简体中文](README_zh.md) · [繁體中文](README_zh-TW.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [ไทย](README_th.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [Українська](README_uk.md) · [Polski](README_pl.md) · [Português (Brasil)](README_pt-BR.md) · [العربية](README_ar.md) · [فارسی](README_fa.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [Ελληνικά](README_el.md) · [മലയാളം](README_ml.md) · [Roman Urdu](README_ur-Latn.md) · [Română](README_ro.md) · [Български](README_bg.md)

# REA: реверс-инжиниринг чего угодно

### Один локальный MCP-сервер и CLI для бинарников, приложений и поведения во время выполнения

**Нашли функцию? Разберитесь, как она работает, вплоть до машинного кода.**

**Личный форк под ником `1xcoding`. Оригинальный проект: `morluto/rea`.**

[![Звёзды GitHub](https://img.shields.io/github/stars/morluto/rea?style=flat-square&logo=github)](https://github.com/morluto/rea/stargazers)
[![Загрузки npm в месяц](https://img.shields.io/npm/dm/rea-agents?style=flat-square&label=npm%20downloads)](https://www.npmjs.com/package/rea-agents)
[![Лицензия MIT](https://img.shields.io/badge/license-MIT-f4c430?style=flat-square)](../../LICENSE)
[![Discord](https://img.shields.io/badge/Discord-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/GkcryMnJDM)
[![X](https://img.shields.io/badge/X-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/reatools)
[![macOS | Windows | Linux](https://img.shields.io/badge/macOS%20%7C%20Windows%20%7C%20Linux-4493F8?style=flat-square)](../getting-started/installation.md)
[![skills.sh](https://skills.sh/b/morluto/rea?style=flat-square)](https://skills.sh/morluto/rea/reverse-engineer-anything)

**[Сайт](https://rea.tools/ru/) · [Руководства](https://rea.tools/ru/guides/) · [Исследования](https://rea.tools/ru/showcase/)**

<a href="https://discord.com/invite/GkcryMnJDM"><img alt="Присоединяйтесь к Discord REA" src="https://img.shields.io/badge/Join%20us%20on%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="40"></a>

[Быстрый старт](#быстрый-старт) · [Обновление](#обновление-rea) · [Исследования](#примеры) · [Как работает REA](#как-работает-rea) · [Карта репозитория](#карта-репозитория) · [Что можно анализировать](#что-можно-анализировать) · [RL-окружения](#build-rl-environments) · [FAQ](#частые-вопросы) · [Документация](#документация)

<code>npx rea-agents setup</code>

</div>

> [!IMPORTANT]
> Это личный форк, опубликованный как `1xcoding/rea`. Официальный исходный проект —
> [morluto/rea](https://github.com/morluto/rea). Официальные сборки находятся на
> [rea.tools](https://rea.tools/) и в [пакете rea-agents на npm](https://www.npmjs.com/package/rea-agents).
> Похожее имя репозитория или скопированный README не подтверждают, что файл официальный.

<div align="center">

<img src="../assets/rea-hopper-analysis.png" alt="REA запускает мост анализа внутри Hopper при исследовании нативного бинарного файла" width="1200" />

<table aria-label="Сообщество REA">
<tr>
<td align="center" width="360">
  <a href="https://discord.gg/GkcryMnJDM">
    <img src="../assets/discord.svg" height="42" alt="Discord" /><br />
    <strong>Задавайте вопросы и делитесь находками</strong>
  </a><br />
  <sub>Discord · Вопросы и ответы · Показ результатов</sub>
</td>
</tr>
</table>

</div>

---

REA даёт агенту локальные инструменты для чтения ПО без исходников. Вместо догадок вы получаете
факты, доказательства и явно обозначенное неизвестное. Те же рабочие процессы доступны в терминале:
исследование можно начать в чате, а затем воспроизвести в скрипте или CI.

## Быстрый старт

**[Пошаговая инструкция на rea.tools](https://rea.tools/ru/get-started/)** или три команды ниже.

### 1. Подключите агента (MCP)

Установите [Node.js и npm](../reference/supported-targets.md), затем выполните команду из доверенного
каталога **вне** проекта, который хотите исследовать:

```bash
npx rea-agents setup
```

Выберите агента, проверьте предлагаемые изменения, подтвердите их и перезапустите агента. Настройка
сохраняет резервные копии конфигурации, регистрирует MCP-сервер и ставит подходящий skill. Подробности:
[инструкция по установке](../getting-started/installation.md),
[поддерживаемые агенты](../getting-started/installation.md#supported-agents),
[ручная регистрация MCP](../getting-started/installation.md#mcp-registry).

Пример запроса агенту:

```text
Исследуй, как работает поиск в приложении Notes, покажи доказательства и сделай похожую функцию в моём проекте.
```

Замените `Notes` на свою цель и уточните интересующее поведение.

### 2. Работайте в терминале (CLI)

Исследуйте распакованный каталог JavaScript/Electron-приложения или ASAR:

```bash
npx -y rea-agents@latest analyze-javascript-application /absolute/path/to/app --json
```

В результате будут модули, импорты, границы Electron и доказательства. В Windows используйте путь
вида `"D:/apps/example"`. Выбор провайдера, снимки и скриптинг описаны в
[CLI и Evidence](../getting-started/cli.md). Для нативных целей на Linux может потребоваться
[предварительное условие собственного процесса](../getting-started/installation.md#linux-owned-process-prerequisite).

Чтобы установить команду `rea` навсегда:

```bash
npm install --global rea-agents
rea --help
```

Для нативного анализа выберите декомпилятор, поддерживающий формат цели и вашу ОС. См.
[выбор средства глубокого анализа](#choosing-a-deep-analysis-provider) ниже.

<a id="обновление-rea"></a>

### 3. Обновление

```bash
rea update
```

Если вы используете `npx`, обновите настройку агента:

```bash
npx rea-agents@latest setup
```

Проверьте изменения и перезапустите агента. См.
[обновление и удаление](../getting-started/installation.md#diagnose-update-and-remove).

<a id="карта-репозитория"></a>

## Карта репозитория

Форк сохраняет структуру upstream. Кратко, где что:

| Путь | Что там лежит |
| --- | --- |
| `src/domain/` | Семантика форматов, парсеры, лимиты, ошибки `Result`, факты Evidence. Без движков и CLI. |
| `src/contracts/` | Именованные контракты CLI/MCP, схемы, проекции каталога. |
| `src/application/` | Общие рабочие процессы: контекст и настройки анализа, артефакты, логика по форматам. |
| `src/artifacts/` | Читатели и инвентаризации артефактов (macOS pkg, архивы, прошивки и др.). |
| `src/providers/`, `src/composition/` | Адаптеры и связки: Hopper, Ghidra, IDA, Kuna, Frida, браузер, JS-рантаймы. |
| `src/cli/`, `src/server/`, `src/main.ts` | Адаптеры CLI и MCP, точка входа процесса. |
| `src/process/`, `src/config/`, `src/model/` | Управление собственными процессами, конфигурация, общие модели. |
| `bridge/`, `native/`, `third_party/` | Мосты к движкам, исходники нативного аддона, вендорные инструменты. |
| `scripts/` | Сборка, генерация, проверки и релизные скрипты. |
| `tests/` | Исходные, граничные, CLI/MCP-, conformance- и acceptance-тесты. |
| `docs/`, `.agents/skills/`, `skills/` | Документация, исходники skill и сгенерированный bundle. |

Полезные локальные команды:

```bash
npm ci
npm run build:cached
npm run check:fast
npm run test:local -- src/domain/macosPkgFormat.test.ts
```

`skills/`, `docs/public/product-catalog.json` и conformance-JSON — сгенерированные файлы.
Правьте контракты и источники в `.agents/skills/`, затем перегенерируйте файлы.

## Примеры

<a href="https://rea.tools/ru/showcase/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/rea-showcases-dark.svg" />
    <img alt="Примеры: звуковая панорама DX-Ball, мост буфера обмена Notion, кольцо пуль TH04" src="../assets/rea-showcases.svg" />
  </picture>
</a>

| Кейс | Что восстановлено |
| --- | --- |
| [DX-Ball](https://rea.tools/ru/showcase/dx-ball/) · [реконструкция](https://github.com/N0zoM1z0/dx-ball) | Функция превращения координаты в панораму из x86-инструкций; проверка на 3 205 исходных случаев и 63 байтах скомпилированной функции. |
| [Notion](https://rea.tools/ru/showcase/notion/) | Путь буфера обмена Electron: рендерер → preload → IPC → основной процесс. |
| [TH04](https://rea.tools/ru/showcase/th04/) · [реконструкция](https://github.com/N0zoM1z0/th04) | Расчёт фиксированных и прицельных углов из 16-битного кода PC-98 с сравнением с выводом компилятора того времени. |

Исследовали что-то интересное? Расскажите в
[issue](https://github.com/morluto/rea/issues) или
[pull request](https://github.com/morluto/rea/pulls), указав цель, вопрос и результат.

## Как работает REA

Агент вызывает REA через MCP, прослеживает код и задаёт уточняющие вопросы, опираясь на
возвращённые доказательства. REA сохраняет происхождение фактов и неизвестные места. CLI запускает
те же рабочие процессы в скриптах и проверках.

![Процесс исследования: агент спрашивает о локальной цели, REA прослеживает её инструментами анализа, а агент использует код, ссылки и неизвестное для объяснения и тестирования реализации.](../../website/public/assets/figures/rea-investigation-flow.svg)

[Открыть рисунок в полном размере](../../website/public/assets/figures/rea-investigation-flow.svg).

<a id="current-status"></a>

## Что можно анализировать

Нативные бинарники · JavaScript/Electron · сайты · сборки .NET · Android APK · прошивки ·
записанные данные выполнения и сети.

[Поддерживаемые цели и требования](../reference/supported-targets.md)

<a id="choosing-a-deep-analysis-provider"></a>

Для глубокого нативного анализа выберите движок под формат цели и ОС:
[выбор средства анализа](../reference/supported-targets.md#choosing-a-deep-analysis-provider).

<a id="build-rl-environments"></a>

## RL-окружения

Превратите записанный веб-сеанс или настольное приложение Linux в локальную задачу с проверяемым
результатом. [Создать RL-окружение с REA](https://rea.tools/guides/rl-environments/).

## Частые вопросы

<details>
<summary><strong>Какие агенты могут использовать REA?</strong></summary>

Любой агент с поддержкой локальных MCP-серверов. Настройка покрывает поддерживаемые клиенты;
остальные можно подключить вручную.

</details>

<details>
<summary><strong>Нужны ли Hopper, Ghidra, IDA или Kuna?</strong></summary>

Для глубокого нативного анализа нужен один из этих движков. Статический анализ JavaScript и .NET
работает без него. Настройка может установить Hopper после подтверждения; Ghidra, IDA и Kuna
используют уже установленные версии. См. [настройку провайдеров](../getting-started/installation.md#hopper).

</details>

<details>
<summary><strong>Нужно ли сначала запускать Hopper?</strong></summary>

Нет. REA запускает его, когда операция этого требует. В macOS перед фоновой задачей нужно один раз
пройти диалог демо-режима или активации лицензии в той же сессии пользователя. См.
[запуск Hopper и устранение неполадок](../getting-started/installation.md#launcher-paths-and-troubleshooting).

</details>

<details>
<summary><strong>Что даёт установка skill с skills.sh?</strong></summary>

Skill даёт агенту инструкции по исследованию. Выполните `npx rea-agents setup`, чтобы зарегистрировать
MCP-сервер и поставить нужные инструкции, затем перезапустите агента. Возможна также
[установка только skill](../getting-started/installation.md#skill-only-installation).

</details>

<details>
<summary><strong>Какой код возвращает REA?</strong></summary>

Нативный анализ возвращает псевдокод и ассемблер; JavaScript/Electron — модули и их связи. Агент
пишет и тестирует реализацию. Рабочие примеры собраны в [разделе «Примеры»](#примеры).

</details>

<details>
<summary><strong>REA загружает моё приложение на сервер?</strong></summary>

Нет. Анализ выполняется локально. Агент получает результаты инструментов, а у поставщика модели
своя политика обработки данных.

</details>

<details>
<summary><strong>Что делать, если я столкнулся с ошибкой?</strong></summary>

Сначала обновитесь командой `rea update` или `npx rea-agents@latest setup`, перезапустите агента и
повторите задачу. Если проблема осталась, [откройте issue](https://github.com/morluto/rea/issues),
указав версию REA, тип цели, шаги воспроизведения и вывод ошибки.

</details>

## Документация

Начните с [практических руководств](https://rea.tools/ru/guides/). Точные параметры и контракты
результатов:

- [Установка и настройка](../getting-started/installation.md): агенты, провайдеры, обновление, удаление.
- [Готовность и устранение неполадок](../getting-started/installation.md#check-readiness-for-your-task): диагностика агента или движка.
- [CLI и Evidence](../getting-started/cli.md): команды, снимки, импорт/экспорт, коды завершения.
- [Контракты MCP](../reference/mcp-contracts.md) и [промпты агентов](../getting-started/mcp-prompts.md): результаты, сессии, управляемые исследования.
- [Каталог инструментов](../reference/mcp-contracts.md#generated-catalog): генерируемый перечень инструментов и провайдеров.

Уязвимости сообщайте согласно [SECURITY.md](../../SECURITY.md).

## Сообщество и поддержка

- **Discord** — задавайте вопросы и делитесь находками с сообществом REA. [![Discord](https://img.shields.io/badge/Join%20Discord-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/GkcryMnJDM)
- **Twitter / X** — [@reatools](https://x.com/reatools) публикует новости и релизы.
- **Отзывы и идеи** — нужна новая функция или формат? [Откройте issue](https://github.com/morluto/rea/issues) или [зайдите в Discord](https://discord.gg/GkcryMnJDM).

## История звёзд

🎉 **400 000 звёзд на GitHub — спасибо!**

Спасибо всем, кто использует REA, сообщает об ошибках, тестирует сборки и помогает с исправлениями.

<a href="https://rea.tools/ru/contributors/">
  <img src="../../website/public/contributors/avatars.png" alt="Участники проекта REA" />
</a>

<a href="https://www.star-history.com/?repos=morluto%2Frea&amp;type=date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=morluto/rea&amp;type=date&amp;theme=dark&amp;legend=top-left" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=morluto/rea&amp;type=date" />
    <img alt="История звёзд REA на GitHub" src="https://api.star-history.com/chart?repos=morluto/rea&amp;type=date" />
  </picture>
</a>

## Участие в проекте

Этот форк ведёт `1xcoding`; upstream-issue и pull request остаются на
[morluto/rea](https://github.com/morluto/rea/issues) и
[morluto/rea](https://github.com/morluto/rea/pulls). Для локальной работы см.
[CONTRIBUTING.md](../../CONTRIBUTING.md) и [руководство по тестированию](../development/testing.md).

## Отказ от ответственности

См. [DISCLAIMER.md](../../DISCLAIMER.md): REA предназначен для законных исследований, обучения,
обеспечения совместимости, сохранения ПО и анализа программ, которыми вы владеете или которые вам
разрешено изучать. Позиция проекта относительно несанкционированного использования применяется к
каждой копии и каналу распространения.

## Лицензия

[MIT](../../LICENSE)

Код, написанный в REA, распространяется под MIT. Сторонние материалы сохраняют свои лицензии и
уведомления; см. [Third-party notices](../../THIRD_PARTY_NOTICES.md).

Коммерческие инструменты — IDA Pro / Hex-Rays, Hopper, JEB — должны быть законно получены и
использоваться по своим лицензиям. REA не предоставляет лицензии, ключи и активацию. Пробные и
демо-версии остаются под условиями вендора; взломанные копии, краденые ключи, незаконная передача
ключей и обход ограничений лицензии не допускаются.
