# Fluid Defer Syntax Patterns

The `defer` statement in Fluid provides Go-style deferred execution, allowing you to schedule cleanup code that runs automatically when a scope exits. This tutorial explains defer patterns with practical examples.

## Table of Contents

- [Basic Defer Syntax](#basic-defer-syntax)
- [Understanding Execution Order](#understanding-execution-order)
- [Upvalue Capture vs Argument Snapshot](#upvalue-capture-vs-argument-snapshot)
- [Resource Cleanup Patterns](#resource-cleanup-patterns)
- [Defer with Multiple Arguments](#defer-with-multiple-arguments)
- [Scope and Control Flow](#scope-and-control-flow)
- [Common Patterns and Idioms](#common-patterns-and-idioms)
- [Best Practices](#best-practices)
- [Limitations](#limitations)

## Basic Defer Syntax

The simplest defer schedules a function to execute when the current scope exits:

```lua
function processFile()
   local file = obj.new('file', { path='data.txt' })

   defer
      print('Closing file')
      file.acFree()
   end

   -- Work with file
   local content = file.acRead()
   print('Processing: ' .. content)
end
-- Output:
-- Processing: [file content]
-- Closing file
```

The deferred function executes **after** the normal function body completes but **before** control returns to the caller.

## Understanding Execution Order

When multiple `defer` statements exist in the same scope, they execute in **LIFO order** (Last In, First Out) - the last defer registered executes first:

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

This LIFO ordering matches the natural resource acquisition pattern - resources acquired last should be released first:

```lua
function acquireResources()
   local db = connectDatabase()
   defer
      db:disconnect()
   end

   local file = openFile('log.txt')
   defer
      file:close()
   end

   local lock = acquireLock()
   defer
      lock:release()
   end

   -- Work with resources
end
-- Cleanup order: lock released, file closed, database disconnected
```

## Upvalue Capture vs Argument Snapshot

Understanding the difference between upvalue capture and argument snapshot is crucial for correct defer usage.

### Upvalue Capture (No Arguments)

When defer has no arguments, it captures variables as **upvalues** - the deferred function sees the **current value** at execution time:

```lua
function demonstrateUpvalues()
   local status = 'initial'

   defer
      print('Status: ' .. status)  -- Captures 'status' as upvalue
   end

   status = 'modified'
   status = 'final'
end
-- Output: Status: final
```

The defer sees `status` at the time it executes, which is `'final'`.

### Argument Snapshot (With Arguments)

When defer receives arguments via `end(...)`, those values are **snapshotted** at registration time:

```lua
function demonstrateSnapshot()
   local status = 'initial'

   defer(s)
      print('Status: ' .. s)  -- 's' is snapshotted
   end(status)

   status = 'modified'
   status = 'final'
end
-- Output: Status: initial
```

The argument `s` receives the value of `status` **at the time defer was registered**, which is `'initial'`.

### When to Use Each

**Use upvalue capture when:**
- You want the cleanup to see the **latest state**
- The variable won't change unexpectedly
- You're calling methods on objects (the object reference doesn't change)

```lua
function simpleFileCleanup()
   local file = obj.new('file', { path='data.txt' })

   defer
      file.acFree()  -- Object reference won't change
   end

   -- ... use file ...
end
```

**Use argument snapshot when:**
- You need to capture **original values** for logging, metrics, or rollback
- Variables might be reassigned during function execution
- You're passing primitive values that could change

```lua
function trackOperationDuration()
   local startTime = os.time()
   local operationId = generateId()

   defer(opId, start)
      local duration = os.time() - start
      print('Operation ' .. opId .. ' took ' .. duration .. ' seconds')
   end(operationId, startTime)

   -- operationId and startTime might be reused for nested operations
   -- but defer will log the original values
end
```

## Resource Cleanup Patterns

### File Handling

```lua
function processTextFile(filename)
   local file = obj.new('file', { path=filename })

   defer
      print('Closing: ' .. filename)
      file.acFree()
   end

   local content = file.acRead()
   -- Process content
   return content
end
```

### Multiple Resources with Dependencies

When resources have dependencies, use multiple defers. They execute in reverse order, ensuring proper cleanup:

```lua
function transferData(sourcePath, destPath)
   -- Open source file
   local source = obj.new('file', { path=sourcePath, flags='READ' })
   defer(path)
      print('Closing source: ' .. path)
      source.acFree()
   end(sourcePath)

   -- Open destination file
   local dest = obj.new('file', { path=destPath, flags='WRITE|NEW' })
   defer(path)
      print('Closing destination: ' .. path)
      dest.acFree()
   end(destPath)

   -- Transfer data
   local content = source.acRead()
   dest.acWrite(content)
end
-- Output:
-- Closing destination: [destPath]
-- Closing source: [sourcePath]
```

### Conditional Cleanup

You can use upvalues to conditionally execute cleanup:

```lua
function conditionalCleanup(filename, deleteOnError)
   local file = obj.new('file', { path=filename, flags='WRITE|NEW' })
   local shouldDelete = deleteOnError

   defer
      file.acFree()
      if shouldDelete then
         obj.delete(filename)
         print('Deleted temporary file: ' .. filename)
      end
   end

   -- If an error occurs, shouldDelete remains true
   -- On success, set it to false
   file.acWrite('data')
   shouldDelete = false
end
```

## Defer with Multiple Arguments

Defer can capture multiple arguments for complex cleanup scenarios:

```lua
function advancedCleanup()
   local resource = acquireResource('alpha')
   local token = 'session-123'
   local timestamp = os.time()

   defer(res, tkn, ts)
      print('Cleanup started at: ' .. ts)
      print('Token: ' .. tkn)
      res:release()
   end(resource, token, timestamp)

   -- Even if these change, defer uses original values
   resource = acquireResource('beta')
   token = 'session-456'
   timestamp = os.time()
end
```

### Passing Functions as Arguments

You can pass cleanup functions as arguments for flexible resource management:

```lua
function withCustomCleanup(resource, cleanupHandler)
   defer(handler, res)
      print('Running custom cleanup')
      handler(res)
   end(cleanupHandler, resource)

   -- Work with resource
end

-- Usage
withCustomCleanup(myResource, function(r)
   r:close()
   print('Custom cleanup complete')
end)
```

## Scope and Control Flow

Defers execute when leaving a scope via any path: normal completion, `return`, `break`, or `continue`.

### Early Return

```lua
function validateAndProcess(data)
   local file = obj.new('file', { path='output.txt' })

   defer
      print('Cleanup in defer')
      file.acFree()
   end

   if not data then
      print('Invalid data')
      return nil  -- Defer still executes before return
   end

   file.acWrite(data)
   return true
end
-- Output (on invalid data):
-- Invalid data
-- Cleanup in defer
```

### Break in Loops

Defers in loop scope execute when breaking:

```lua
function processUntilError(items)
   for i, item in ipairs(items) do
      local temp = createTemporary(item)

      defer
         print('Cleaning iteration ' .. i)
         temp:delete()
      end

      if not processItem(item) then
         print('Error at item ' .. i)
         break  -- Defer executes before breaking
      end
   end
end
```

### Continue in Loops

Defers also execute on `continue`:

```lua
function processFiltered(items)
   for i, item in ipairs(items) do
      local resource = acquire(item)

      defer
         print('Releasing resource ' .. i)
         resource:release()
      end

      if not shouldProcess(item) then
         continue  -- Defer executes before continuing
      end

      process(item)
   end
end
```

### Nested Scopes

Defers respect scope boundaries:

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
   end  -- Inner defer executes here

   print('Outer scope body')
end  -- Outer defer executes here
-- Output:
-- Inner scope body
-- Inner defer
-- Outer scope body
-- Outer defer
```

## Common Patterns and Idioms

### Transaction Rollback Pattern

```lua
function performTransaction(operations)
   local txn = db:beginTransaction()
   local committed = false

   defer
      if not committed then
         print('Rolling back transaction')
         txn:rollback()
      end
   end

   for _, op in ipairs(operations) do
      txn:execute(op)
   end

   txn:commit()
   committed = true
end
```

### Timing Measurements

```lua
function measureExecution(taskName)
   local startTime = os.time()

   defer(name, start)
      local duration = os.time() - start
      print(name .. ' took ' .. duration .. ' seconds')
   end(taskName, startTime)

   -- Perform task
   performLongOperation()
end
```

### Lock Acquisition Pattern

```lua
function withLock(lockName, fn)
   local lock = acquireLock(lockName)

   defer
      print('Releasing lock: ' .. lockName)
      lock:release()
   end

   return fn()
end

-- Usage
withLock('resource-lock', function()
   -- Critical section
   modifySharedResource()
end)
```

### Temporary File Pattern

```lua
function withTempFile(fn)
   local tempPath = '/tmp/work-' .. os.time()
   local file = obj.new('file', { path=tempPath, flags='WRITE|NEW' })

   defer(path)
      file.acFree()
      obj.delete(path)
      print('Deleted temp file: ' .. path)
   end(tempPath)

   return fn(file)
end
```

### State Restoration Pattern

```lua
function withModifiedState(object, newState)
   local previousState = object.state
   object.state = newState

   defer(obj, oldState)
      print('Restoring state to: ' .. oldState)
      obj.state = oldState
   end(object, previousState)

   -- Work with modified state
   processObject(object)
end
```

## Best Practices

### 1. Place Defers Immediately After Resource Acquisition

```lua
-- Good: defer right after acquisition
function good()
   local file = obj.new('file', { path='data.txt' })
   defer
      file.acFree()
   end

   -- ... use file ...
end

-- Bad: defer far from acquisition
function bad()
   local file = obj.new('file', { path='data.txt' })

   -- Many lines of code
   doSomething()
   doSomethingElse()

   defer
      file.acFree()  -- Easy to forget or misplace
   end
end
```

### 2. Use Argument Snapshot for Values That Might Change

```lua
-- Good: snapshot values that might change
function good()
   local id = generateId()

   defer(capturedId)
      logCompletion(capturedId)
   end(id)

   id = generateNewId()  -- Original id is preserved in defer
end

-- Bad: upvalue might have wrong value
function bad()
   local id = generateId()

   defer
      logCompletion(id)  -- Will use modified id
   end

   id = generateNewId()
end
```

### 3. Keep Deferred Functions Simple

```lua
-- Good: simple, focused cleanup
defer
   resource:close()
end

-- Bad: complex logic in defer
defer
   if resource.type is 'file' then
      resource:close()
   elseif resource.type is 'socket' then
      resource:disconnect()
   else
      -- Complex cleanup logic
   end
end
```

### 4. Document Defer Intent

```lua
function processWithLogging(data)
   local startTime = os.time()

   -- Log completion time when function exits
   defer(start)
      local elapsed = os.time() - start
      print('Processing completed in ' .. elapsed .. 's')
   end(startTime)

   -- Process data
   return transform(data)
end
```

## Limitations

### Error Path Handling

Defers do **not** currently execute during error unwinding (stack unwinding from exceptions):

```lua
function limitationExample()
   defer
      print('This will NOT execute if error() is called')
   end

   error('Something went wrong')
end
```

For error-safe cleanup, use `pcall`:

```lua
function errorSafeCleanup()
   local resource = acquire()

   local ok, result = pcall(function()
      defer
         resource:release()
      end

      -- Work that might error
      riskyOperation()
   end)

   if not ok then
      -- Handle error
      print('Error: ' .. result)
   end
end
```

### Defer Errors Propagate

Errors in deferred functions propagate normally:

```lua
function deferError()
   defer
      error('Defer failed')
   end

   print('Body')
end
-- Output:
-- Body
-- [Error: Defer failed]
```

To prevent defer errors from aborting execution, use `pcall` inside the defer:

```lua
function safeDeferError()
   defer
      pcall(function()
         riskyCleanup()
      end)
   end

   print('Body')
end
```

### No Defer Outside Function Scope

Defer must be used within a function or method:

```lua
-- Invalid: defer at module level
defer
   print('cleanup')
end

-- Valid: defer inside function
function valid()
   defer
      print('cleanup')
   end
end
```

## Summary

The `defer` statement provides:

- **Automatic cleanup**: Resources are released when scope exits
- **LIFO ordering**: Last defer registered executes first
- **Guaranteed execution**: Runs on normal exit, return, break, and continue
- **Flexible capture**: Choose between upvalue capture or argument snapshot

Use defer to write cleaner, safer code with deterministic resource management.

---

**See Also:**
- [Fluid Reference Manual](Fluid-Reference-Manual.md) - Complete Fluid language reference
- [Fluid Common API](Fluid-Common-API.md) - File and resource handling utilities
