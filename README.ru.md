# Дмитрий Максим

[English](README.md) · **Русский** &nbsp; / &nbsp; [Портфолио](https://trydov1k.github.io/Resume/) · [Резюме в PDF](https://trydov1k.github.io/Resume/Dmitry-Maksim-CV.pdf) · [Telegram](https://t.me/trydov1k)

Пишу серверные приложения на **C# и .NET**, учусь в УрФУ на прикладной информатике. Чтобы запускать собственные проекты на OpenBSD, разрабатываю инструменты для их развёртывания и обновления.

## Командный проект

В **Code&Brew** я руковожу командой, которая разрабатывает [K.Alert](https://github.com/Code-Brew-Git-Hub/K.Alert) — сервис командных напоминаний. Я написал планировщик, реализовал повторную отправку при сбоях и добавил историю доставки. По ней можно проследить, что произошло с каждым напоминанием.

## Личные проекты

| Проект | Что он делает |
| --- | --- |
| [BRS Calculator](https://github.com/trydov1k/BrsCalculator) | Показывает студенту, сколько баллов осталось набрать до нужной оценки. Написан на Blazor и ASP.NET Core с PostgreSQL. Пока поддерживает правила УрФУ. |
| [DnsSwitcher](https://github.com/trydov1k/DnsSwitcher) | Сравнивает DNS-серверы по времени ответа и доступности сайтов. Переключать серверы можно через графический интерфейс или командную строку в Windows и Linux. [Скачать](https://github.com/trydov1k/DnsSwitcher/releases/latest) |
| [OpenBSD Deploy](https://github.com/trydov1k/OpenBsdDeploy) | Развёртывает службы .NET и статические сайты из GitHub Releases. Утилита на Python проверяет новую версию после запуска и при сбое пытается вернуть предыдущую. |

## Что изучаю сейчас

В [OpenDepler](https://github.com/trydov1k/OpenDepler) я экспериментирую с запуском контейнеров на OpenBSD. Пишу на Go. Начал с простого вопроса — какие файлы нужны процессу для запуска в отдельной корневой файловой системе? На моём стенде даже при `CGO_ENABLED=0` программе понадобились динамический загрузчик и две разделяемые библиотеки. [Как проходил эксперимент](https://github.com/trydov1k/OpenDepler/blob/main/docs/experiments.md)

А ещё я сделал [Aqua Manager](https://github.com/trydov1k/Aqua-Manager) — игру на Windows Forms, в которой начинаешь с одной гуппи и развиваешь аквариумный бизнес.
