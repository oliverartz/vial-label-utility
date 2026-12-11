# Vial Label Utility

A Mac app for printing vial labels and round cap IDs over Bluetooth. It works with the **300 dpi Zebra ZD621** and includes a command-line tool.

**[Download Vial Label Utility 1.6.0 for Mac](https://github.com/oliverartz/vial-label-utility/releases/download/v1.6.0/Vial-Label-Utility-1.6.0-macOS-universal.dmg)** · [Release and checksum](https://github.com/oliverartz/vial-label-utility/releases/tag/v1.6.0)

Requires macOS 14 or later. The same installer runs on Apple silicon and Intel Macs.

1. Open the disk image and drag **Vial Label Utility** into **Applications**.
2. Open the app. Choose **Vial Label Utility → Settings** (⌘,), enter the serial number from your printer’s underside, and click **Save printer**.
3. With the printer nearby, click **Check printer** and allow Bluetooth access when prompted.
4. Choose the loaded stock. **Vial body + round cap** has separate text fields for the rectangle and circle. On first use, click **Print 1 test set**. If both words land in the right places, choose **Use this alignment**.
5. Enter your text and copies, then click **Prepare labels**. Review the preview and click **Print**. If prompted, look at the label at the printer exit and choose the shape you see. A mismatch stops the job.

For batches, choose **Import labels…** (⌘I), paste cells from Excel or open a CSV, TSV, or TXT file, then map the columns. The cap field supports multiple lines.

[Installation help and CLI examples](INSTALL.md)

Vial Label Utility is independently developed. Zebra is a trademark of Zebra Technologies Corporation. The model name identifies compatible hardware. Zebra Technologies does not sponsor or endorse this app.
