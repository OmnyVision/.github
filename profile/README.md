<p align="center">
  <a href="https://github.com/OmnyVision/Omny"><img src="./assets/omnyvision-metrics.webp" width="100%" alt="OmnyVision — Open-source infrastructure monitoring"></a>
</p>

<p align="center">
  <strong>English</strong> · <a href="./README.ru.md" lang="ru">Русский</a>
</p>

<p align="center">
  <a href="https://github.com/OmnyVision/Omny/releases/latest"><img src="https://img.shields.io/github/v/release/OmnyVision/Omny?label=release&amp;color=00ad91&amp;labelColor=151638" alt="Latest Omny release"></a>
  <a href="https://github.com/OmnyVision/Omny/actions/workflows/ci.yml"><img src="https://github.com/OmnyVision/Omny/actions/workflows/ci.yml/badge.svg?branch=main" alt="Omny CI on main"></a>
  <a href="https://github.com/OmnyVision/Omny/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0--only-00ad91?labelColor=151638" alt="License AGPL-3.0-only"></a>
</p>

<p align="center">
  <a href="https://github.com/OmnyVision/Omny#локальный-запуск"><strong>Quick start</strong></a> ·
  <a href="https://github.com/OmnyVision/Omny/wiki">Documentation (RU)</a> ·
  <a href="https://github.com/OmnyVision/Omny/releases">Releases</a> ·
  <a href="https://github.com/OmnyVision/Omny/wiki/roadmap">Roadmap</a> ·
  <a href="https://omnyvision.ru/">Website</a>
</p>

**[Omny](https://github.com/OmnyVision/Omny)** is an open-source monitoring platform you run on your own infrastructure. Use the web interface to see when an incident started, compare metrics before and after the event, and read logs from the affected host.

### When a remote site loses connectivity

[OmnyProxy](https://github.com/OmnyVision/Omny/wiki/proxy) keeps polling hosts using the last saved configuration. It buffers measurements locally up to the queue limit and forwards them to the server when the connection returns.

### Run your first check

1. [Start Omny with Docker Compose](https://github.com/OmnyVision/Omny#локальный-запуск) and create an administrator account.
2. Create a host using the agent’s `Hostname` value and add `agent.ping` as an active check.
3. [Check the latest data](https://github.com/OmnyVision/Omny#проверка-работы). A value of `1` confirms the agent reported a result. To collect log files, [set up OmnyLogs](https://github.com/OmnyVision/Omny/wiki/settings-11-OmnyLogs) separately.

### Get involved

We welcome feedback on your first deployment. If you get stuck, [open an issue](https://github.com/OmnyVision/Omny/issues/new/choose) with your Omny version, operating system, installation method, and the step that failed.

[Source code](https://github.com/OmnyVision/Omny) · [Contributing](https://github.com/OmnyVision/Omny/blob/main/CONTRIBUTING.md) · [Report a vulnerability](https://github.com/OmnyVision/Omny/blob/main/SECURITY.md) · [info@omnyvision.ru](mailto:info@omnyvision.ru)
