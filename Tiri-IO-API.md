The I/O interface provides helper functions for file management and user interactivity.  The majority of the functionality is built-in, but UI extensions and file searching are optional, requiring use of the `import` keyword to load them first.

It should also be noted that while the io interfaces are largely backwards compatible with their Lua counterparts, a key difference is that filesystem failures will throw exceptions to make it easier to capture errors.

All file paths in Tiri use the virtual volume system.  Paths take the form `volume:folder/file`, for example `temp:output.txt` or `config:settings.tiri`.  The volume prefix is resolved at runtime to a platform-native location.

The io interface is designed to provide basic filesystem services only.  For more advanced filesystem functionality -- folder enumeration, file watching, date stamps, permissions, symbolic links, copying, moving and deletion -- the [Core module](https://kotuku.dev/modules/core.html) and [File class](https://kotuku.dev/modules/classes/file.html) provide extensive features that are cross-platform compatible.  File objects are created with `obj<File> { Options }`; refer to [Kōtuku Objects](Kotuku-Objects) for general object creation patterns.

The virtual volume system, including the standard volume table, volume chaining, fallback paths and the `mSys.ResolvePath()` and `mSys.AnalysePath()` functions, is documented in the [Core module](https://kotuku.dev/modules/core.html) reference.

# Built-In Functions

### io.open()

`file = io.open(Path, [Mode])`

Opens the file at `Path`, requesting access permissions specified by `Mode`.  If `Mode` is not set, the file is opened in read-only mode.  If an error occurs, an exception is thrown with a descriptive error message.  The returned handle closes itself when bound to a to-be-closed variable, as described in [Automatic File Closure](#automatic-file-closure).

```lua
file = io.open('temp:myfile.txt', 'w')
file.write('Hello, world!\n')
file.close()
```

Available options for `Mode` are as follows:

|Option|Description|
|:-|:-|
|r|Read only.|
|w|Write only.  Creates a new file, overwriting any existing file at the path.|
|a|Write only.  Appends to an existing file, creating it if it does not exist.  The write position starts at the end of the file.|
|+|Read and write.  Opens an existing file without truncating it.|

Mode characters combine.  Reading from a handle that was not opened with `r` or `+` returns `nil`, so use `'w+'` to
create a new file with read and write access, and `'a+'` to append with read access.

### io.close()

`io.close([File])`

Closes the given file handle.  If no `File` is provided, the default output file is closed.  Returns `true` on success.

```lua
file = io.open('temp:myfile.txt', 'r')
io.close(file)
```

### io.read()

`data1, data2, ... = io.read([Format, ...])`

Reads from the default input file according to the given format strings.  If no format is provided, a single line is
read.  The default input file is initially `stdin` but can be changed with `io.input()`.

See `file.read()` for a full description of format strings.

```lua
line = io.read()            -- Read one line
num  = io.read('*n')        -- Read a number
all  = io.read('*a')        -- Read entire file
```

### io.write()

`io.write(Data, ...)`

Writes each argument to the default output file.  The default output file is initially `stdout` but can be changed
with `io.output()`.  Arguments must be strings or numbers.  Throws an exception if a write error occurs.

```lua
io.write('Hello, ')
io.write('world!\n')
```

### io.flush()

`io.flush()`

Flushes the default output file, ensuring that any buffered data is written to disk.

### io.input()

`file = io.input([Source])`

When called with no arguments, returns the current default input file handle.  When called with a string, opens the
named file in read mode and sets it as the default input.  When called with a file handle, sets that handle as the
default input.

The default input is initially `stdin`.

```lua
io.input('temp:data.txt')       -- Set default input to a file
line = io.read()                -- Read a line from that file
original = io.input()           -- Retrieve the current default input
```

### io.output()

`file = io.output([Source])`

When called with no arguments, returns the current default output file handle.  When called with a string, opens the
named file in write mode and sets it as the default output.  When called with a file handle, sets that handle as the
default output.

The default output is initially `stdout`.

```lua
io.output('temp:results.txt')   -- Set default output to a file
io.write('Result: 42\n')        -- Write to that file
```

### io.lines()

`iterator = io.lines([Source])`

Returns an iterator function that reads lines from a file.  When called with a filename, opens the file and closes
it automatically when iteration completes or the iterator is garbage collected.  When called with a file handle, iterates
lines without closing the handle.  When called with no arguments, iterates lines from the default input.

```lua
for line in io.lines('temp:data.txt') do
   print(line)
end
```

### io.type()

`result = io.type(Value)`

Tests whether `Value` is a valid file handle.  Returns `"file"` if `Value` is an open file handle, `"closed file"` if
it is a closed file handle, or `nil` if it is not a file handle.

```lua
file = io.open('temp:test.txt', 'w')
print(io.type(file))    -- "file"
file.close()
print(io.type(file))    -- "closed file"
print(io.type('hello')) -- nil
```

### io.tempFile()

`file = io.tempFile()`

Creates a temporary in-memory buffer file opened for both reading and writing.  The buffer is backed by system memory,
allowing the OS to use swap space for large files.  The file is automatically freed when the handle is garbage collected
or explicitly closed.

```lua
tmp = io.tempFile()
tmp.write('temporary data')
tmp.seek('set', 0)
print(tmp.read('*a'))   -- "temporary data"
tmp.close()
```

### io.readAll()

`content = io.readAll(Path)`

Reads the entire contents of the file at `Path` and returns it as a string.  This is a convenience function that
opens the file, reads all data, and closes it in a single operation.  Throws an exception if the file cannot be
opened or read.  Returns an empty string if the file is empty.

```lua
content = io.readAll('config:settings.tiri')
```

### io.writeAll()

`io.writeAll(Path, Content)`

Writes `Content` to the file at `Path`, creating the file if it does not exist or overwriting it if it does.  Throws
an exception if the file cannot be created or written to.

```lua
io.writeAll('temp:output.txt', 'Hello, world!\n')
```

### io.isFolder()

`bool = io.isFolder(Path)`

Returns `true` if `Path` ends with a folder separator character (`/`, `\` or `:`), indicating that the path refers to
a directory rather than a file.  This is a string-based check and does not query the file system.

```lua
print(io.isFolder('system:users/'))   -- true
print(io.isFolder('temp:file.txt'))   -- false
```

### io.splitPath()

`dir, file = io.splitPath(Path)`

Splits `Path` into its directory and filename components.  The directory portion includes the trailing separator.
Returns `nil, nil` if `Path` is nil or empty.  Returns `nil, Path` if no separator is found.

```lua
dir, file = io.splitPath('system:users/readme.txt')
-- dir  = "system:users/"
-- file = "readme.txt"

dir, file = io.splitPath('readme.txt')
-- dir  = nil
-- file = "readme.txt"
```

### io.sanitisePath()

`cleaned = io.sanitisePath(Path)`

Removes repeated consecutive path separator characters (`/`, `\`, `:`) from `Path`.  Useful for cleaning up
paths constructed by concatenation.

```lua
print(io.sanitisePath('system://users///file.txt'))  -- "system:users/file.txt"
```

# File Handle Methods

File handles returned by `io.open()` and related functions support the following methods, called with dot syntax
(e.g. `file.read()`).  The receiver is supplied automatically only for an immediate, ungrouped dot call.  Operating
on a closed file handle throws an exception.

### file.read()

`data1, data2, ... = file.read([Format, ...])`

Reads from the file according to the given format strings.  Multiple formats can be provided and each returns a
separate value.  If no format is provided, a single line is read.

|Format|Description|
|:-|:-|
|*l|Read a single line, stripping the newline character.  This is the default.|
|*a|Read the entire remaining contents of the file.|
|*n|Read a line and convert it to a number.|
|_(number)_|Read the specified number of bytes.|

Returns `nil` for each format that fails to read data, for instance at the end of the file.

```lua
file = io.open('temp:data.txt', 'r')
line = file.read()          -- Read one line
file.seek('set', 0)
all  = file.read('*a')      -- Read entire file
file.close()
```

### file.write()

`file = file.write(Data, ...)`

Writes each argument to the file.  Arguments must be strings or numbers.  Returns the file handle to allow chained
calls.  Throws an exception if a write error occurs.

```lua
file = io.open('temp:output.txt', 'w')
file.write('Line 1\n').write('Line 2\n')
file.close()
```

### file.close()

`file.close()`

Closes the file handle and releases the underlying file object.  Returns `true` on success.

### file.flush()

`file.flush()`

Flushes any buffered output data to disk, ensuring all writes are committed.  Returns `true` on success.

### file.seek()

`position = file.seek([Whence, [Offset]])`

Sets the file position for reading and writing.  Returns the resulting absolute file position in bytes.

|Whence|Description|
|:-|:-|
|set|Position relative to the beginning of the file.|
|cur|Position relative to the current location.  This is the default.|
|end|Position relative to the end of the file.|

`Offset` defaults to `0`.

```lua
file = io.open('temp:data.txt', 'r')
file.seek('set', 10)     -- Move to byte 10
pos = file.seek('cur')   -- Get current position
file.seek('end', 0)      -- Move to end of file
file.close()
```

### file.lines()

`iterator = file.lines()`

Returns an iterator function that reads lines from the file.  The file handle is not closed when iteration completes,
unlike `io.lines()` with a filename argument.

```lua
file = io.open('temp:data.txt', 'r')
for line in file.lines() do
   print(line)
end
file.close()
```

# Automatic File Closure

File handles define the `__close` metamethod.  Binding a handle to a to-be-closed variable closes it when the
declaring scope exits, with the same effect as calling `file.close()`:

```lua
do
   file <close> = io.open('temp:data.txt', 'r')
   content = file.read('*a')
end
-- The handle is closed here.
```

Closure occurs on every scope exit path, including `return`, `break`, `continue`, and error unwinding.

Closure is idempotent.  Calling `file.close()` before the scope exits performs no further action when the scope
closes the handle, and raises no error.

# I/O Extensions

## File Search

The FileSearch interface simplifies the process of searching for files and folders within the file system.  Support is provided for both wildcard filters and content searching.

It can be loaded with the line:

```lua
import 'io/filesearch'
```

## Functions

### io.search()

`io.search(Path | {PathA, PathB, ...}, Options)`

Searches for files and folders starting from `Path`.  `Path` is a string referencing a folder or file, or an array
of path strings to search multiple locations.  `Options` is a table controlling the search behaviour.

This example searches for text files in the `documents:` folder that include the word `tennis`:

```lua
import 'io/filesearch'

io.search('documents:', {
   nameFilter    = regex.new('\\.txt$'),
   contentFilter = 'tennis',
   maxDepth      = 2,  -- Only search 2 levels deep
   matchFeedback = function(Path, FileName, File)
      print(Path, ' ', FileName)
   end
})
```

Valid options to use when defining the search table are as follows:

|Option|Type|Description|
|:-|:-|:-|
|nameFilter|string / regex|Include file/folder names that match this value.  A string performs an exact match.  A compiled regex object performs pattern matching.|
|excludeFilter|string / regex|Exclude file/folder names matching this exact string or compiled regex.  Excluded folders are still traversed; use `shouldDescend` to prune them.|
|contentFilter|string|Include files that contain this content.|
|caseSensitive|boolean|Controls how `nameFilter` and `excludeFilter` are applied.  When omitted or `false`, string comparisons ignore case and regex filters are internally compiled with `regex.ICASE`.  When `true`, strings are compared exactly and each regex uses its original flags.|
|matchFeedback|function|Called each time a matching file is discovered.  Synopsis: `function(Path, FileName, File)`.  Return `ERR_Terminate` to stop the search.|
|ignoreFeedback|function|Called each time a file fails to pass filter matches.  Synopsis: `function(Path, FileName, File)`.  Return `ERR_Terminate` to stop the search.|
|errorFeedback|function|Called when a path cannot be inspected or file content cannot be read.  Synopsis: `function(Path, Error)`.  `Error` is an ERR code or exception.  Return `ERR_Terminate` to stop the search.|
|strict|boolean|Raise file-system errors after calling `errorFeedback`, rather than continuing the search.|
|cancelCheck|function|Called periodically as `function(Matches)`, where `Matches` is the number of accepted results.  Return `true` or `ERR_Terminate` to stop the search.|
|cancelToken|table|A shared table whose `cancelled` field can be set to `true` to stop the search.|
|minSize|number|Exclude files smaller than this byte size.|
|maxSize|number|Exclude files larger than this byte size.|
|minDate|DateTime|Exclude files with a modification time earlier than this `DateTime` structure.|
|maxDate|DateTime|Exclude files with a modification time later than this `DateTime` structure.|
|scanLinks|boolean|Allow symbolically linked files to be opened for content matching.  Symbolically linked directories are not recursed.|
|matchFolders|boolean|Include matching folder names in search results.|
|ignoreFiles|boolean|Do not scan files.  Use in conjunction with `matchFolders` to search for directories only.|
|minDepth|number|Minimum depth at which entries can match.  `0` includes the current directory, `1` starts one level below it, and so on.|
|maxDepth|number|Maximum depth to recurse into subdirectories.  `0` searches the current directory only, `1` searches one level deep, and so on.  If omitted, recursion is unlimited.|
|maxResults|number|Stop after this many matching entries.  Values less than or equal to zero suppress all matches.|
|shouldDescend|function|Called as `function(Path, Folder)` before entering each subfolder.  Return `true` to recurse, `false` to prune that folder tree, or `ERR_Terminate` to stop the search.|

When searching files for content, apply a `nameFilter` or size limit so that only a controlled number of files are opened for reading.

All filters and callbacks apply consistently whether `Path` identifies a single file or a folder.  File-system errors
are ignored by default unless `errorFeedback` or `strict` is specified.  Folder paths are accepted with or without a
trailing path separator.

Symbolic links to directories are not followed, so as to avoid infinite recursion.

## File Manager

The File Manager API supports common file management needs such as mass file transfer and clipboard operations, and adds integrated UI support so that user interactions are managed in a consistent way across all Kōtuku applications.

For example, copying a large number of files will pop-up a progress dialog to keep the user informed of progress.  If an operation will overwrite an existing file, the user will be notified and given a choice of whether or not to continue.

It can be loaded with the line:

```lua
import 'io/filemgr'
```

## Functions

### io.ui.copy()

`error = io.ui.copy(Source, Dest, Move)`

Copy the `Source` path or paths (if provided as a list of strings) to the file or folder indicated by `Dest`.

`Move` is mandatory.  If `Move` is true then each file or folder copied from `Source` will be deleted when the copy
is successful.

Any errors that occur will be brought to the user's attention with a dialog box.  Exceptions will only be thrown if there a catastrophic failure during the copy process.  Otherwise, assume that the resulting `error` was handled and should only be used as an indicator of the final result.  If the user cancels the operation then `ERR_Cancelled` is returned.

### io.ui.paste()

`io.ui.paste(Dest)`

Paste files from the system clipboard to the destination path `Dest`.  Files marked for deletion by the clipboard
are moved instead of copied.  The function delegates the file transfer to `io.ui.copy()` and does not return its
status code.  The same behavioural rules for `io.ui.copy` otherwise apply.

### io.ui.delete()

`io.ui.delete(Paths)`

Delete the identified file or folder at `Paths`, which may be a string or list of strings.  A progress window is opened if the operation takes longer than expected to run.
