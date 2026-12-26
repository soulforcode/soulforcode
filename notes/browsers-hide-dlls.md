# Chrome hides DLLs from your folder

*December 2026 · from [FarkAl](https://github.com/soulforcode/farkal)*

FarkAl compares a program's folder on two computers. The obvious way to read a folder in a browser is `showDirectoryPicker()`. In Chrome and Edge it returned a folder with files missing: every `.dll` was gone. No error, no warning, no count of skipped files.

For a tool whose job is to tell you which files differ, that is the worst kind of bug. The result looks complete.

## Why

It's on purpose. While listing a folder, Chromium checks each name with a function called [`IsSafePathComponent`](https://github.com/chromium/chromium/blob/main/content/browser/file_system_access/file_system_access_manager_impl.cc) and leaves out the ones that fail. Among others, these fail:

- `.lnk`, `.scf` and `.url` files, which have been used in attacks on Windows
- every type that Chrome's [download protection list](https://github.com/chromium/chromium/blob/main/components/safe_browsing/content/resources/download_file_types/download_file_types.asciipb) marks as dangerous on that system. On Windows that includes `.dll`

`.exe` is not on the blocked side, so programs do show up while their DLLs are missing. That makes the gap even easier to overlook.

Being careful here makes sense: a website that can swap a DLL can take over the program that loads it. It's only the silence that hurts.

Asking for such a file by name does give an error, a `TypeError` that says the name is not allowed. `Program Files` can't be picked at all.

## What still works

| Way in | DLLs visible? | Can write? |
| --- | --- | --- |
| `showDirectoryPicker()` | No | Yes, except blocked types |
| `<input type="file" webkitdirectory>` | Yes | No |
| Dragging the folder onto the page | Yes | No |

So FarkAl reads with the last two. To write, it makes a ZIP with a small script inside. The script checks every file, backs up the old ones and puts them back if something goes wrong. If an update has no blocked files, the direct way is offered too.

Two details that cost time:

- When reading a dropped folder, `readEntries()` returns at most 100 items per call. You have to call it until it returns an empty list.
- The blocked list can change between browser versions. FarkAl doesn't trust its own copy and tests every name against the real folder before writing anything.

Firefox and Safari have not been tested.
