<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/jtuongdang/jtuongdang/4f5c300efbc92b129d241ecda07e8b68b701e160/assets/profile/hero-dark.svg">
  <img src="https://raw.githubusercontent.com/jtuongdang/jtuongdang/4f5c300efbc92b129d241ecda07e8b68b701e160/assets/profile/hero-light.svg" alt="Đặng J Tường. The server has the last word." width="100%">
</picture></p>

I build software that decides things for other people: whether a shot landed, whether a refund goes out, whether an agent's code leaves the machine. That decision belongs in one place that can be tested and audited. Most of the work below is about getting that place right.

## Selected work

### [SkyBattle 3D](https://github.com/jtuongdang/jiexiang-skybattle-3d)

<p><a href="https://github.com/jtuongdang/jiexiang-skybattle-3d"><img src="https://raw.githubusercontent.com/jtuongdang/jtuongdang/4f5c300efbc92b129d241ecda07e8b68b701e160/assets/profile/skybattle.webp" alt="SkyBattle 3D: a blue jet flying low over an island coastline" width="100%"></a></p>

An online aerial combat game for macOS, Windows and iPhone, with 15 aircraft. Online matches run on a dedicated server, which works out the laser hits and damage and tells every player what happened. [Download the desktop playtest](https://github.com/jtuongdang/jiexiang-skybattle-3d/releases).

`C#` `Godot .NET` `ENet` `DTLS`

### [Sentinel](https://github.com/jtuongdang/agent-governance-gateway)

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/jtuongdang/jtuongdang/4f5c300efbc92b129d241ecda07e8b68b701e160/assets/profile/sentinel-dark.svg">
  <img src="https://raw.githubusercontent.com/jtuongdang/jtuongdang/4f5c300efbc92b129d241ecda07e8b68b701e160/assets/profile/sentinel-light.svg" alt="Refund totals above 500,000 VND need one approver, above 1,000,000 VND need two. Every path ends in a hash-chained log." width="100%">
</picture></p>

A gateway between AI agents and the tools they want to use. It checks who is asking, applies policy, and holds larger refunds until a person signs off. If a response gets lost, a retry finds the receipt instead of paying twice. Orders and payments are simulated.

`C#` `PostgreSQL` `React` `MCP`

### [AgentForge](https://github.com/jtuongdang/agentforge)

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/jtuongdang/jtuongdang/4f5c300efbc92b129d241ecda07e8b68b701e160/assets/profile/agentforge-dark.svg">
  <img src="https://raw.githubusercontent.com/jtuongdang/jtuongdang/4f5c300efbc92b129d241ecda07e8b68b701e160/assets/profile/agentforge-light.svg" alt="Each task runs in its own Git worktree and reaches its own draft PR only after you approve it. Your checkout stays untouched." width="100%">
</picture></p>

Runs several coding agents on one repository without letting them step on each other. Every task gets its own worktree and has to pass the project's checks. Pushing needs your approval, and it has no way to merge or force-push.

`Python` `FastAPI` `SQLite` `React`

### [Chest X-ray detection and segmentation](https://github.com/jtuongdang/yolo-unet-cxr-segmentation)

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/jtuongdang/jtuongdang/4f5c300efbc92b129d241ecda07e8b68b701e160/assets/profile/cxr-dark.svg">
  <img src="https://raw.githubusercontent.com/jtuongdang/jtuongdang/4f5c300efbc92b129d241ecda07e8b68b701e160/assets/profile/cxr-light.svg" alt="Two detectors at different scales propose overlapping boxes, and box fusion merges them into one finding." width="100%">
</picture></p>

Two YOLO11 detectors look at the same film at different scales and their boxes are fused into one answer; a U-Net++ outlines pneumothorax. It reaches 64.2% mAP@50 on VinDr-CXR and 84.4% Dice on 1,205 SIIM-ACR test images. This is research, not a diagnostic device.

`PyTorch` `YOLO11` `U-Net++` `FastAPI`

## Also built

- **[Clinic Desktop](https://github.com/jtuongdang/clinic_desktop)**: a clinic system with a Swing desktop app, patient and staff web portals, an iOS app, and an X-ray service built on U-Net++ and YOLO.
- **[VietTour](https://github.com/jtuongdang/web_manage_booking_tour_travel)**: tour booking and operations on ASP.NET Core 10. Seats are held for a limited time and checked in a transaction, so a departure can't be oversold.
- **[ChessMaster Royal Edition](https://github.com/jtuongdang/jiexiangtech-royal-chess)**: desktop chess in Java with four AI levels, optional Stockfish analysis, PGN import and export, and an invite-only online beta.
- **[Sportswear Shop](https://github.com/jtuongdang/web_quan_ao_the_thao)**: an ASP.NET MVC storefront with its own admin area.
