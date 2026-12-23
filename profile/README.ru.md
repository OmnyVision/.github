<p align="center">
  <a href="https://github.com/OmnyVision/Omny"><img src="./assets/omnyvision-metrics.webp" width="100%" alt="OmnyVision — Открытая платформа мониторинга инфраструктуры"></a>
</p>

<p align="center">
  <a href="./README.md" lang="en">English</a> · <strong>Русский</strong>
</p>

<p align="center">
  <a href="https://github.com/OmnyVision/Omny/releases/latest"><img src="https://img.shields.io/github/v/release/OmnyVision/Omny?label=release&amp;color=00ad91&amp;labelColor=151638" alt="Последний релиз Omny"></a>
  <a href="https://github.com/OmnyVision/Omny/actions/workflows/ci.yml"><img src="https://github.com/OmnyVision/Omny/actions/workflows/ci.yml/badge.svg?branch=main" alt="Статус CI для main"></a>
  <a href="https://github.com/OmnyVision/Omny/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0--only-00ad91?labelColor=151638" alt="Лицензия AGPL-3.0-only"></a>
</p>

<p align="center">
  <a href="https://github.com/OmnyVision/Omny#локальный-запуск"><strong>Быстрый старт</strong></a> ·
  <a href="https://github.com/OmnyVision/Omny/wiki">Документация</a> ·
  <a href="https://github.com/OmnyVision/Omny/releases">Релизы</a> ·
  <a href="https://github.com/OmnyVision/Omny/wiki/roadmap">Дорожная карта</a> ·
  <a href="https://omnyvision.ru/">Сайт</a>
</p>

**[Omny](https://github.com/OmnyVision/Omny)** — открытая платформа мониторинга, которую вы разворачиваете в своей инфраструктуре. В веб-интерфейсе можно узнать, когда возникла проблема, сравнить метрики до и после сбоя и открыть журнал нужного хоста.

### Если филиал потерял связь с центром

[OmnyProxy](https://github.com/OmnyVision/Omny/wiki/proxy) продолжает опрашивать хосты по последней сохранённой конфигурации. Он хранит измерения в локальной очереди в пределах её лимита и передаёт их на сервер после восстановления связи.

### Первая проверка на стенде

1. [Запустите Omny через Docker Compose](https://github.com/OmnyVision/Omny#локальный-запуск) и создайте администратора.
2. Создайте хост с именем из параметра `Hostname` агента и добавьте активную проверку `agent.ping`.
3. [Проверьте последние данные](https://github.com/OmnyVision/Omny#проверка-работы). Значение `1` означает, что агент передал результат. Для сбора файловых журналов отдельно [настройте OmnyLogs](https://github.com/OmnyVision/Omny/wiki/settings-11-OmnyLogs).

### Участие в разработке

Особенно полезны отзывы о первом запуске. Если что-то пошло не так, [создайте задачу](https://github.com/OmnyVision/Omny/issues/new/choose). Укажите версию Omny, ОС, способ установки и шаг, на котором возникла проблема.

[Исходный код](https://github.com/OmnyVision/Omny) · [Как предложить изменение](https://github.com/OmnyVision/Omny/blob/main/CONTRIBUTING.md) · [Сообщить об уязвимости](https://github.com/OmnyVision/Omny/blob/main/SECURITY.md) · [info@omnyvision.ru](mailto:info@omnyvision.ru)
