# Open Source Router Rankings -- November 2026

> **The open-source honesty index, reborn.** A modern revival of the classic 2011 and 2013 color-coded router charts, grading hardware on the one question that actually matters: *how honestly does this thing run open-source firmware?*

---

## The Black Box Problem

Buy a router off a shelf today and you're usually buying a black box. Vendor firmware that stops getting updates the day the support window closes. Wireless drivers locked behind NDAs. A bootloader that fights you the moment you try to flash anything of your own.

The original OpenWrt Router Ranking charts -- `openwrt.bits-and-bytes.at`, 2011 & 2013 -- cut through that noise by grading mainstream hardware on its **open-source viability** and color-coding the verdict so you could read it at a glance. Same idea here, same green/blue/brown tiers, refreshed for the hardware that matters in November 2026.

---

## The Color Code

The ranking is **not** about raw throughput. It's about how open -- and how viable -- each device is for a network you manage yourself.

| Tier | Verdict | What it means |
|:---:|:---|:---|
| ? **Green** | Recommended | Mainline OpenWrt support, well-documented hardware, fair price. **Buy these.** |
| ? **Blue** | Usable, with caveats | Community ports, aging silicon, closed Broadcom blobs, or modding required. Works -- but know the trade-off going in. |
| ? **Brown** | Skip, or project-only | Discontinued, end-of-life, aging MIPS, or dead-platform hardware whose open-source support has withered. |

Both lists keep the original **seven / five / four** split: seven green, five blue, four brown.

---

## List 1 -- The Mainstream Field

![./router-rank-2026-11-15.png](./router-rank-2026-11-15.png)

*Editable spreadsheet: `router-rank-2026-11-15.gnumeric`*

Sixteen SOHO and edge routers you can actually buy, graded on OpenWrt support, SoC friendliness, RAM and flash headroom, and street price.

- ? The green band is dominated by **MediaTek's MT798x family** and genuinely open-hardware boards. **Banana Pi BPI-R4 Pro** leads with WiFi 7 and dual 10GbE SFP+. **OpenWrt One** is the cheapest truly open board you can buy at **$89**. **GL.iNet Flint 2** is the best plain SOHO value going.
- ? The usual Broadcom suspects (**ASUS RT-AX86U**) and the aging Marvell Armada boxes (**WRT3200ACM**, **Turris Omnia**) sit blue -- penalized for closed drivers or stale silicon even when the hardware is otherwise fine.
- ? Brown is where superseded gear lands. The **TP-Link Archer C7** is still cheap and fully supported, but its CPU is now genuinely too slow to recommend.

---

## List 2 -- The Powerful Options

![./powerful-options-2026-11-15.png](./powerful-options-2026-11-15.png)

*Editable spreadsheet: `powerful-options-2026-11-15.gnumeric`*

A second list for people who outgrew the SOHO shelf. It covers the **MikroTik CCR** Cloud Core Router line, open-hardware ARM networking boards like the **SolidRun Macchiatobin**, fanless x86 from **Topton**, **Supermicro**, **Protectli**, and **PC Engines APU1-APU4**, an industrial Core-i box from **Advantech**, and two clever outliers -- the **NanoPi R6S** ARM SBC and the **Ubiquiti EdgeRouter 4**.

Every device here runs an open-source OS the honest way: mainline OpenWrt, pfSense/OPNsense, or EdgeOS, flashed through the vendor's normal update path or a documented boot method. **No locked bootloaders. No exploit-driven installs.**

> Once you're spending CCR money, a fanless **Atom / Celeron / N100 / Core-i** board -- or the **Macchiatobin's Armada 8040** with dual 10G SFP+ -- running pfSense or OPNsense gives you a real CPU, real Intel NICs, and zero SoC-vendor drama.

The MikroTik CCRs dropped to **blue** this edition: astonishing hardware, but OpenWrt is only a partial community port on the ARM models and outright dead on the Tilera ones. The **CCR1072** -- 72 cores, 16GB ECC, eight 10G SFP+ -- is the cautionary tale at the bottom: astonishing for 2014, brown for a reason.

---

## How to Read the Columns

Both lists share the original **eleven-column** layout. **CPU MODEL @ SPEED**, **MEMORY**, **FLASH**, **USB PORTS**, **VOLTAGE**, **AMPS**, and **PRICE** are self-explanatory.

Two honest adaptations for the powerful list:

- **AMPS -> Wattage.** The 1U rackmount CCRs and industrial boxes run off AC mains, so their AMPS cell holds max wattage (e.g. `125W`) rather than DC amps, since wall current varies with voltage.
- **FLASH -> Storage bus.** Any non-SPI device -- x86 boards, the ARM SBCs, and the EdgeRouter -- puts its storage module or bus (`mSATA`, `M.2/SATA`, `M.2 NVMe`, `microSD`, internal `8GB`) in the FLASH column, because the OS lives on whatever storage you fit rather than a fixed SPI chip.

**PROS** and **CONS** are deliberately one line each -- enough to decide, not enough to hide the trade-off.

---

## Methodology

Support status is checked against the **OpenWrt Table of Hardware** and vendor spec pages; prices are approximate USD street and used-market values as of **November 2026**. Where a spec wasn't published -- a couple of CCR wattages, an entry-level RAM figure -- the value is marked with `~` and treated as an estimate.

Nothing here is future-cast: every device listed is real, shipping or available used today, and every one can be flashed with its open-source OS through the vendor's normal update path or a documented boot method -- nothing requires a bootloader exploit, chip-off, or rescue-flash.

This is a snapshot; OpenWrt support and street prices drift, so **re-check before you buy**.

---

## Rebuilding and Extending

The charts are generated from a small Python pipeline so the lists stay reproducible and easy to refresh. A shared library holds the palette and the Gnumeric/PNG rendering; each list is just a thin table of rows. **Add a device by appending a row and re-running the matching builder.**

| Script | Role |
|:---|:---|
| `scripts/router_rank_lib.py` | Shared rendering and Gnumeric XML builder |
| `scripts/build_router_rank_2026.py` | List 1 data |
| `scripts/build_powerful_options_2026.py` | List 2 data |

Both `.gnumeric` files open natively in Gnumeric and are plain gzipped XML underneath, so you can also hand-edit them if you'd rather skip the scripts.

---

## And Lastly -- The Old Versions

![./router-rank-2013-02-20.png](./router-rank-2013-02-20.png)

![./router-rank-2011-09-03.png](./router-rank-2011-09-03.png)
