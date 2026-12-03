# Taka Checker | CVAT Annotation Checker

A fast, client-side annotation checker for **CVAT (`CVAT for images 1.1`)** exports. Everything runs locally in your browser—no images or annotation files are ever uploaded.

* **Live Tool:** Open `https://rhr18818.github.io/cvat-mismatch-count/` (or open `index.html` locally)
* **CVAT Overlay Companion Script:** [rhr18818/violent_monkey_cvat](https://github.com/rhr18818/violent_monkey_cvat)

---

## What It Checks

1. **Table 1 · Total Check:** Verifies that the sum of `note_*` labels in each frame matches the Taka amount written in the image filename (e.g. `..._170tk_...` → `note_100 + note_50 + note_20 = 170`).
2. **Table 2 · Structure Check:** Verifies that each frame has valid counts of `num_*` (default max **4** per note) and `text_num_*` (default max **1** per note) boxes.
3. **Quick Copy & Export:**
   * Copy shown frame numbers per table (or combined across both tables).
   * Download CSV reports for shown rows or the full dataset.
   * Click **`Copy for CVAT overlay`** to send all problem frames directly into CVAT so you can fix them without switching tabs.

---

## One-Time Setup: Show Errors Directly Inside CVAT

To view and jump through problem frames directly on your CVAT screen without switching tabs, install the companion overlay once:

### 1. Install Violentmonkey
* **Firefox:** [Violentmonkey on Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/violentmonkey/)
* **Google Chrome / Brave / Edge:** [Violentmonkey on Chrome Web Store](https://chromewebstore.google.com/detail/violentmonkey/jinjaccalgkegednnccohejagnlnfdag)

### 2. Chrome & Brave Users Only — Enable User Scripts
*(Firefox users can skip this step and go straight to Step 3.)*
1. Open `chrome://extensions` (Chrome) or `brave://extensions` (Brave).
2. Find **Violentmonkey** and click **Details**.
3. Scroll down and turn **ON** **`Allow User Scripts`** *(on older browser versions without this toggle, turn **ON** **Developer mode** at the top-right instead)*.
4. Toggle Violentmonkey **Off and On** once (or restart your browser).

### 3. Add the CVAT Overlay Script
1. Open **[rhr18818/violent_monkey_cvat](https://github.com/rhr18818/violent_monkey_cvat)**, click on the script file inside it, and copy the entire code *(use the **Copy raw file** button, or select all and copy)*.  
   *(Shortcut: If the filename ends with `.user.js`, clicking **Raw** on GitHub will automatically open Violentmonkey's 1-click **Confirm installation** prompt instead of copying and pasting.)*
2. Open your **CVAT** tab (`https://cvat.moniruzzaman.xyz`, or whichever CVAT platform URL you are using).
3. While on that CVAT tab, click the **Violentmonkey** icon in your browser's top-right toolbar *(if hidden, click the puzzle-piece **Extensions** icon first to find and pin Violentmonkey)* → click **`+`** (**Create a new script**).
4. Delete everything currently inside the script editor, and paste the script you copied from GitHub.
   * *Using a different CVAT domain?* Check the `// @match` lines near the top of the script and make sure your CVAT URL is listed (for example: `// @match https://your-cvat-domain.com/*`).
5. Press **`Ctrl + S`** (or click **Save & Close**) inside Violentmonkey.

### 4. Verify on CVAT
Open any CVAT annotation job (for example, `https://cvat.moniruzzaman.xyz/tasks/1/jobs/70`) and **refresh the page** (`Ctrl + R` / `F5`).  
You will see a small floating **`Taka`** box in the bottom-left corner of CVAT. *(Note: By design, the box only appears inside a job page `/jobs/<number>`, not on the main Tasks or Jobs list page.)*

---

## Daily Review Workflow

### Step 1: Export from CVAT
1. Press **`Ctrl + S`** inside CVAT so all unsaved boxes are included.
2. Click **Menu** (inside a job) or **Actions** (on the task page) → **Export task/job dataset**.
3. Set **Export format** to **`CVAT for images 1.1`** and turn **Save images** **OFF**.
4. Click **OK**, then download the `.zip` from the **Requests** page.

### Step 2: Run Taka Checker
1. Open **Taka Checker** and drop the `.zip` file onto the upload box.
2. Review the tables if needed, then click **`Copy for CVAT overlay`** right above Table 1.

### Step 3: Fix Frames Inside CVAT (No Tab Switching)
1. Switch back to your **CVAT job tab** (you won't need the Taka Checker tab again for this job).
2. In the floating **`Taka`** box at the bottom-left corner of CVAT, click inside the text area and press **`Ctrl + V`** (or click **Paste from clipboard**).
3. Use **`▶`**, **`◀`**, or **`List`** to jump straight to each flagged frame, read the exact error and `Counts per value`, fix the boxes, and click **`Mark done`**.
4. Drag the dark **`Taka`** header bar to reposition it, or click **`–`** to shrink it to a single-line status bar.

---

## Advanced Options (Optional)
Click **Advanced: rules, label & filename patterns** under the upload box to adjust:
* **Max num per note** / **Max text per note**
* Custom regex patterns for filename amounts and label names (`note_*`, `num_*`, `text_num_*`)
