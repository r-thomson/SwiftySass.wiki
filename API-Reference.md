# compileSass(source:)

Compiles the given source String and returns the compiled output as a String.

```swift
func compileSass(source: String) throws -> String
```

# compileSass(fileURL:)

Compiles the file at the given URL and returns the compiled output as a String.

```swift
func compileSass(fileURL: URL) throws -> String
```

# SassCompilerError

``` swift
struct SassCompilerError: Error
```

## Properties

### `message`

Expanded error message

``` swift
let message: String
```

Example value:

``` 
Error: Undefined variable: "$notDefined".
        on line 2:9 of stdin
>>  color: $notDefined;

   --------^
```

### `description`

Textual description of the error

``` swift
let description: String
```

Example value:

``` 
Undefined variable: "$notDefined".
```

### `filename`

File where the error occurred

``` swift
let filename: String
```

### `line`

Line position of the error in `filename`

``` swift
let line: Int
```

### `column`

Column position of the error in `filename`

``` swift
let column: Int
```

# libSassVersion

The current version of the compiled LibSass library

```swift
var libSassVersion: String
```

# sassLanguageVersion

The current version of the Sass language

```swift
var sassLanguageVersion: String
```
