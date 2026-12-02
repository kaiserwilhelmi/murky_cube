# Murky Cube

A free Monte Carlo simulation add-in for desktop Excel on Windows. I built it for my operations classmates at CSU San Marcos. More on the project page: https://dawsonwilhelmi.com/murky-cube/

Download the latest version from [Releases](https://github.com/kaiserwilhelmi/murky_cube/releases/latest): `MurkyCube.xlam` is the add-in, and `LandedCost-sample.xlsx` is a practice workbook with made-up numbers.

## Installing

It works in Excel 2016 or later, including Microsoft 365, in both 32-bit and 64-bit Excel. It does not work in Excel for Mac, Excel on the web, or Excel on a phone or tablet. You don't need administrator rights, Python, or any change to Excel's macro settings.

1. Download `MurkyCube.xlam` from the latest release at https://github.com/kaiserwilhelmi/murky_cube/releases and save it in a folder you will keep, such as `Documents\Excel Add-ins`. Don't leave it in Downloads or inside a zip file.
2. Right-click the file, choose **Properties**, tick **Unblock** at the bottom of the General tab, and click **OK**. Windows marks downloaded files, and Excel blocks the macros in them until you do this. If there is no Unblock box, the file is already fine.
3. Open Excel and go to **File > Options > Add-ins**.
4. At the bottom, set **Manage** to **Excel Add-ins** and click **Go**.
5. Click **Browse**, pick `MurkyCube.xlam`, and click **OK**. Make sure **Murky Cube** is ticked and click **OK** again.

A **Murky Cube** tab now shows on the ribbon every time Excel starts.

To try it, download `LandedCost-sample.xlsx` from the same release (made-up numbers for practice), open it, and click **Start** on the Murky Cube tab. A small run window shows progress with Pause and Stop, and the forecast window opens after 10,000 trials.

### If it doesn't load

- If the tab doesn't show, or Excel says macros from this file are blocked, the file still needs unblocking. Close Excel and repeat step 2.
- Instead of unblocking, you can add the folder as a trusted location: **File > Options > Trust Center > Trust Center Settings > Trusted Locations > Add new location**.
- A school or work computer may block add-in macros altogether. Only IT can change that.

### Updates

When Excel starts, Murky Cube reads one small file, https://dawsonwilhelmi.com/murky-cube/version.json, and shows a note if a newer version is out. The request carries no name, version number or anything else about you, and nothing shows when you're offline. Each new version is announced once.

- To turn the check off, open **Run preferences** and clear **Check for a newer Murky Cube version when Excel starts**. The setting applies to your Windows user.
- **About** on the ribbon shows your version and can check on demand.

To update: close Excel, download the new `MurkyCube.xlam`, replace the old file in the same folder with the same name, unblock it as in step 2, and open Excel. Your workbooks keep their definitions.

### Remove it

1. **File > Options > Add-ins**, set **Manage** to **Excel Add-ins**, click **Go**.
2. Untick **Murky Cube** and click **OK**. The tab disappears.
3. To take it off the list completely, close Excel, delete or move `MurkyCube.xlam`, open Excel, go back to the same dialog and tick **Murky Cube**. Excel offers to remove it from the list.

Your workbooks keep their values, and their definitions stay saved inside them in case you install Murky Cube again.

### Good to know

- Before a run, Murky Cube remembers every input cell and puts the original values back when the run ends, is stopped, or hits an error.
- Definitions and run settings are saved inside your workbook, so a shared workbook carries its definitions with it.
- Speed depends on your model, because every trial is a full Excel recalculation.
- Results agree with other simulation tools within sampling error, not trial for trial, because Murky Cube uses its own random number generator.
