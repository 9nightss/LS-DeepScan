# LS-DeepScan

LS-DeepScan is a Windows-oriented local file-search prototype built with Python and CustomTkinter. It recursively walks a selected filesystem root, checks files with configured extensions, and searches their decoded contents and filenames for a case-insensitive query.

The project is aimed at local file discovery, troubleshooting, and system or server-side review across large storage layouts. The current implementation is an early GUI prototype: some controls describe planned functionality that is not yet connected to the scanner.

## Current capabilities

- **Recursive filesystem walk:** traverses the configured scan root with Python's `os.walk()`.
- **Case-insensitive search:** matches the query against the filename or decoded file content.
- **Extension filter:** scans files whose names end in one of the extensions configured in `ScanThread.target_extensions`.
- **Results view:** displays matching file names and paths in the main window.
- **Error reporting:** shows scan errors in the GUI and writes them to `scan_errors.csv`.
- **Progress and status indicators:** displays a progress bar, percentage label, and scanning/standby indicator.
- **Open result:** the results pane includes a double-click handler intended to open a matching file with the Windows default application.

## Important implementation status

The current source does **not** yet implement every option shown in the interface.

| Feature | Current status |
|---|---|
| Search the C: drive | Implemented; the scan root is hardcoded as `C://` |
| Search all connected drives | UI switch exists, but it is not connected to scan-root selection |
| Content preview | UI switch exists, but preview behavior is not implemented |
| File content search | Implemented as raw-byte reading followed by text decoding |
| Structured document parsing | Not implemented; DOCX/XLSX are not opened as document formats |
| Audio, video, and image analysis | Not implemented; these files are not decoded as media or subjected to OCR/transcription |
| Scan cancellation | Not implemented |
| Cross-platform operation | Not implemented; the current program uses Windows-specific APIs |

### How content matching works

For each file with a configured extension, the scanner reads the entire file into memory and tries a sequence of text encodings. If decoding succeeds, it performs a case-insensitive substring search. It does not use format-aware parsers for Office documents, databases, images, audio, or video.

The extension list is defined in `ScanThread.target_extensions` inside `LS-DeepScan.py`. You can edit that list to change which file extensions are considered, but adding an extension does not add support for interpreting that file format.

There is also a special-case filter for `.sql` files: decoded SQL content containing any of the words `microsoft`, `windows`, or `apple` is skipped before the normal query check.

## Requirements

- Windows
- Python 3.10 or newer (the version stated by the project; other versions have not been independently verified)
- CustomTkinter

Install the Python dependency:

```powershell
python -m pip install customtkinter
```

Tkinter is also required and is normally included with standard Windows Python distributions.

## Run

From the repository directory:

```powershell
python LS-DeepScan.py
```

The program checks for administrator privileges at startup. If it is not elevated, it invokes the Windows UAC elevation prompt and exits the original process. The elevated process then launches the application.

**Privilege note:** the current code requests elevation automatically; there is no standard-user mode or per-scan elevation option. Review the source and the scan scope before approving the UAC prompt. The scanner is intended to read files, but it operates with the permissions of the elevated process.

## Search workflow

1. Start the application and approve the UAC prompt.
2. Enter a non-empty search term in the search field.
3. Press **Enter** or click **Search**.
4. Review matching paths in the results pane and errors in the error tree.

The current implementation always creates the scan worker with `C://` as its root. The visible **All Drives** switch currently has no effect on that behavior.

## File extensions

The default extension list is:

```text
.txt  .docx  .xlsx  .csv  .log  .md
.xml   .html  .htm   .mp3  .mp4   .wav
.jpg   .png   .json  .py   .js    .java
.cpp   .cs    .rb    .php  .sql
```

This is an extension allowlist, not a list of fully supported parsers. In particular, binary Office and media formats are not interpreted according to their internal structures. A successful text decode does not mean that a file's semantic content has been extracted.

## Error log

The application writes `scan_errors.csv` in the process's working directory. At the beginning of each scan, it opens this file in write mode and replaces the previous log.

The CSV columns are:

- Date
- Error Code
- File Name
- Path

Current error codes:

| Code | Meaning |
|---:|---|
| 100 | Permission denied |
| 101 | File not found |
| 102 | Unsupported encoding / no decoded content |
| 105 | Other exception |

The encoding fallback includes ISO-8859-1, which can decode arbitrary byte values; consequently, error 102 should not be treated as a comprehensive detector for binary or malformed files.

## Known limitations and engineering notes

- **Single fixed scan root:** the scan root is hardcoded to `C://`; the drive-selection control is not wired into the worker.
- **Elevates on launch:** the application requests administrator privileges before the GUI starts.
- **Whole-file memory reads:** each eligible file is read completely into memory. Very large files can cause high memory use and slow scans.
- **No format-aware extraction:** DOCX, XLSX, media, and image formats are not parsed, transcribed, or OCR-processed.
- **GUI thread safety:** the worker thread calls GUI update methods directly. Tkinter UI operations should instead be marshalled onto the main event loop (for example, through a thread-safe queue polled with `after()`).
- **Progress reporting:** the total count includes all files found by the directory walk, while progress updates are not issued for every skipped extension. The percentage can therefore be misleading during a scan.
- **No cancellation or pause:** a running scan cannot currently be stopped through the interface.
- **Exclusion rule:** paths containing `C:\\Windows` are skipped. This is a simple path-substring check, not a configurable exclusion system.
- **Windows-specific behavior:** elevation uses `ctypes.windll`, and opening results uses `os.startfile`. Linux and macOS are not supported by the current source.
- **Log lifecycle:** `scan_errors.csv` is overwritten for every new scan rather than appended as a historical log.

Treat the project as a prototype, not as a validated forensic acquisition or evidence-preservation tool. It does not create forensic images, preserve chain of custody, calculate file hashes, or guarantee a complete search.

## Repository layout

```text
LS-DeepScan/
├── LS-DeepScan.py   # GUI, scan worker, search and error logging
├── README.md        # Project documentation
└── LICENSE          # The Unlicense
```

## License

This project is released under **The Unlicense**, dedicating the software to the public domain. See [LICENSE](LICENSE) for the full text.
