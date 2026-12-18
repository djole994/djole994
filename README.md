# Djordje Radović

**Full-Stack .NET Developer:** ASP.NET Core, Blazor, EF Core, SQL Server & PostgreSQL, Linux deployment
Based in Bosnia and Herzegovina (CET). Open to remote roles, part-time contracts, and freelance projects.

---

I build and maintain production line-of-business systems end to end: database design, backend, frontend, deployment, and the support calls afterwards. Most of my work runs at a public university in Bosnia, where I'm the only developer on staff. That means I own everything: EF Core migrations, systemd units, CI/CD pipelines, and backup cron jobs. The systems I've built are used every day in higher education and healthcare, for scheduling, billing, bookkeeping, and IT support.

---

### Selected work

**[E-Raspored](https://github.com/djole994/E-Raspored-docs)**, academic scheduling system
Serves **2,500+ students and 380+ professors**, managing **22,000+ scheduled events**. Handles course scheduling, exam periods, room and instructor conflict detection, printable schedule views, and Google Calendar synchronization. Bilingual UI with a themeable design system.
`ASP.NET Core MVC` `EF Core` `SQL Server` `JavaScript`
Source code is owned by my employer. This repository contains architecture notes, screenshots, and a walkthrough video.

**[IT Service Desk & Asset Management](https://github.com/djole994/ItServiceDesk-docs)**, QR-based service desk for a university faculty
Staff scan the QR code on the wall and report a problem in **a few seconds, with no account or app**. Technicians work from a real-time dashboard, log phone calls in a few taps, and manage equipment, network-switch ports, and IT storage in the same system. Abuse protection on the public form, optimistic concurrency, technician privacy by design, and deployments with automatic backup and rollback.
`.NET 10` `Blazor` `EF Core` `PostgreSQL` `SignalR` `GitHub Actions`
Production source is private. This repository contains architecture docs, screenshots, and anonymized code samples.

**[LobbyCast](https://github.com/djole994/LobbyCast-docs)**, real-time digital signage for a university building
Drives three TVs from **40 synchronized calendars**, running in the TVs' built-in browsers with no PC attached. Admins change slides, playlists, and announcements from a dashboard, SignalR pushes the changes to the screens instantly, and the screens go black automatically overnight.
`.NET 10` `ASP.NET Core MVC` `EF Core` `SQL Server` `SignalR`

**[DentalPay](https://github.com/djole994/DentalPay)**, billing and invoicing for a multi-chair dental clinic
Processes **5,000+ invoices per year**. Insurance coverage rules, patient billing, reporting, and export pipelines to XML, TXT, and XLS for third-party systems.
`ASP.NET Core` `EF Core` `SQL Server`

**[Faculty Alumni Platform](https://github.com/djole994/Faculty-Alumni-Platform)**, alumni network for a medical faculty
**500+ registered alumni**. Registration with admin approval, alumni profiles, jobs and events, and an interactive world map of graduates (OpenStreetMap geocoding with caching).
`ASP.NET Core Web API` `React` `Vite` `EF Core` `SQL Server` `Leaflet`

### Other production apps

- **MedSaldo**, earnings and expense tracking for a specialist medical center. Replaced a manually maintained Google Sheet with a web app that reports earnings by doctor, room, day, month, and year. `ASP.NET Core MVC`
- **Knjiženje**, double-entry bookkeeping for the faculty, with a chart of accounts, journal entries, general ledger, reports, data import/export, and print-ready documents. `ASP.NET Core MVC` `EF Core`
- **EvidencijaIsplata**, staff payment records with employment-status snapshotting, so historical records stay accurate as staff contracts change. Deployed to Ubuntu with cookie-based auth, a systemd service, and automated backups. `ASP.NET Core MVC` `SQL Server on Linux` `systemd`

---

### Tech

**Core:** C# · ASP.NET Core (MVC, Web API, Blazor) · Entity Framework Core · SignalR
**Data:** SQL Server · T-SQL · PostgreSQL · MySQL
**Frontend:** JavaScript · TypeScript · React (Vite) · Razor · Bootstrap · HTML/CSS
**WordPress:** Divi · TranslatePress · multilingual sites
**Ops:** Ubuntu Server · Nginx · systemd · Git · GitHub Actions · shell scripting · PowerShell
**Currently learning:** Azure (App Service, Azure SQL), automated testing

---

### Beyond code

I've taught introductory programming classes. On the WordPress side, I built the [NurseNexus Journal](https://nursenexusjournal.com/) website end to end, and I'm building the faculty's new multilingual WordPress/Divi site. I like problems where the hard part isn't the framework, it's understanding what the people using the system actually need.

---

📫 **[djordjeradovic94@gmail.com](mailto:djordjeradovic94@gmail.com)** · [LinkedIn](https://www.linkedin.com/in/djordjeradovic)
