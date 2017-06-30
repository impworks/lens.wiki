LENS supports several keywords that apply to types, similar to C#:

## Default

The `default` keyword followed by a type return the default value for this type. It is `null` for reference types, zeroed memory for structures, etc:

```fsharp
let zero = default int // 0
let zilch = default Point // (0; 0)
let nada = default string // null
```

## Typeof

The `typeof` keyword returns an instance of `Type`:

```fsharp
(typeof int).FullName // "System.Int32"
```