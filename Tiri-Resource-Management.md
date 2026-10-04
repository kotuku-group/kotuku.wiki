Tiri provides two complementary mechanisms for deterministic cleanup: **to-be-closed variables** (`<close>`) and the **`defer` statement**.  Both run their cleanup code when the enclosing scope exits, whether by normal completion, `return`, `break`, `continue` or an exception.  This guide explains when to use each, and demonstrates common patterns with practical examples.

Tiri has no `finally` block.  `<close>` and `defer` fill that role, and they place the cleanup next to the code that acquired the resource.

## Table of Contents

<!-- toc -->

- [Choosing Between close and defer](#choosing-between-close-and-defer)
- [To-Be-Closed Variables](#to-be-closed-variables)
- [The Defer Statement](#the-defer-statement)
- [Combining close and defer](#combining-close-and-defer)
- [Scope and Control Flow](#scope-and-control-flow)
- [Exceptions and Cleanup](#exceptions-and-cleanup)
- [Common Patterns](#common-patterns)
- [Pitfalls](#pitfalls)
- [Best Practices](#best-practices)

<!-- /toc -->

## Choosing Between close and defer

The following example shows the same task written each way:

```lua
-- <close>: the file is bound to the scope and destroyed when the scope exits
function readHeader(Path)
   file <close> = obj<File> { path=Path, flags=FL_READ }
   buffer = array<byte, 16>
   check file.acRead(buffer)
   return buffer
end

-- defer: the cleanup is written out as a block of code
function readHeader(Path)
   file = obj<File> { path=Path, flags=FL_READ }
   defer
      file.free()
   end
   buffer = array<byte, 16>
   check file.acRead(buffer)
   return buffer
end
```

Both versions destroy the file on every exit path, including when `check` raises an exception.  The `<close>` version is shorter, and it cannot become separated from the resource it releases.

|   | `<close>` | `defer` |
| --- | --- | --- |
| **Attached to** | A value held in a local variable | A block of code |
| **Cleanup action** | The value's `__close` metamethod | Any code you write |
| **Receives the error** | Yes, as an argument | No |
| **Captures values** | The variable's value at scope exit | Upvalues at exit, or snapshotted arguments |
| **Order within a scope** | Runs first, last declared first | Runs second, last registered first |

**Use `<close>` when:**

- The value already knows how to release itself.  Kōtuku objects (`File`, `HTTP`, `NetSocket` and so on) and `io` file handles define `__close` natively.
- The resource's lifetime matches a lexical scope, such as a file that is opened, used and finished with in one function.
- The cleanup must know whether the scope is exiting because of an error.

**Use `defer` when:**

- The cleanup is an action rather than the release of a single value, such as restoring state, logging, committing or rolling back.
- The cleanup depends on several values, or on a flag that the body updates.
- A value must be captured at registration time and preserved, regardless of later changes.

## To-Be-Closed Variables

### Basic Syntax

Add the `<close>` attribute to a variable declaration.  When the variable's scope exits, the runtime calls the `__close` metamethod of the value it holds:

```lua
function processFile(Path)
   file <close> = obj<File> { path=Path, flags=FL_READ }
   content = array<byte, file.size>
   check file.acRead(content)
   print('Processing: ' .. content.getString())
end -- file is destroyed here
```

The `local` keyword is optional, because `<close>` always declares a local variable.  `file <close> = ...` and `local file <close> = ...` are equivalent.  A type annotation can follow the attribute, as in `file <close>:obj = ...`.

### Kōtuku Objects

Binding a Kōtuku object to a `<close>` variable destroys the object when the scope exits, with the same effect as calling `free()`:

```lua
function runCommand(Program, Argument)
   task <close> = obj.new('task', { location=Program, flags=TSF_WAIT, timeout=60 })
   check task.mtAddArgument(Argument)
   check task.acActivate()
   return task.returnCode
end -- the Task object is destroyed here
```

Termination is unconditional.  The object is destroyed even if other variables still refer to it, and those references become stale (`exists()` returns `false`).  It applies equally to wrappers obtained from `obj.find()`, so only use `<close>` on objects your code owns.

Termination is also idempotent.  Calling `free()` before the scope exits is safe, and the close performs no further action.

### File Handles from the io Library

Handles returned by `io.open()` also define `__close`, which closes the handle:

```lua
function countLines(Path)
   fh <close> = io.open(Path, 'r')
   total = 0
   for line in fh.lines() do
      total++
   end
   return total
end -- fh.close() happens here
```

### Custom Close Handlers

Any table can participate by supplying a `__close` metamethod.  This is how to give `<close>` behaviour to a resource that has no native handler, such as a lock:

```lua
guard_mt = {
   __close = function(Error)
      &lock.release()
   end
}

function updateShared(Value)
   guard <close> = setmetatable({ lock=acquireLock('shared') }, guard_mt)
   writeShared(Value)
end -- the lock is released here, even if writeShared() raises an exception
```

Inside the handler, the value being closed is the current context, so its fields are reached with `&name`.  To act on a different table, capture it as an upvalue.

### Error-Aware Cleanup

The handler's `Error` argument is `nil` on a normal exit.  When the scope is being unwound by an exception, `Error` holds the error that is propagating.  The handler can therefore decide what to do according to how the scope ended:

```lua
function newTempOutput(Path)
   return setmetatable({ path=Path, file=obj<File> { path=Path, flags=FL_WRITE|FL_NEW } }, {
      __close = function(Error)
         if Error then -- Discard partial output on failure
            &file.mtDelete()
            print('Discarded ' .. &path .. ': ' .. tostring(Error))
         end
         &file.free()
      end
   })
end

function exportRecords(Path, Records)
   out <close> = newTempOutput(Path)
   for _, entry in Records do
      out.file.acWrite(serialise(entry))
   end
end
```

A `defer` block cannot do this, because it receives no indication of why the scope is exiting.

### Values Without a Close Handler

A `<close>` variable can hold a value that has no `__close` metamethod, and the variable is then ignored at scope exit.  This includes `nil`, `false`, numbers, strings and plain tables.  It is therefore safe to bind the result of an acquisition that might not produce a resource:

```lua
cache <close> = useCache ? obj.new('file', { path=cachePath, flags=FL_READ }) : nil
```

## The Defer Statement

### Defer Syntax

A `defer` block schedules code to run when the current scope exits:

```lua
function runTask(Name)
   print('Starting ' .. Name)

   defer
      print('Finished ' .. Name)
   end

   performTask(Name)
end
-- Output:
-- Starting [Name]
-- Finished [Name]
```

The deferred block runs after the scope body completes but before control returns to the caller.  `defer` can be used in any scope, including the top level of a script, where it runs when the script finishes.

### Execution Order

Multiple `defer` blocks in the same scope run in **LIFO order** (last in, first out):

```lua
function demonstrateLifo()
   defer
      print('First defer registered')
   end

   defer
      print('Second defer registered')
   end

   defer
      print('Third defer registered')
   end

   print('Function body')
end
-- Output:
-- Function body
-- Third defer registered
-- Second defer registered
-- First defer registered
```

The LIFO order matches the natural order for releasing resources: the last thing set up is the first thing torn down.

### Upvalue Capture vs Argument Snapshot

#### Upvalue Capture (No Arguments)

A `defer` block without arguments reads variables from the enclosing scope as **upvalues**.  It sees each variable's value at the time the block **runs**:

```lua
function demonstrateUpvalues()
   status = 'initial'

   defer
      print('Status: ' .. status)
   end

   status = 'modified'
   status = 'final'
end
-- Output: Status: final
```

#### Argument Snapshot (With Arguments)

Declare parameters after `defer` and pass arguments after `end`.  The argument expressions are evaluated, and their values **snapshotted**, at the time the `defer` statement is reached:

```lua
function demonstrateSnapshot()
   status = 'initial'

   defer(Saved)
      print('Status: ' .. Saved)
   end(status)

   status = 'modified'
   status = 'final'
end
-- Output: Status: initial
```

Multiple arguments are captured independently, and a parameterised block can still read other variables as upvalues:

```lua
function trackOperation(Id)
   start_time = mSys.PreciseTime()
   outcome = 'failed'

   defer(OpId, Start)
      -- OpId and Start are frozen; outcome is read at exit
      print(f'{OpId} {outcome} after {(mSys.PreciseTime() - Start) / 1000} ms')
   end(Id, start_time)

   doWork(Id)
   outcome = 'succeeded'
end
```

#### When to Use Each

**Use upvalue capture when** the cleanup needs the latest state, such as a flag that the body updates, or when the variable holds a reference that does not change.

**Use argument snapshot when** the cleanup needs the original value, such as for logging, metrics or restoring a previous state, and the variable might be reassigned before the scope exits.

## Combining close and defer

`<close>` and `defer` can be mixed freely in the same scope.  When the scope exits, all `<close>` handlers run first in LIFO order, followed by all `defer` blocks in LIFO order.  This order applies regardless of the order in which they appear in the source:

```lua
function tracked(Name)
   return setmetatable({ name=Name }, { __close = function() print('close ' .. &name) end })
end

do
   a <close> = tracked('a')
   defer
      print('defer')
   end
   b <close> = tracked('b')
end
-- Output:
-- close b
-- close a
-- defer
```

A typical combination uses `<close>` to own the resources and `defer` for the surrounding actions:

```lua
function backupConfig(SourcePath, DestPath)
   print('Backup started')
   defer
      print('Backup finished')
   end

   source <close> = obj<File> { path=SourcePath, flags=FL_READ }
   dest <close> = obj<File> { path=DestPath, flags=FL_WRITE|FL_NEW }

   content = array<byte, source.size>
   check source.acRead(content)
   check dest.acWrite(content)
end
-- On exit: dest is closed, then source, then 'Backup finished' is printed
```

## Scope and Control Flow

Each lexical scope (function bodies, `do ... end`, `if` branches and loop bodies) keeps its own list of cleanups.  Cleanup runs when **that scope** exits, not when the function returns.

### Early Return

```lua
function writeIfValid(Data)
   file <close> = obj<File> { path='temp:output.txt', flags=FL_WRITE|FL_NEW }

   if not Data then
      print('Invalid data')
      return false -- file is closed before returning
   end

   check file.acWrite(Data)
   return true
end
```

Return values are evaluated before cleanup runs, so a `defer` block that modifies a variable does not change the value being returned:

```lua
function preserved()
   value = 'original'
   defer
      value = 'mutated'
   end
   return value
end
print(preserved()) -- Output: original
```

### Loops: break and continue

A loop body is a scope, so its cleanup runs at the end of **every iteration**, as well as on `break` and `continue`:

```lua
function processAll(Paths)
   for _, path in Paths do
      file <close> = obj<File> { path=path, flags=FL_READ }

      if file.size is 0 then
         continue -- file is closed before the next iteration
      end

      if not processFile(file) then
         print('Stopping at ' .. path)
         break -- file is closed before leaving the loop
      end
   end -- otherwise file is closed here, once per iteration
end
```

Only one file is open at any time.  Without the per-iteration scope, each file would stay open until the function returned.

### Nested Scopes

```lua
function demonstrateScopes()
   defer
      print('Outer defer')
   end

   do
      defer
         print('Inner defer')
      end

      print('Inner scope body')
   end -- inner defer executes here

   print('Outer scope body')
end -- outer defer executes here
-- Output:
-- Inner scope body
-- Inner defer
-- Outer scope body
-- Outer defer
```

Use a `do ... end` block to release a resource early, without waiting for the end of the function:

```lua
function convert(SourcePath)
   data = nil
   do
      src <close> = obj<File> { path=SourcePath, flags=FL_READ }
      data = array<byte, src.size>
      check src.acRead(data)
   end -- src is closed here

   transform(data) -- runs without holding the file open
end
```

## Exceptions and Cleanup

### Unwinding

When an exception is raised, every scope it crosses runs its cleanup before the `except` block runs.  Each scope runs its `<close>` handlers, then its `defer` blocks, starting with the innermost scope and working outwards:

```lua
function inner()
   defer print('inner defer') end
   res <close> = tracked('inner resource')
   raise 'failure'
end

function outer()
   defer print('outer defer') end
   inner()
end

try
   outer()
except e
   print('caught: ' .. e.message)
end
-- Output:
-- close inner resource
-- inner defer
-- outer defer
-- caught: failure
```

Use `<close>` and `defer` inside a `try` block in place of the `finally` clause found in other languages:

```lua
try
   file <close> = obj<File> { path=path, flags=FL_READ }
   parse(file)
except e
   print('Parse failed: ' .. e.message) -- file has already been closed
end
```

### Errors Raised During Cleanup

If a `__close` handler or `defer` block raises an exception, it **replaces** any exception that is already propagating.  The remaining cleanups still run, and the last exception raised is the one delivered to the handler:

```lua
function subject()
   defer print('still runs') end
   defer raise 'cleanup failure' end
   raise 'body failure'
end

try
   subject()
except e
   print(e.message) -- 'cleanup failure'; the original error is lost
end
```

If the original error must survive, guard any cleanup that can fail:

```lua
defer
   try
      riskyCleanup()
   except e
      print('Cleanup failed: ' .. e.message)
   end
end
```

`checkall` does not promote error codes inside a `defer` block.  Use an explicit `check` on any call in the block that should raise on failure.

## Common Patterns

### Temporary Files

A `<close>` variable owns the file object, and a `defer` block removes the file from disk:

```lua
function withTempFile(Callback):any
   temp_path = 'temp:work-' .. mSys.PreciseTime()

   defer(Path)
      mSys.DeleteFile(Path)
   end(temp_path)

   file <close> = obj<File> { path=temp_path, flags=FL_WRITE|FL_NEW }
   return Callback(file)
end -- the file object is freed first, then the file is deleted
```

Because `<close>` handlers run before `defer` blocks, the file object is closed before the file is deleted, even though the `defer` appears first.

### Transaction Rollback

Use an upvalue flag that the body sets on success:

```lua
function performTransaction(Operations)
   txn = db.beginTransaction()
   committed = false

   defer
      if not committed then
         print('Rolling back transaction')
         txn.rollback()
      end
   end

   for _, op in Operations do
      txn.execute(op)
   end

   txn.commit()
   committed = true
end
```

A `__close` handler that checks its `Error` argument is an alternative, and avoids the flag.  However, the flag also covers an early `return` that leaves the transaction incomplete, which a check on `Error` does not.

### Timing Measurements

```lua
function measureExecution(TaskName)
   defer(Name, Start)
      print(f'{Name} took {(mSys.PreciseTime() - Start) / 1000} ms')
   end(TaskName, mSys.PreciseTime())

   performLongOperation()
end
```

### State Restoration

Snapshot the old value when the `defer` is registered, then change the state:

```lua
function withModifiedState(Target, NewState)
   defer(OldState)
      Target.state = OldState
   end(Target.state)

   Target.state = NewState
   processObject(Target)
end
```

### Conditional Ownership

When an object is returned to the caller on success but must be destroyed on failure, do not use `<close>`, because the object would be destroyed on the success path as well.  Use `defer` with a flag:

```lua
function openValidated(Path)
   file = obj<File> { path=Path, flags=FL_READ }
   owned = false

   defer
      if not owned then file.free() end
   end

   validateHeader(file) -- raises on failure
   owned = true
   return file
end
```

## Pitfalls

### Returning a Closed Object

A `<close>` variable destroys its object at scope exit, even when the object is being returned:

```lua
function makeFile()
   file <close> = obj<File> { path='temp:out.txt', flags=FL_WRITE|FL_NEW }
   return file
end

result = makeFile()
print(result.exists()) -- false: the object was destroyed on return
```

Only use `<close>` for resources whose lifetime ends with the scope.  See [Conditional Ownership](#conditional-ownership) for an alternative.

### Reassigning a close Variable

The handler that runs at scope exit belongs to the value the variable holds **at that time**.  A value that is replaced earlier is not closed:

```lua
do
   file <close> = obj<File> { path='a.txt', flags=FL_READ }
   file = obj<File> { path='b.txt', flags=FL_READ } -- a.txt is no longer closed by this scope
end -- only b.txt is closed here
```

Declare a separate `<close>` variable for each resource.

### Objects in Arrays

Closing an `array<obj>` releases the array's storage only.  The objects it contains are references, and they are not destroyed.  Bind each object to its own `<close>` variable, or free the elements in a `defer` block.

### `with` Is Not Cleanup

`with object do ... end` locks an object for faster, thread-safe field access.  It never frees the object, so it is not a substitute for `<close>`.

## Best Practices

### 1. Prefer close for Objects That Own a Resource

```lua
-- Good: ownership is declared with the variable
file <close> = obj<File> { path='data.txt', flags=FL_READ }

-- Acceptable, but longer and the cleanup can drift away from the acquisition
file = obj<File> { path='data.txt', flags=FL_READ }
defer
   file.free()
end
```

### 2. Place defer Immediately After Acquisition

If a `defer` releases a resource, register it immediately after the acquisition.  Any exception raised between the two would otherwise leak the resource:

```lua
-- Good
lock = acquireLock('shared')
defer
   lock.release()
end

-- Bad: if prepare() raises, the lock is never released
lock = acquireLock('shared')
prepare()
defer
   lock.release()
end
```

### 3. Snapshot Values That Might Change

```lua
-- Good: the original id is preserved
id = generateId()
defer(SavedId)
   logCompletion(SavedId)
end(id)
id = generateNewId()

-- Bad: logs the new id, not the original
id = generateId()
defer
   logCompletion(id)
end
id = generateNewId()
```

### 4. Keep Cleanup Simple and Safe

Cleanup code runs on error paths, where program state may be only partially set up.  Keep it short, avoid work that can fail, and wrap anything that can fail in `try` so that the original error is not replaced.

### 5. Do Not Rely on Garbage Collection for Scarce Resources

Kōtuku objects are destroyed when they are garbage collected, but the time at which that happens is unpredictable.  File handles, sockets, locks and device handles must be released deterministically with `<close>`, `defer` or an explicit `free()`.

## Summary

- **`<close>`** binds cleanup to a value.  It suits Kōtuku objects, `io` handles and any table with a `__close` metamethod, and the handler can see the error that is propagating.
- **`defer`** binds cleanup to a block of code.  It suits arbitrary actions, flags and snapshotted values.
- Both run on normal exit, `return`, `break`, `continue` and exceptions.
- Within a scope, `<close>` handlers run first, then `defer` blocks, each group in LIFO order.
- An exception raised during cleanup replaces the exception that was propagating.

---

**See Also:**

- [Tiri Reference Manual](Tiri-Reference-Manual.md) - Complete Tiri language reference
- [IO API](Tiri-IO-API.md) - File handles that support `<close>`
