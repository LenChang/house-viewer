# HouseViewer

HouseViewer is a pair of single-file HTML tools for viewing homes for sale (the UI is in Traditional Chinese):

| File | Device | Purpose |
|---|---|---|
| `code/HouseViewer_Mobile.html` | Phone | Use on site: fill in the checklist, mark problems, take photos, and export one ZIP per property |
| `code/HouseViewer_Desktop.html` | Computer (Chrome) | Read a folder of ZIPs and compare properties side by side |
| `index.html` | Phone | A copy of the Mobile tool, used as the GitHub Pages entry point |

There is no server, build step or account. Mobile data stays in your phone's browser; Desktop reads a folder of ZIPs on your computer.

## Repo layout

```
index.html        # copy of the Mobile tool (served by GitHub Pages)
code/             # source of each tool
  HouseViewer_Mobile.html
  HouseViewer_Desktop.html
  data/           # your ZIPs for Desktop (git-ignored, create it yourself)
```

After you edit `code/HouseViewer_Mobile.html`, copy it over `index.html` again so GitHub Pages serves the latest version.

### GitHub Pages

1. Push the repo to GitHub.
2. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, then select branch `main` and folder `/ (root)`.
3. The Mobile tool will be at `https://<user>.github.io/<repo>/`. The Desktop tool will be at `https://<user>.github.io/<repo>/code/HouseViewer_Desktop.html`.

Pages are served over HTTPS, so IndexedDB works and you can use **Add to Home Screen** on your phone.

## Requirements

- Mobile: a current browser (Safari, Chrome or Edge). Desktop: **desktop Chrome**.
- **Open the file directly in the browser.** In-app previews (for example email, chat apps or cloud-drive viewers) often block IndexedDB. When that happens, a yellow warning (`此預覽環境禁止瀏覽器資料庫`) appears and photos and saving won't work. Download the file first, then open it.
- **An internet connection for ZIP export and reading.** The tools load [JSZip](https://stuk.github.io/jszip/) from cdnjs. Filling in the checklist works offline.

## Workflow

```
Mobile (at the property)            Desktop (at home)
───────────────────────             ─────────────────
Fill checklist + photos  ──ZIP──►   Copy ZIPs into data/ → 重新讀取 → compare
```

### 1. On site: Mobile

1. Open the GitHub Pages URL (or `index.html`) on your phone. On iOS you can use **Share → Add to Home Screen**.
2. Enter the basics: **社區／物件名稱** (name), **地址** (address), **房價（萬）** (price, in units of NT$10,000) and **室內坪數** (indoor area in ping).
   Below these fields, tap **📷 拍照／選照片** under **現場開價照片** to photograph the asking price shown at the viewing (a price sign or the agent's quote).
3. Check the cost estimate. Renovation is fixed at **15 萬/坪**:
   `total = price + indoor ping × 15`
4. Go through the checklist (**看屋清單**). It has four sections:
   - A: building and structure
   - B: leaks and interior
   - C: plumbing, wiring, elevator and community
   - D: documents and the transaction

   For each item you can:
   - tick the checkbox once you've inspected it
   - tap **📷** to attach photos (they're compressed to a max of 1920px JPEG)
   - tap **☠ 標記問題** to flag a problem

   Each section ends with **🚨 重大警訊** (deal-breakers). If any of them applies, don't place an offer (斡旋) yet.
5. Pick a conclusion (**結論**): `補文件再談` (get more documents first), `可進入議價` (OK to negotiate) or `暫不考慮` (pass). Add notes (**備註**) if needed.
6. Tap **📦 匯出單一物件 ZIP**. You get `<name>_<id>_<YYYYMMDD>.zip` (the date is the export date), which contains:
   ```
   property.json        # all fields, checks, issues, permanent UUID, exportedAt
   photos/photo_001.jpg
   photos/photo_002.jpg ...
   ```
7. Tap **🔄 Reset／新物件** to start on the next property.
   ⚠️ Reset deletes the current property and its stored photos. **Export the ZIP first.**

Your current property saves automatically, so you can close the tab and come back later. The status line shows how many photos are stored and their size.

### 2. At home: Desktop (Chrome only)

The Desktop tool reads ZIPs straight from a folder. **The folder is the source of truth**: drop a ZIP in and the property appears, delete the ZIP and it disappears. There's no import step.

1. Create a `data` folder next to `HouseViewer_Desktop.html` (for example `code/data/`) and copy the ZIPs from Mobile into it.
2. Open `code/HouseViewer_Desktop.html` in **desktop Chrome**. Other browsers show a warning, because folder access uses Chrome's File System Access API.
3. Click **選擇資料夾** and pick the `data` folder. Chrome remembers your choice.
4. Next time, open the page and click **🔄 重新讀取**. Chrome may ask you to allow access once per session. After adding new ZIPs, just click **🔄 重新讀取** again.
5. All properties show in a comparison table: name, price, ping, renovation rate, ☠️ issue count, real cost, conclusion and **匯入日期**. Click a row to see the details, the **現場開價照片** (asking-price photos), the other photos and the source file name.
6. Desktop's **真實成本** (real cost) adds a 15% contingency on renovation, so it's higher than the Mobile estimate:
   `real cost = price + ping × rate + (ping × rate × 15%)`

How the folder is read:
- Only `.zip` files at the top level of the folder are read. Subfolders and other files are ignored, and nothing is ever modified.
- **匯入日期** is read from the `_YYYYMMDD` date at the end of the ZIP file name (for example `測試社區_bc5d7d76_20261127.zip` → `2026/11/27`). Mobile adds this date automatically when it exports. **手機匯出日期** is the exact export time stored inside the ZIP. Either one shows **未知** if it's missing or invalid (for example an older ZIP with no date in its name, or an impossible date such as `20261340`).
- **Duplicates:** if several ZIPs have the same property ID (for example, you exported the same property twice), only the one with the newer export date is shown, and the status line warns you.
- **Errors:** ZIPs that can't be read (corrupt, or missing `property.json`) are listed in red with the reason. The rest still load.

## Where data is stored

| Tool | Storage |
|---|---|
| Mobile | `localStorage` key `HV_current` (current property fields); IndexedDB `HV_Photos` (compressed photos) |
| Desktop | Your `data` folder of ZIPs (the real data). Chrome IndexedDB `HV_Desktop_Folder` only remembers which folder you picked |

Mobile data belongs to the browser where you opened it, so export ZIPs regularly. For Desktop, the ZIP folder **is** the backup: copy it to another computer, pick it in Chrome, and everything shows up.
## Tips

- Original full-resolution photos stay in your phone's photo library. Only compressed copies go into the ZIP.
- Export the ZIP right after each viewing, before you hit Reset.
- To move Desktop to another computer, copy the HTML and its `data` folder over.
