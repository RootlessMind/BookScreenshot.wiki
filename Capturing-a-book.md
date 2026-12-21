This page shows how to capture a book from your reader app and turn it into a PDF. Everything happens on the **Capture** tab.

> **Before you start:** open the book in your reader on the page where you want the capture to begin. Keep the reader on the screen you are capturing.

The numbers in the picture match the four steps on this page.

<p align="center"><img src="images/capture-01-main-window.png" alt="The Capture tab, with the four steps numbered"></p>

## 1. Choose your reader profile

A reader profile tells BookScreenshot where the book is on your screen: the area to capture and where to click to turn the page.

<p align="center"><img src="images/capture-02-reader-profile.png" alt="The reader profile card"></p>

1. The drop-down list. Click it to open the list of profiles.
2. The ready-made profiles. They are made for Persian readers (Fidibo, Ketabrah and Taaghche), so you can ignore them. To hide or delete them, see the tip below.
3. **New custom profile…** creates a profile for your own reader. You can also use **Manage profiles…**.
4. **Rotate** and **Re-detect**, explained below.

Under the drop-down you can see the size of the capture area, for example *1920 × 1009 px area*. The **Capture area** card shows the same area as a picture. Click **Adjust area & points…** to change it.

> **Tip: remove the ready-made profiles.** Click **Manage profiles…**. Turn a profile off to hide it from the list, or click **Delete** to remove it. A deleted ready-made profile can be brought back with **Restore deleted defaults**.

### Rotate: capture in portrait mode

**Rotate** turns your screen to portrait mode, so you can capture books that way. This has two benefits:

1. The book has more room to expand in the reader, which gives better output quality.
2. EPUB books look like a normal book page in the reader, so the PDF has the same proportions as other ebooks.

If Windows can't rotate the screen from here, rotate it in the Windows display settings instead.

### Re-detect

**Re-detect** checks the screen size again. BookScreenshot notices changes to your screen by itself, so you rarely need it. It is there just in case.

## 2. Set how many pages to capture

In the **Capture** card, fill in the fields:

<p align="center"><img src="images/capture-03-capture-fields.png" alt="The fields of the Capture card"></p>

| No. | Field | What to enter |
| --- | --- | --- |
| 1 | **Pages to capture** | How many pages to capture. At least 1. |
| 2 | **Page-turn delay (ms)** | How long to wait after each page turn. The default is 300. If pages come out missed or repeated, raise it. |
| 3 | **Pause after pages** | Optional. Page counts where the capture should pause, for example `50, 120, 300`. While it is paused you can use the reader or other apps, then press **Resume**. |
| 4 | **Turn pages with** | **Mouse click** or **Arrow key**. Some readers do not react to arrow keys. If pages don't turn, use **Mouse click**. |

## 3. Choose where the files go

Click **Expand** in the **Output** card to see the options.

<p align="center"><img src="images/capture-04-output.png" alt="The Output card, with the options numbered"></p>

**Screenshots**

1. **Capture name:** the name of the folder for this capture. The path is shown below it. The folder button lets you choose another place.
2. **Image format:** **PNG**, **JPEG** or **WebP**. PNG pages are slower to save and the PDF takes longer.
3. **Quality:** see the list below.
4. **Add the profile name:** **No**, **Before** or **After** the capture name.

<p align="center"><img src="images/capture-05-quality.png" alt="Choosing the quality"></p>

| Quality | When to use it |
| --- | --- |
| 100 · maximum | The best quality, with the biggest files. |
| 95 · very high | The default. |
| 90 · high | Good quality, smaller files. |
| 85 · balanced | A balance of quality and size. |
| 80 · smaller files | The smallest files. |

**Create a PDF**

5. **Create a PDF:** turn it on to build a PDF from the captured pages.
6. **PDF file name:** leave it empty to use the capture name. The PDF is saved next to the screenshots.
7. **Watermark selected pages:** adds your watermarks to the pages you choose. Use **Edit watermarks…** to set them up.
8. **Keep the screenshots:** turn it off if you only want the PDF.
9. **Open the folder when finished:** opens the folder when the capture is done.

## 4. Start the capture

Click **Start capture** (number 4 in the first picture).

- The window minimizes while capturing.
- Press **Esc** to stop at any time.
- A stopped capture can be continued later from the **Sessions** tab.

When it is done, you see **Capture complete**.

<p align="center"><img src="images/capture-06-complete.png" alt="Capture complete"></p>

1. How many pages were captured, the PDF name, and whether the screenshots were kept.
2. The folder where the files are.
3. **Open folder** shows your files.
4. **New capture** starts another one.

## If something goes wrong

- **Pages are missed or repeated:** raise **Page-turn delay (ms)**.
- **Pages do not turn:** set **Turn pages with** to **Mouse click**.
- **The capture area is wrong:** click **Adjust area & points…**.
