# Hi, I'm J.Tuong 👋

I build developer tools, backend systems and multiplayer games. I also work on AI agents and computer vision. I mostly use C#, Java and Python, with React and TypeScript on the front end.

[Visit my portfolio](https://jtuongdang.github.io/)

## [Codebase to Diagram](https://github.com/jtuongdang/codebase-to-diagram)

[![npm version](https://img.shields.io/npm/v/codebase-to-diagram.svg?logo=npm)](https://www.npmjs.com/package/codebase-to-diagram)
[![GitHub stars](https://img.shields.io/github/stars/jtuongdang/codebase-to-diagram.svg?style=flat&logo=github)](https://github.com/jtuongdang/codebase-to-diagram/stargazers)
[![CI on main](https://github.com/jtuongdang/codebase-to-diagram/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/jtuongdang/codebase-to-diagram/actions/workflows/ci.yml)

A migration renames `orders.status` to `state`. The API still queries the old column. Which screen breaks?

I built this CLI to trace mismatches like that across frontend requests, API routes, SQL and Docker Compose. It points to the files and lines on both sides and draws the affected connections as an SVG.

Try it from your project directory with Node.js 22 or later.

```sh
npx codebase-to-diagram check . --svg findings.svg
```

[See the sample diagram](https://github.com/jtuongdang/codebase-to-diagram/blob/main/docs/broken-shop.svg) · [Read the release notes](https://github.com/jtuongdang/codebase-to-diagram/releases/latest)

## AI agents and developer tools

- **[Sentinel](https://github.com/jtuongdang/agent-governance-gateway)** checks AI tool calls against policy and records decisions in a hash-chained log. In the simulated checkout, larger refunds need human approval.
- **[AgentForge](https://github.com/jtuongdang/agentforge)** runs coding agents in separate Git worktrees. Each task must pass the project's checks, and you approve every push.
- **[High-Density Ops UI](https://github.com/jtuongdang/high-density-ops-ui-skill)** guides Claude Code through designing and auditing dispatch, reconciliation and on-call screens. With synthetic data, the compact demo shows 17 readable orders where the card layout shows 5. Operators haven't tested it yet.

## Applications

- The internal test build of **[FieldService VN](https://github.com/jtuongdang/field-service-VN)** lets HVAC technicians in Vietnam record work and collect signatures offline, then sync when they reconnect. [Watch the demo with synthetic data](https://github.com/jtuongdang/field-service-VN#demo).
- **[CarbonLedger VN](https://github.com/jtuongdang/carbon-ledger-vn)** helps facilities in Vietnam track Scope 1 and 2 emissions from fuel and electricity invoices. The offline desktop app exports draft reports to PDF, Word and Excel.
- **[VietTour](https://github.com/jtuongdang/web_manage_booking_tour_travel)** manages tour bookings with timed seat holds to prevent overselling. Built with ASP.NET Core 10 and React.
- **[Clinic Desktop](https://github.com/jtuongdang/clinic_desktop)** connects a Java Swing desktop app with patient and staff portals, an iOS app and an X-ray service.

## Games

- **[SkyBattle 3D](https://github.com/jtuongdang/jiexiang-skybattle-3d)** is an online aerial combat game for macOS, Windows and iPhone. Players choose from 15 aircraft, and a dedicated server calculates laser hits and damage. Built with Godot and C#. [Download the desktop playtest](https://github.com/jtuongdang/jiexiang-skybattle-3d/releases).
- **[ChessMaster Royal Edition](https://github.com/jtuongdang/jiexiangtech-royal-chess)** is a Java desktop chess game with four AI levels, game analysis and an invite-only online beta.

## Computer vision research

**[Chest X-ray detection](https://github.com/jtuongdang/yolo-unet-cxr-segmentation)** uses YOLO11 to locate abnormal regions and U-Net++ to outline pneumothorax. The models achieved 64.2% mAP@50 on VinDr-CXR and 84.4% Dice on SIIM-ACR. For research only. Do not use for diagnosis.

---

Check each repository's `LICENSE` before reusing its code.
