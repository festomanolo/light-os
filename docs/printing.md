# Light OS — Printing

CUPS (the Common Unix Printing System) is **not started by default** in Light OS. This is intentional — printers are not plug-and-play in this configuration.

## Starting CUPS manually

```bash
# Start CUPS for this session
/etc/rc.d/rc.cups start

# Access the CUPS web interface
# Open http://localhost:631 in a browser
```

## Installing a printer

1. Start CUPS as above.
2. Open `http://localhost:631` in a browser.
3. Go to Administration → Add Printer.
4. Follow the wizard.

For common USB printers, CUPS should auto-detect the driver. For network printers, you will need the IP address or hostname.

## Making CUPS start at boot

If you have persistence enabled, add to `/etc/rc.d/rc.local`:

```bash
/etc/rc.d/rc.cups start
```

This file is on the persistent partition, so the change survives reboots.

## Printing from the command line

```bash
# List available printers
lpstat -p

# Print a file
lp -d PrinterName /path/to/file.pdf

# Print with options
lp -d PrinterName -o landscape -o media=A4 /path/to/file.pdf
```

## Alternative: network printing via another machine

If your main machine has CUPS running, you can print from Light OS by configuring it as an IPP client:

```bash
# Add a remote CUPS printer
lpadmin -p RemotePrinter -E -v ipp://192.168.1.10/printers/PrinterName
```

## PDF printing (always available)

CUPS installs a virtual PDF printer. To print to PDF without a physical printer:

```bash
# If CUPS is running, use the PDF printer
lp -d PDF /path/to/file.txt

# Without CUPS, use LibreOffice or unoconv for document conversion
unoconv -f pdf /path/to/document.odt
```
