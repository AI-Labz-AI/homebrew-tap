# AI LABZ Homebrew tap

This tap currently publishes one formula, `atlas-care`.

## atlas-care

[Atlas Care Core](https://github.com/AI-Labz-AI/atlas-care-core) is a read-only macOS CLI for a Mac that feels slow. It samples CPU activity, memory pressure, swap activity, and available storage over a short window. Missing readings stay visible. They are not shown as zero.

It leaves settings and files alone. It does not repair the Mac, quit apps, or delete files. There is no account, no network connection, and no telemetry.

```sh
brew install ai-labz-ai/tap/atlas-care
```

Homebrew installs Node.js. This install was verified on Apple silicon. Intel Homebrew has not been tested. Open a new Terminal window if the shell was already open, then:

```sh
atlas-care --version
atlas-care --diagnose-slow 30
```

`0.1.1` is the current formula. Run the scan while the Mac feels slow. The window can be 5 to 300 seconds, and the command samples about every 3 seconds. Ctrl-C stops the scan and still reports the samples already taken.

Exit 0 means the diagnosis completed, including a quiet window. Exit 1 means partial: you cancelled, or some evidence was missing. Exit 2 means it failed unexpectedly. For exit 2, run the same command once more. If it fails again, send the version, the chip, and the macOS version. Read the report before you share it. It can include application names.

This is the shape of that report. The figures in the picture are examples, not measurements from a computer.

![Example of an Atlas Care diagnosis](example-diagnosis.png)

### What the four readings mean

CPU activity is how busy the processor was during that window. A high sample means the CPU was busy then. The report does not stop the busy process.

Memory pressure is the Mac's own memory-pressure signal for the window. It is not a percentage invented by the tool. If the signal could not be read, the report says the reading is missing.

Swap activity is swap use during the same window. Swap can climb when memory is tight. The tool does not purge swap.

Available storage is free space on the volume it could read. A full disk can make a Mac feel slow. The tool does not delete files to free space.

### Remove it

```sh
brew uninstall ai-labz-ai/tap/atlas-care
```

Without Homebrew, the checksummed tarball install is in the [project install guide](https://github.com/AI-Labz-AI/atlas-care-core#install-the-cli-on-a-mac). The signed Mac app is not available for download.

Questions belong on the [slow-Mac Q&A](https://github.com/AI-Labz-AI/atlas-care-core/discussions/8).
