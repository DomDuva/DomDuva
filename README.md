# Domenico D'Uva

Software Development Lead at [Nature Fresh Farms](https://naturefreshfarms.com) and co-founder of [DodoDev](https://dododev.io). Most of my work is C# and .NET. I live in Windsor, Ontario.

I started out in networking and IT and moved into software in 2022. Now I lead the software team: I plan the work, review code and still write a lot of it. I also run our AI projects, building agents that work with the systems people already use.

Coming from infrastructure, I care about how software gets deployed, monitored and kept running, not only how it's written.

## What I'm building

**[Vitreous](https://github.com/DomDuva/Vitreous)** is a mediator for .NET built on source generators. It finds handlers at compile time instead of scanning assemblies with reflection, so it works with Native AOT and, with 200+ handlers, starts about 150 times faster than MediatR in my benchmarks (.NET 11). It also has optional caching and validation, a trace UI for seeing what happens during dispatch, and `dotnet new` templates, including a Clean Architecture solution. The docs are at [domduva.github.io/Vitreous](https://domduva.github.io/Vitreous/).

```sh
dotnet add package Vitreous
```

I wrote about why I built it: [Why I built my own .NET mediator on source generators](https://domduva.com/blog/building-vitreous).

## What I work with

C#, ASP.NET Core, Blazor, Entity Framework Core, SQL Server, PostgreSQL, Docker, Kubernetes (k3s), GitHub Actions.

At home I run a homelab with Proxmox, TrueNAS, k3s, pfSense and Grafana. It has more self-hosted services than it strictly needs, and it's where my side projects run.

## Find me

- Site and blog: [domduva.com](https://domduva.com)
- LinkedIn: [duvadomenico](https://www.linkedin.com/in/duvadomenico)
- NuGet: [DomDuva](https://www.nuget.org/profiles/DomDuva)
- Email: [dd@domduva.com](mailto:dd@domduva.com)
