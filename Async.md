Functions returning `Task` or `Task<T>` can use `await` inside their bodies:

```fsharp
fun delay:Task (time:int) ->
    println "before"
    await Task::Delay time
    println "after"
```

It's also possible to use `await` in the script's top level.