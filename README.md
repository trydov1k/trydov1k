<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/en-dark.png">
  <img src="assets/en-light.png" alt="Dmitry Maksim — Backend Developer · C# · .NET · PostgreSQL" width="100%">
</picture>

**English** · [Русский](README.ru.md)　 /　 [Portfolio](https://trydov1k.github.io/Resume/) · [CV (PDF)](https://trydov1k.github.io/Resume/Dmitry-Maksim-CV.pdf) · [Telegram](https://t.me/trydov1k)

I study Applied Informatics at Ural Federal University. I build APIs and backend services in C# and .NET, and write tools to run my own applications on OpenBSD.

## Selected projects

<table>
<tr>
<td width="26%" align="center">
<a href="https://github.com/Code-Brew-Git-Hub/K.Alert"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/kalert-dark.png">
  <img src="assets/kalert-light.png" alt="" width="100%">
</picture></a>
</td>
<td>
<strong><a href="https://github.com/Code-Brew-Git-Hub/K.Alert">K.Alert</a></strong> · <sub>ASP.NET Core · PostgreSQL</sub>
<p>I lead the Code&amp;Brew team building a Telegram reminder service. I implemented scheduling, retries and delivery history. <a href="https://github.com/Code-Brew-Git-Hub/K.Alert/pull/25">My pull request →</a></p>
</td>
</tr>
<tr>
<td width="26%" align="center">
<a href="https://github.com/trydov1k/DnsSwitcher"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/dns-dark.png">
  <img src="assets/dns-light.png" alt="" width="100%">
</picture></a>
</td>
<td>
<strong><a href="https://github.com/trydov1k/DnsSwitcher">DnsSwitcher</a></strong> · <sub>C# · Avalonia</sub>
<p>Compare DNS latency and website availability, then switch servers on Windows or Linux from the desktop or CLI. <a href="https://github.com/trydov1k/DnsSwitcher/releases/latest">Download →</a></p>
</td>
</tr>
<tr>
<td width="26%" align="center">
<a href="https://github.com/trydov1k/BrsCalculator"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/brs-dark.png">
  <img src="assets/brs-light.png" alt="" width="100%">
</picture></a>
</td>
<td>
<strong><a href="https://github.com/trydov1k/BrsCalculator">BRS Calculator</a></strong> · <sub>Blazor · EF Core</sub>
<p>A grade planner that weighs coursework and shows how many points you need to reach a target grade. Currently supports UrFU. <a href="https://github.com/trydov1k/BrsCalculator">Worked example →</a></p>
</td>
</tr>
</table>

## My OpenBSD tools

I built **[OpenBSD Deploy](https://github.com/trydov1k/OpenBsdDeploy)** in Python to update .NET services and static sites from GitHub Releases. If a new version fails its health check, the tool tries to restore the previous one.

In **[OpenDepler](https://github.com/trydov1k/OpenDepler)** I’m exploring process isolation in Go. Which files does a program need after `chroot`? On my test machine even a `CGO_ENABLED=0` build needed a loader and two shared libraries. [Experiment notes in Russian →](https://github.com/trydov1k/OpenDepler/blob/main/docs/experiments.md)

---

I wrote my [first GitHub project](https://github.com/trydov1k/applicants-list-parser) to track university admissions lists. Later I built [Aqua Manager](https://github.com/trydov1k/Aqua-Manager), a game where an aquarium business starts with one guppy.
