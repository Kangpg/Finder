# Finder

Finder is a desktop app for searching local files and folders by name on 64-bit Windows. Index a single folder without administrator privileges, or index an entire NTFS drive and keep up with changes through the Windows USN journal.

## Getting started

Download the installer or portable ZIP from the [Finder v1.0.3 release](https://github.com/Kangpg/Finder/releases/tag/v1.0.3). Run the installer, or extract the ZIP and open `finder.exe`. Both editions run on Windows 10 or later. Rust is only needed to build Finder from source.

1. Open **Manage index** and choose a folder or an NTFS drive.
2. Type part of a filename or a search expression in the search box.
3. Double-click a result or press **Enter** to open it. Press **F5** to refresh the index.

Press **Ctrl+Alt+Space** to bring Finder back to the foreground. By default, closing the window leaves Finder running in the system tray. To quit, choose **Exit** from the tray menu.

## Searching

Combine words to narrow a search, use quotes to keep a phrase together, or add filters by extension or file type. Finder also supports wildcards, regular expressions, and full-path searches.

| Example | What it finds |
| --- | --- |
| `report 한국` | Names containing both `report` and `한국`, in any order |
| `"annual report"` | Names containing the phrase `annual report`, including the space |
| `foo \| bar` | Names containing either `foo` or `bar` |
| `!temp` | Names that do not contain `temp` |
| `ext:rs;cpp` | Files with a `.rs` or `.cpp` extension |
| `*.txt` | Names ending in `.txt` |
| `folder:` | Folders only |
| `path:Projects` | Items whose full path contains `Projects` |

- **Split view.** Search the same index in two panes, or point each pane at a different folder or drive.
- **Windows integration.** Results use native file icons and the Windows context menu. Open, rename, copy, or move selected files, or copy their paths.
- **Everyday use.** Revisit recent searches, save favorites, set up automatic refresh, and switch between English and Korean.

## How indexing works

Each index covers one folder or one NTFS volume. For a folder, Finder walks the directory tree and scans it again on refresh. For an NTFS drive, it reads file records from the Master File Table (MFT) and applies changes recorded in the USN journal. Drive indexing requires an active journal and permission to read the volume, which usually means running Finder as an administrator.

Finder is written in Rust and uses egui and eframe for the desktop interface. Indexing, searches, and file metadata lookups run in the background. A Unicode trigram index narrows the candidates for filename searches. When a query cannot use that index, Finder scans the indexed entries.

The results list shows up to 5,000 entries and reports the total number of matches. Searches cover filenames and paths. File contents, size and date filters, ReFS volume indexing, enumeration of every hard-link name, and live tracking of network shares are outside the current scope.

## Building from source

Install Rust 1.95 or later and the MSVC C++ build tools. The project's `.cargo/config.toml` selects the 64-bit Windows MSVC target.

```powershell
cargo build --release --locked
.\target\x86_64-pc-windows-msvc\release\finder.exe
```

## Command line

Use `finder-cli.exe` to create, save, search, or refresh an index and inspect its statistics. This example indexes a project folder, finds Rust and C++ files whose names exclude `target`, and refreshes the saved index.

```powershell
$app = '.\target\x86_64-pc-windows-msvc\release\finder-cli.exe'
& $app index --folder 'D:\Projects' --output '.\projects.reaidx'
& $app search --index '.\projects.reaidx' 'ext:rs;cpp !target' --json
& $app refresh --index '.\projects.reaidx'
```

## Documentation

- [User guide and implementation details (Korean)](docs/usage.md)
- [Architecture and search algorithm diagrams (Korean)](docs/architecture/README.md)
- [Development report, issue history, and comparisons (Korean, October 29, 2026)](docs/reports/2026-10-29/README.md)
- [Changelog (Korean)](CHANGELOG.md)

## Testing and packaging

```powershell
cargo fmt --check
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked
```

To build the Windows installer and portable ZIP, use `scripts/build-release.ps1` with NSIS 3.13. Both packages include dependency licenses and copyright notices in `THIRD-PARTY-NOTICES.txt`.

Developed and published by **Kangpg**.
