Open Source Router Rankings -- November 2026

A modern revival of the classic 2011 and 2013 color-coded router charts, grading hardware on the one question that actually matters: how honestly does this thing run open-source firmware?

Buy a router off a shelf today and you're usually buying a black box. Vendor firmware that stops getting updates the day the support window closes, wireless drivers locked behind NDAs, and a bootloader that fights you the moment you try to flash anything of your own. The original OpenWrt Router Ranking charts (openwrt.bits-and-bytes.at, 2011 & 2013) cut through that by grading mainstream hardware on its open-source viability and color-coding the verdict so you could read it at a glance. This is the same idea, same green/blue/brown tiers, updated for the hardware that matters in November 2026.
The color code

The ranking is not about raw throughput. It's about how open and how viable each device is for a network you manage yourself.

    ? Green -- recommended. Mainline OpenWrt support, well-documented hardware, fair price. Buy these.
    ? Blue -- usable, with caveats. Community ports, aging silicon, closed Broadcom blobs, or modding required. Works, but know the trade-off going in.
    ? Brown -- skip, or project-only. Discontinued, end-of-life, aging MIPS, or dead-platform hardware whose open-source support has withered.

Both lists keep the original seven/five/four split: seven green, five blue, four brown.

![./router-rank-2026-11-15.png](./router-rank-2026-11-15.png)

The mainstream field: sixteen SOHO and edge routers you can actually buy, graded on OpenWrt support, SoC friendliness, RAM and flash headroom, and street price. The green band is dominated by MediaTek's MT798x family and genuinely open-hardware boards -- the Banana Pi BPI-R4 Pro leads with WiFi 7 and dual 10GbE SFP+, the OpenWrt One is the cheapest truly open board you can buy at $89, and the GL.iNet Flint 2 is the best plain SOHO value going. The usual Broadcom suspects (ASUS RT-AX86U) and the aging Marvell Armada boxes (WRT3200ACM, Turris Omnia) sit blue, penalized for closed drivers or stale silicon even when the hardware is otherwise fine. Brown is where aging and superseded gear lands -- the TP-Link Archer C7 is still cheap and fully supported, but its CPU is now genuinely too slow to recommend.

Editable spreadsheet: router-rank-2026-11-15.gnumeric

![./powerful-options-2026-11-15.png](./powerful-options-2026-11-15.png)

A second list for people who outgrew the SOHO shelf. It covers the MikroTik CCR Cloud Core Router line (the 72- and 36-core Tilera beasts alongside the modern 100G ARM flagships), open-hardware ARM networking boards like the SolidRun Macchiatobin, fanless x86 from Topton, Supermicro, Protectli, and the PC Engines APU1 through APU4, an industrial Core-i box from Advantech, and two clever outliers -- the NanoPi R6S ARM SBC and the Ubiquiti EdgeRouter 4. Every device here runs an open-source OS the honest way: mainline OpenWrt, pfSense/OPNsense, or EdgeOS, flashed through the vendor's normal update path or a documented boot method. No locked bootloaders, no exploit-driven installs.

The green band here is overwhelmingly x86 and open-hardware ARM, and that's the point: once you're spending CCR money, a fanless Atom, Celeron, N100, or Core-i board -- or the Macchiatobin's Armada 8040 with dual 10G SFP+ -- running pfSense or OPNsense gives you a real CPU, real Intel NICs, and zero SoC-vendor drama. The MikroTik CCRs dropped to blue this edition: astonishing hardware, but OpenWrt is only a partial community port on the ARM models and outright dead on the Tilera ones, whose toolchain died with the company. The CCR1072 -- 72 cores, 16GB ECC, eight 10G SFP+ -- is still the cautionary tale at the bottom: astonishing for 2014, brown for a reason.

Editable spreadsheet: powerful-options-2026-11-15.gnumeric
How to read the columns

Both lists share the original eleven-column layout. CPU MODEL @ SPEED, MEMORY, FLASH, USB PORTS, VOLTAGE, AMPS, and PRICE are self-explanatory. Two honest adaptations for the powerful list: the 1U rackmount CCRs and industrial boxes run off AC mains, so their AMPS cell holds max wattage (e.g. 125W) rather than DC amps, since wall current varies with voltage; and any non-SPI device -- x86 boards, the ARM SBCs, and the EdgeRouter -- puts its storage module or bus (mSATA, M.2/SATA, M.2 NVMe, microSD, internal 8GB) in the FLASH column, because the OS lives on whatever storage you fit rather than a fixed SPI chip. PROS and CONS are deliberately one line each -- enough to decide, not enough to hide the trade-off.
Methodology

Support status is checked against the OpenWrt Table of Hardware and vendor spec pages; prices are approximate USD street and used-market values as of November 2026. Where a spec wasn't published -- a couple of CCR wattages, an entry-level RAM figure -- the value is marked with ~ and treated as an estimate. Nothing here is future-cast: every device listed is real, shipping or available used today, and every one can be flashed with its open-source OS through the vendor's normal update path or a documented boot method -- nothing requires a bootloader exploit, chip-off, or rescue-flash. This is a snapshot; OpenWrt support and street prices drift, so re-check before you buy.
Rebuilding and extending

The charts are generated from a small Python pipeline so the lists stay reproducible and easy to refresh. A shared library holds the palette and the Gnumeric/PNG rendering; each list is just a thin table of rows. Add a device by appending a row and re-running the matching builder.

    scripts/router_rank_lib.py -- shared rendering and Gnumeric XML builder
    scripts/build_router_rank_2026.py -- List 1 data
    scripts/build_powerful_options_2026.py -- List 2 data

Both .gnumeric files open natively in Gnumeric and are plain gzipped XML underneath, so you can also hand-edit them if you'd rather skip the scripts.

and lastly the old versions:

![./router-rank-2013-02-20.png](./router-rank-2013-02-20.png)

![./router-rank-2011-09-03.png](./router-rank-2011-09-03.png)
