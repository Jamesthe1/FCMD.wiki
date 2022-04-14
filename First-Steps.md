# The design
The program is designed with a functional solution in mind: use functions to show information, not pointers nor references. As such, FCMD provides two things:
- [FuncCommands](API#FuncCommands)
- [inputLoop](API#inputLoop)

The `inputLoop` function does what's written: it will continuously receive input. It provides two built-in commands: `help` and `exit`.
- `help` - Displays all commands with their descriptions
- `exit` - Stops the loop, and the program continues past the point `inputLoop` was added

# Your first program
Here's a very basic implementation of FCMD.

`Example.fs`:
```fsharp
open FCMD.Command

let printArgs args =
    failOnNoArgs args // Throws an exception, FCMD will catch it
    String.Join (", ", args)
    |> printfn "%s"

[<EntryPoint>]
let main args =
    if args.Length < 1 then
        printfn "Not enough arguments: Example.exe <name>"
        1
    else
        let getPrefix () = $"{args.[0]}: "
        let getCommands () = Map<string,FuncDef> [ "test", { Function = printArgs
                                                             Description = "First test, requires arguments" }
                                                   "test2", { Function = fun _ -> printfn "This is a test."
                                                              Description = "Second test" }
                                                 ]
        inputLoop getPrefix getCommand
        0
```
The terminal:
```
Example.exe
Not enough arguments: Example.exe <name>
Example.exe Me
Me: test 1 2 "3 456"
1, 2, 3 456
Me: test2
This is a test.
Me: exit
```
Note that the command `help` will also work here, since you defined the description with a [FuncDef](API#FuncDef). FCMD also automatically handles quotes, meaning spaces are safe in them.