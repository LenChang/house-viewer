# HouseViewer

HouseViewer is a pair of single-file HTML tools for viewing homes for sale (the UI is in Traditional Chinese):

| File | Device | Purpose |
|---|---|---|
| `code/HouseViewer_Mobile.html` | Phone | Use on site: fill in the checklist, mark problems, take photos, and export one ZIP per property |
| `code/HouseViewer_Desktop.html` | Computer | Keep long-term records: import the ZIPs, compare properties side by side, and back up or merge archives |
| `index.html` | Phone | A copy of the Mobile tool, used as the GitHub Pages entry point |

There is no server, build step or account. All data stays in your browser.

## Repo layout

```
index.html        # copy of the Mobile tool (served by GitHub Pages)
code/             # source of each tool
  HouseViewer_Mobile.html
  HouseViewer_Desktop.html
```

After you edit `code/HouseViewer_Mobile.html`, copy it over `index.html` again so GitHub Pages serves the latest version.

### GitHub Pages

1. Push the repo to GitHub.
2. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, then select branch `main` and folder `/ (root)`.
3. The Mobile tool will be at `https://<user>.github.io/<repo>/`. The Desktop tool will be at `https://<user>.github.io/<repo>/code/HouseViewer_Desktop.html`.

Pages are served over HTTPS, so IndexedDB works and you can use **Add to Home Screen** on your phone.

## Requirements

- A current browser: Safari, Chrome or Edge.
- **Open the file directly in the browser.** In-app previews (for example email, chat apps or cloud-drive viewers) often block IndexedDB. When that happens, a yellow warning (`此預覽環境禁止瀏覽器資料庫`) appears and photos and saving won't work. Download the file first, then open it.
- **An internet connection for ZIP export and import.** The tools load [JSZip](https://stuk.github.io/jszip/) from cdnjs. Filling in the checklist works offline.

## Workflow

```
Mobile (at the property)            Desktop (at home)
───────────────────────             ─────────────────
Fill checklist + photos  ──ZIP──►   Import ZIP(s) → compare → export Archive JSON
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

### 2. At home: Desktop

1. Open `code/HouseViewer_Desktop.html` in a desktop browser.
2. Under **匯入物件封存**, select one or more ZIP files exported from Mobile.
3. All properties show in a comparison table: name, price, ping, renovation rate, ☠️ issue count, real cost, conclusion and **匯入日期** (import date). Click a row to see details and photos, including the import date and the date it was exported from Mobile. If a date wasn't recorded (for example, data imported before this feature existed), it shows **未知**.
4. Desktop's **真實成本** (real cost) adds a 15% contingency on renovation, so it's higher than the Mobile estimate:
   `real cost = price + ping × rate + (ping × rate × 15%)`

### Backup and merge (Desktop)

- **匯出 Desktop Archive JSON** downloads `HouseViewer_Desktop_Archive.json`, which holds every property record.
  ⚠️ **Photos are not included** in this JSON. Keep the original ZIPs as your photo backup.
- **匯入 Archive JSON（Merge）** merges an archive into the current database.

## Duplicate handling

Each property gets a permanent UUID (`propertyId`) when it's created on Mobile. Importing the same data twice won't create duplicates:

- A property whose ID already exists is **skipped**. It is never overwritten.
- Photos whose IDs already exist are skipped too.
- The status line reports how many items were added and how many were skipped.

So if you need to update a property you already imported, there's no in-app way to replace it.

## Where data is stored

| Tool | Storage |
|---|---|
| Mobile | `localStorage` key `HV_current` (current property fields); IndexedDB `HV_Photos` (compressed photos) |
| Desktop | IndexedDB `HV_Desktop` (stores `properties` and `images`) |

All data belongs to the browser and file location where you opened the tool. Clearing site data, switching browsers or moving the HTML file can make it look empty. Exported ZIPs and Archive JSON are your real backups.

## Tips

- Original full-resolution photos stay in your phone's photo library. Only compressed copies go into the ZIP.
- Export the ZIP right after each viewing, before you hit Reset.
- To move data to another computer, copy the ZIPs over and import them again. That brings the photos along, which Archive JSON doesn't.
