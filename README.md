# Corolys

**Your R results, live in Word.** Corolys links the numbers, tables and figures in your manuscript to the R analysis
they come from. When the analysis changes, the document follows: no more copying values by hand, no more stale
p-values in the final draft.

> Corolys is in public beta. It's free to try; expect rough edges and tell us about them (the **Feedback** button is
> in the app and in Word).

![A Word manuscript with values from R and the Corolys pane](docs/screenshots/word-live-values.png)

**[Download the latest version](https://github.com/vib6445/corolys-releases/releases/latest)** · Windows 11 and macOS 12 or later · Microsoft Word · R

## What Corolys does

- **Live values from R.** Pick a coefficient, a mean, a test statistic or a p-value in the Corolys pane in Word and
  insert it into your text. It stays linked to the object in your R session.
- **Updates as you work.** Rerun your analysis (new data, a changed filter, a different model) and Corolys updates
  every linked value in the document. One undo takes an update back; you can also switch to updating only when you
  click **Update all**.
- **APA style out of the box.** Statistics come out formatted the way journals expect: *p* < .001 instead of
  p = 0.000, the right number of decimals, italic symbols, no leading zero where APA drops it.
- **Tables and figures.** Insert regression tables, descriptive tables and plots from R as real Word tables and
  pictures with numbered captions and notes. They update like the values in the text.
- **Checks your manuscript.** Corolys finds numbers in the text that look like they came from R but aren't linked
  yet, suggests the matching result and flags values that no longer match the analysis.
- **Your files stay yours.** Everything runs on your computer. Your data, R session and documents are not uploaded
  anywhere, and co-authors without Corolys can still open and edit the document.
- **Keeps itself up to date.** Corolys checks for a new version a few seconds after it starts, shows a small
  **Update available** note, and installs only when you click **Update now**.

![A regression table and a figure inserted from R](docs/screenshots/word-table-figure.png)

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/desktop-project.png" alt="The Corolys app with the results of an R project"></td>
    <td width="50%"><img src="docs/screenshots/insert-window.png" alt="Choosing rows, columns, title and note before inserting a table"></td>
  </tr>
  <tr>
    <td>The Corolys app lists every result of your R project.</td>
    <td>Pick rows and columns, title and note before a table goes into Word.</td>
  </tr>
</table>

## Install

You need the **Microsoft Word** desktop app for Windows or Mac (Word for the web and Word on iPad are not supported) and
**R** ([cran.r-project.org](https://cran.r-project.org/), default settings are fine). Plan about 15 minutes until the
first value from R is in your document.

### 1. Download

Open the [latest release](https://github.com/vib6445/corolys-releases/releases/latest) and download the file for your
computer:

| Your computer | File |
|---|---|
| Windows 11 (64-bit) | `Corolys_<version>_x64-setup.exe` |
| Mac (Apple silicon or Intel, macOS 12 or later) | `Corolys_<version>_universal.app.tar.gz` |

You don't need the other files (`.sig`, `latest.json`, `SHA256SUMS`); the app's updater uses them.

### 2. Install the app

**Windows**

1. Open `Corolys_<version>_x64-setup.exe`.
2. Windows may show **"Windows protected your PC"**. The beta installer is not yet signed with a Microsoft
   certificate, so Windows SmartScreen doesn't know it. Click **More info**, then **Run anyway**. You see this only
   for the first install; updates from inside Corolys don't ask again.
3. Follow the installer.

**Mac**

1. Double-click `Corolys_<version>_universal.app.tar.gz`. It unpacks to **Corolys**.
2. Drag **Corolys** into your **Applications** folder and open it from there. The app is signed and notarized by Apple.

### 3. Set up Corolys

1. **Start Corolys** and follow the setup: confirm the certificate (it lets Word talk to Corolys on your computer),
   then click **Install add-in**.
2. **Connect R:** in Corolys, add a project, choose **Connect R session…**, click **Install in R**, then
   **Create invitation** and run the line it shows in R, `corolys::corolys_live()`.
3. **Open Word:** restart Word, then go to **Home › Add-ins › Corolys** and click **Connect**; allow the connection
   in Corolys. Now drag a value, a table or a figure from the pane into your document.
4. **Mac only, once:** in Corolys, under Word, click **Set up template** and choose **Save**. The first time Corolys
   writes a table, macOS asks whether Corolys may control Word: click **Allow**.

### Updates

Corolys looks for a new version a few seconds after it starts and every few hours while it runs. When there is one,
**Update available** appears at the top of the window; click it to read what's new and choose **Update now** or
**Later**. You can also check yourself with **Check for Updates…** in the app menu. Your projects and documents stay
as they are.

What changed in each version is on the [releases page](https://github.com/vib6445/corolys-releases/releases).

### Uninstall

In Corolys, open **Settings › Help › Remove Corolys completely**. It removes the app, the Word add-in, the template,
the certificate and the R package. On Windows you can also use **Settings › Apps › Corolys › Uninstall**. Your R
projects and Word documents stay.

## Something not working?

Click **Feedback** in Corolys or in the Word pane; the app version and system are sent along. If we ask for the log,
**Settings › Help › Export log** saves it to your Downloads folder.

## About this repository

This repository holds the installers and signed update packages of Corolys; it contains no source code. Each release
has the installers, a `.sig` signature per package, `latest.json` (the update feed the app reads) and `SHA256SUMS`.
The app installs an update only if its signature matches the key built into the app.
