# Installation and first print

## Install on macOS

Download the universal disk image from the [release page](https://github.com/oliverartz/vial-label-utility/releases/tag/v1.6.0). Open the image, drag **Vial Label Utility** to **Applications**, eject the image, and launch the installed app.

This build is ad-hoc signed and has no Apple notarization. On managed Macs, follow your organization’s software installation policy. If macOS displays a developer verification message, Apple explains the available options in its [guide to opening apps safely](https://support.apple.com/en-us/102445).

## Connect your printer

1. In the app, open **Settings** with ⌘, and enter the **serial number** on the printer’s underside. Click **Save printer**.
2. Turn on the printer and Bluetooth on the Mac. With the printer nearby, click **Check printer**. Allow Bluetooth access if macOS asks.
3. Select the stock loaded in the printer. For the paired vial stock, print one BODY / CAP test set and check both pieces before confirming the alignment. The paired preset fits a center-fed roll with a circle on the left and rectangle on the right, as viewed at the printer exit.
4. Use **Prepare labels** to review a job, then **Print** to send it. After changing the text, copies, or stock, prepare the job again.

If the printer reports a pause after you close the lid, check the media, then press the printer’s Pause button once when ready to resume. For blank labels on a new roll, check that the stock and ribbon match. [ZD621 user guide](https://docs.zebra.com/us/en/printers/desktop/zd421-and-zd621-desktop-printers-user-guide.html)

## How the loaded roll is checked

Look at one row at the printer exit when the app asks which roll is loaded. Choose the shape you see. The original stock has one rectangle. The paired stock has a round cap and a rectangle. A different shape or incompatible row length stops the job before print data is sent. The ZD621 checks the feed length and print area but cannot read the product number from these rolls.

On printers that report a lid-open count and uptime, the utility remembers the check on this Mac until the lid opens, the printer restarts, or the stock geometry changes. When those readings are unavailable, the app asks for the shape before each job. A previously accepted BODY / CAP alignment sets the artwork position. The loaded-roll check still applies.

## Use the CLI

The CLI is bundled in the app. The examples assume you installed it in **Applications**. Setting the printer in the app also configures the CLI.

```sh
cli="/Applications/Vial Label Utility.app/Contents/MacOS/vial-label"
"$cli" stocks
"$cli" status
"$cli" text --stock vial-cap --text 'Buffer A' --cap A1 --copies 2 --preview vial.png
```

The last command prepares a job and writes its PNG preview. To print it, use the job ID returned by the preparation command.

```sh
"$cli" send JOB_ID --send
```

If the CLI asks which roll is loaded, inspect a row and pass the observed stock with the same prepared job. Use `original` for the single rectangle or `vial-cap` for the matching rectangle and circle. After seeing paired stock, send the same job this way.

```sh
"$cli" send JOB_ID --send --observed-stock vial-cap
```

On a printer with load tracking, you can also record an observation before preparing jobs using `"$cli" confirm-roll vial-cap`. The `confirmed_stock` field in `status` shows the currently valid check.

For a CLI-only setup, use `"$cli" set-printer SERIAL`. Use `"$cli" alignment-test --send --observed-stock vial-cap` to print one test on the paired stock, inspect both pieces, then use `"$cli" confirm-alignment JOB_ID` if the positioning is correct.

Label text, previews, and print-job history are stored in your Mac account under `~/Library/Application Support/Vial Label Utility/`. Printing uses a local Bluetooth connection. When reporting a problem, use synthetic example labels.
