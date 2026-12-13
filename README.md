<h1 align="center">Siemens Tia Portal - PLC and HMI Engineering Suite for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat&labelColor=1f2328" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-06b6d4?style=flat&labelColor=1f2328" alt="Release 2026"></p>

<p align="center"><i>Siemens Tia Portal - PLC programming, HMI design, step 7, wincc, automation software</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Siemens Tia Portal on Windows, reference page banner" width="100%"></p>

<h2 align="center">▶️ Setup Button</h2>

<p align="center">
  <a href="https://jones-stephanie11.github.io/siemens-tia-portal/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Siemens Tia Portal

Siemens Tia Portal is the engineering platform from Siemens for configuring SIMATIC controllers and designing HMI panels. It combines PLC programming, hardware configuration, and WinCC screen design in a single project tree, covering S7-1200, S7-1500, and related drive and safety devices.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 Pro 64-bit (version 1809) | Windows 11 Pro 64-bit, current build |
| CPU | Intel Core i5, 2.5 GHz | Intel Core i7 or Xeon, 3.0 GHz or faster |
| RAM | 8 GB | 32 GB or more for multi-controller projects |
| GPU or network | 1280x1024 display, standard Ethernet NIC | 1920x1080 or higher, dedicated PROFINET-capable NIC |
| Storage | 50 GB free SSD space | 200 GB free NVMe SSD |
| Product-specific | Free USB port or Ethernet link to the CPU | Physical S7-1500 or PLCSIM Advanced license for simulation |

## Recipes

### Recipe 1: Create a new S7-1500 project and add a CPU

Start a project and register the controller hardware before writing any logic.

1. Open Tia Portal and click **Create new project**, enter a name and path, then click **Create**.
2. In the Project tree, click **Add new device** and select **Controllers > SIMATIC S7-1500**.
3. Pick the exact CPU order number from the catalog, then click **OK** to insert it into the rack.
4. Confirm the PROFINET interface is present in **Device view** before continuing.

**Gotcha:** The catalog shows every firmware variant of a CPU. Selecting the wrong order number breaks online connection later and cannot be changed without deleting the device.

### Recipe 2: Write a ladder logic block for a start-stop circuit

Build a simple seal-in rung to learn how tags and blocks connect.

1. In the Project tree under **Program blocks**, double-click **Main [OB1]**.
2. Drag a normally open contact and a coil onto the first rung, then assign an input tag to the contact.
3. Right-click the coil and select **Insert contact** to place the seal-in branch around the start contact.
4. Compile with **Compile > Software (rebuild all)** and check the output window for errors.

**Gotcha:** Tag names with spaces or German umlauts compile fine locally but fail at download to some firmware versions. Use underscore naming from the start.

### Recipe 3: Design an HMI screen with a start button

Add a WinCC panel and bind a screen element to a PLC tag.

1. Click **Add new device**, choose **HMI > SIMATIC Basic Panel**, and pick a panel size matching your hardware.
2. In the HMI connection dialog, select the PLC you configured and confirm the connection is created.
3. Open the screen, drag a **Button** from the toolbox, and set its event to **SetBitInTag** on a PLC tag.
4. Compile the HMI and switch to **Start simulation** to test the button behavior.

**Gotcha:** The HMI connection uses the PLC's PROFINET address, not the USB programming cable. If both devices are not on the same subnet, the panel shows a connection error at runtime.

### Recipe 4: Download a project to a physical CPU

Push compiled logic to a connected S7-1500 and verify it runs.

1. Connect the programming PC to the CPU with an Ethernet cable and confirm the network adapter has a valid IP.
2. In the Project tree, right-click the PLC and choose **Download to device > Hardware and software (rebuild all)**.
3. Select the CPU from the **Download** dialog and set the interface to your Ethernet adapter.
4. After the prompt, allow the CPU to stop, download, and restart, then check the **Online and diagnostics** panel.

**Gotcha:** If the CPU has a different IP than the project, the download dialog finds it but the hardware configuration overwrites the address. Note the original IP before downloading.

### Recipe 5: Open and migrate a STEP 7 V5.5 project

Bring a legacy project into Tia Portal format without losing blocks.

1. Use **Project > Migrate project** from the Tia Portal start screen and select the existing `.s7p` file.
2. Read the migration report and note any blocks that cannot be converted automatically.
3. Resolve flagged S7-GRAPH or SCL source issues in the migrated project before compiling.
4. Save the migrated project under a new name to preserve the original file.

**Gotcha:** Migration is one-way. There is no export back to `.s7p` format, so keep the original V5.5 project archived separately.

### Recipe 6: Trace and fix a compile error in a function block

Interpret a red compile message and correct the block quickly.

1. Open the **Compile** output window and double-click the error line to jump to the offending network.
2. Read the error code, for example a missing instance DB or an unassigned parameter.
3. Fix the call or create the instance DB by right-clicking the FB and selecting **Generate instance data block**.
4. Rebuild only the affected block with **Compile > Software (compile changes)** to save time.

**Gotcha:** The output window truncates long error text. Hover the line or widen the column to read the full diagnostic before editing.

## FAQ

### Can I run Tia Portal without a physical PLC?

Yes. PLCSIM is included for S7-1200 and S7-1500 simulation and lets you test logic and HMI behavior on the programming PC. PLCSIM Advanced adds API and distributed mode for more complex test setups.

### Which Tia Portal version supports which Windows build?

Each Tia Portal release ships with its own compatibility list, and older versions refuse to install on newer Windows builds. Check the readme in the installer package for the exact supported Windows version before purchasing or installing.

### How do I share a project with a colleague?

Use **Project > Archive** to create a `.zap` archive and hand that file over rather than the raw project folder. The archive keeps project paths relative and avoids broken references after extraction.
​
### Does Tia Portal require a license key for every controller?

The engineering license covers the programming environment, but each runtime HMI and some options such as safety or PLCSIM Advanced need their own licenses. Check the Automation License Manager before commissioning a panel.

## Notes

Tia Portal, SIMATIC, STEP 7, and WinCC are trademarks of Siemens AG. Screen names, dialog labels, and compatibility details follow the official Siemens release documentation and may differ between versions.

<!-- m:a76eee3a15 -->
