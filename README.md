A sample project that uses JSpecify + Checker Framework

If you compile the project:

```bash
mvn clean compile                                                 
```

It will fail with an error, because we pass `null` to a function that does not accept `null` arguments:

```
[ERROR] /private/tmp/maven-multi/my-app/src/main/java/com/example/app/MyClass.java:[8,43] [argument] incompatible argument for parameter s of Strings.getLen.
[ERROR]   found   : null (NullType)
[ERROR]   required: @Initialized @NonNull String
```

Instead of Checker Framework, one can use another static analysis tool: **Google's Error Prone + NullAway**.

> NullAway, an annotation-based nullness checker for Java, is actually built on top of Google's Error Prone, 
> and both tools utilize the Checker Framework dataflow analysis infrastructure internally.
> They are not competing frameworks, but rather an ecosystem of tools that work together.
>
> | Feature          | NullAway                              | Checker Framework                        |
> |------------------|---------------------------------------|------------------------------------------|
> | Primary Goal     | Practicality & Build Speed            | Soundness (Proving no NPEs)              |
> | Performance      | Very Fast (<10% build overhead)       | Slow (Can increase build time by 2x-10x) |
> | Infrastructure   | Runs as an Error Prone plugin         | Runs as a Javac plugin                   |
> | Generics Support | Basic / Limited                       | Highly Advanced                          |
> | Soundness        | Unsound: Makes optimistic assumptions | Sound: Strict type-checking rules        |
> | Setup Complexity | Low (plug and play with Error Prone)  | High (requires more configuration)       |
> | Ecosystem        | Uber, Spring, JSpecify                | Academic roots, JSR 308, Oracle          |

