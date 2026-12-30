# Dmitry Maksim

**English** · [Русский](README.ru.md) &nbsp; / &nbsp; [Portfolio](https://trydov1k.github.io/Resume/) · [CV (PDF)](https://trydov1k.github.io/Resume/Dmitry-Maksim-CV.pdf) · [Telegram](https://t.me/trydov1k)

I build backend services in **C# and .NET** and study Applied Informatics at Ural Federal University. I also write tools for running my own applications on OpenBSD.

## Team project

At **Code&Brew**, I lead the team building [K.Alert](https://github.com/Code-Brew-Git-Hub/K.Alert), a reminder service for teams. I built the scheduler, implemented retries for failed deliveries and added a delivery history so we can trace what happened to each reminder.

## Personal projects

| Project | What it does |
| --- | --- |
| [BRS Calculator](https://github.com/trydov1k/BrsCalculator) | Shows students how many more points they need for a target grade. Built with Blazor, ASP.NET Core and PostgreSQL. Currently supports UrFU. |
| [DnsSwitcher](https://github.com/trydov1k/DnsSwitcher) | Compares DNS servers by response time and site availability. Users can switch servers from a desktop app or CLI on Windows and Linux. [Downloads](https://github.com/trydov1k/DnsSwitcher/releases/latest) |
| [OpenBSD Deploy](https://github.com/trydov1k/OpenBsdDeploy) | Deploys .NET services and static sites from GitHub Releases. This Python tool checks each new release and attempts to restore the previous one if activation fails. |

## What I’m exploring

[OpenDepler](https://github.com/trydov1k/OpenDepler) is my experiment in building a container runtime for OpenBSD in Go. I started with a small question. Which files does a process need to run inside a separate filesystem root? Even with `CGO_ENABLED=0`, the test binary needed a dynamic loader and two shared libraries on my test machine. [Experiment notes in Russian](https://github.com/trydov1k/OpenDepler/blob/main/docs/experiments.md)

For a change of pace, I built [Aqua Manager](https://github.com/trydov1k/Aqua-Manager), a Windows Forms game where you start with one guppy and grow an aquarium business.
