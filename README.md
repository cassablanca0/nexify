![Crystal](https://cdn.modrinth.com/data/mZyV8AbB/images/2b4a4c392b9120ff6372397de05c77f662aae963.webp)

# ⚡ Nexify

**Nexify** is a lightweight, client-side optimization mod built on **Fabric** for smoother End Crystal PvP.

On high-latency (high-ping) servers, broken End Crystals normally linger on your screen until the server confirms their destruction, temporarily blocking your next crystal placement. Nexify removes this client-side visual delay and filters out accidental sub-millisecond duplicate packets during rapid combat.

---

## ✨ Features

* **No Ghost-Crystal Blocking:** End Crystals are immediately removed on the client side the moment you attack them, allowing smooth crystal placement even on 150ms+ ping.
* **Duplicate Packet Filtering:** Prevents accidental sub-millisecond duplicate interaction packets and redundant hotbar slot sync packets from spamming the network.
* **Lightweight & Modpack Friendly:** Built strictly with non-invasive `@Inject` mixins for seamless compatibility with Sodium, Lithium, Krypton, and other performance mods.
* **Strictly Fair Play:** 100% client-side and manual—contains no automation, macros, reach modifications, or right-click cooldown removals.

---

## 🔧 Technical Overview

* **Client-Side Crystal Removal (`ClientPlayerInteractionManagerMixin`):** Marks attacked `EndCrystalEntity` instances as `RemovalReason.KILLED` immediately upon `attackEntity` instead of waiting for the server entity-destroy packet.
* **Sub-Millisecond Packet Deduplication (`ClientConnectionMixin`):** Cancels duplicate `PlayerInteractEntityC2SPacket` calls sent within `0.5ms` (`500,000ns`) and duplicate `PlayerInteractBlockC2SPacket` calls targeting the exact same `BlockPos` within `1ms` (`1,000,000ns`).
* **Same-Tick Deduplication (`ClientPlayerInteractionManagerMixin`):** Enforces a `1-tick` grace period for repeated attacks on the same entity ID and skips duplicate block placement checks within the same client tick.
* **Hotbar Slot Sync Optimization (`ClientPlayerInteractionManagerMixin`):** Skips sending `syncSelectedSlot` packets when the selected slot index has not changed since the last sync.

---

## 📦 Installation & Compatibility

1. Install **Fabric Loader** for your Minecraft version.
2. Download the latest `nexify-*.jar` from [Modrinth](https://modrinth.com) (or the [Releases](https://github.com) tab).
3. Place the `.jar` file into your `.minecraft/mods` folder.
4. *(Client-side only — no server installation required.)*

---

## 🔗 Links & Other Projects

* **Modrinth:** [Nexify on Modrinth](https://modrinth.com/mod/nexify)
* **Other Mods:** [Fluorium](https://modrinth.com) — Client-side Entity Culling & Performance Optimizer
* **Support / Bug Reports:** Discord — `cassablanca0_`

---

## 📄 License

This project is licensed under the **GNU General Public License v3.0 (GPL-3.0)** — see the [LICENSE](LICENSE) file for details.
