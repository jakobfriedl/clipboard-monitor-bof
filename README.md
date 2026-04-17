# Clipboard Monitor

Async BOF which monitors clipboard changes on the system and prints the clipboard contents to the agent console. In a user-defined interval, the `GetClipboardSequenceNumber` API is used to determine if the clipboard has been updated. If a change has been detected, the agent is woken up from sleepmask and the clipboard contents are captured and printed to the console. This BOF mainly supports retrieving text content, however, copied images/screenshots are also extracted as a base64-encoded BMP file, which can be decoded locally.

This BOF can only be used with frameworks that have asynchronous BOF loading capabilties, such as [Conquest](https://github.com/jakobfriedl/conquest/).

## Usage

Build the object files.
```bash
make 
```

With this repository, a [Conquest Python Module](.\dist\clipboard-monitor.py) is included that registers the `clipboard-monitor` command. When executed, this command also immediately retrieves the current clipboard contents. 

```
Monitor and output clipboard changes to the agent console.
MITRE ATT&CK: T1115

Usage: clipboard-monitor [--interval interval]
Example: clipboard-monitor --interval 2

Optional arguments:
  --interval interval       INT        Polling interval in seconds (default: 5).
```

![Clipboard Monitor](./assets/command.png)

Images can be decoded using the following command.

```bash
echo -n "<base64>" | base64 -d > clipboard.bmp
```
