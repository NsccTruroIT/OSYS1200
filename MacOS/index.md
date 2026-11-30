# In-Class Activity: macOS for Windows Admins (Field Trip)
**Student Name:** ___________________________

> **Submission:** Record your answers (and any requested checks) in a document or text note to submit to Brightspace, or complete on the worksheet as directed by your instructor.

---

### Part 1: System Reconnaissance (System Info)
*Use **Apple Menu () > About This Mac** and **System Settings > Network** to answer the following.*

1. **Identify the OS:**
   * What is the macOS Version Number? __________________
   * What is the Code Name (e.g., Sonoma, Sequoia, Tahoe)? __________________
   * *Admin Check:* Is the processor an **Intel** chip or **Apple Silicon** (M1/M2/M3/M4)? __________________

2. **Network Identity:** *(Open **System Settings > Network**, click your active interface, then click **Details...**)*
   * What is the IPv4 Address of this Mac? __________________
   * What is the Router (Gateway) IP Address? __________________
   * Under the **DNS** tab, what DNS Server IP address(es) are listed? __________________

3. **Storage Analysis:**
   * Go to **System Settings > General > Storage**. How much space is currently occupied specifically by **Applications**? __________________

---

### Part 2: Environment Setup (User Preferences)
*Customize the workspace in **System Settings > Desktop & Dock** (and **Finder**) to suit a power-user workflow. Check the box once completed.*

- [ ] **Theme:** Enable **Dark Mode** (**System Settings > Appearance**).
- [ ] **Workspace:** Move the **Dock** to the *Left* side of the screen (**System Settings > Desktop & Dock**).
- [ ] **Real Estate:** Set the Dock to **"Automatically hide and show the Dock"** (**System Settings > Desktop & Dock**).
- [ ] **Menu Bar:** Set **"Automatically hide and show the menu bar"** to **On Desktop Only** (**System Settings > Desktop & Dock**).
- [ ] **The "IT Pro" View:** Open **Finder**, go to **Finder > Settings > Advanced** (or `Cmd + ,`), and check **"Show all filename extensions."** (*Why? Because `malware.pdf.exe` is a real threat*).

---

### Part 3: Devices & Hardware
*Dig deeper into how the hardware is interacting with the OS.*

1. **The "Mouse Fix":**
   * Go to **System Settings > Mouse** *(or **Trackpad > Scroll & Zoom** if on a MacBook)*. Locate **"Natural scrolling"** and turn it **OFF**.
   * *Question:* Why was it "backwards" by default?
   * *Answer:* __________________________________________________________________
   *(Hint: Think about how you use a smartphone screen vs. a scrollbar).*

2. **File System & Physical Disk:**
   * Open **Disk Utility** (`Cmd + Space` > Type `Disk Utility`).
   * **Important:** In the top menu bar, click **View > Show All Devices** (`Cmd + 2`). *(By default, Disk Utility hides the physical hardware!)*
   * Select **Macintosh HD** to check its volume format: what **File System** format is it using? (e.g., NTFS, HFS+, APFS) __________________
   * Now select the **top-level physical drive** above it (e.g., `APPLE SSD...`): is it listed as **SATA**, **NVMe / PCI-Express**, or **Apple Fabric**? __________________

3. **Updates:**
   * Open **System Settings > General > Software Update** *(if not restricted by lab MDM)*. Are there any pending **Software Updates** (OS patches)? (Yes/No) __________________

4. **Connectivity (If Wi-Fi is Unlocked/Available):**
   * *(Note: If your lab Mac is wired via Ethernet and Wi-Fi is locked by lab policy, note "Wired Ethernet / Wi-Fi managed" and skip switching networks.)*
   * Otherwise, connect to the **NSCCGuest** Wi-Fi network.
   * *Observation:* Unlike Windows, did a captive portal (webpage) pop up automatically, or did you have to open Safari manually to trigger it? __________________

---

### Part 4: Terminal Challenge
*Open the **Terminal** app (`Cmd + Space` > Type `Terminal`) to complete these tasks.*

1. **Connectivity Test:**
   * Run a ping command to Google (`ping 8.8.8.8`, or `ping google.com` / your gateway IP if external ICMP is filtered).
   * *Challenge:* How do you **STOP** the ping command? (Hint: Unlike Windows, macOS `ping` runs continuously, and it's not `Esc`). __________________

2. **The Hosts File:**
   * Run the command `cat /etc/hosts`.
   * What is the IP address associated with `localhost`? __________________
