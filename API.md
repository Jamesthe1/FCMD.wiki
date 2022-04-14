# External
## `FuncDef`
A function paired with a description.
- Record
- `Function: string[] -> unit`
- `Description: string`
- `static member empty`
## `FuncCommands`
A map of functions and descriptions connected to commands.
- Alias of `Map<string, FuncDef>`
## `failOnNoArg`
Fails when the argument list is empty.
- Function
- `aList: string[]`
- return type `unit`
- Throws a System.Exception if `aList.Length = 0`
## `inputLoop`
Starts a terminal session.
- Function
- `getPrefix: unit -> string`
- `getCommands: unit -> FuncCommands`
- return type: `unit`

# Internal
## `splitInput`
Split input by space, groups those in quotes.
- Function
- `input: string`
- return type: `string[]`

## `matchWithKeyword`
Searches for a command in the supplied list and executes it. Responsible for catching exceptions thrown by commands.
- Function
- `input: string`
- `commands: FuncCommands`
- return type: `unit`

## `listCommands`
Lists the name and description of the given commands.
- Function
- `commands: FuncCommands`
- return type `unit`

## `mergeMaps`
Merges two FuncCommands together.
- `arg0: FuncCommands`
- `arg1: FuncCommands`
- return type `FuncCommands`