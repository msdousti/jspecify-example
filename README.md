A sample project that uses JSpecify + Google's Error Prone + NullAway

If you compile the project:

```bash
mvn clean compile                                                 
```

It will fail with an error, because we pass `null` to a function that does not accept `null` arguments:

```
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.14.1:compile (default-compile) on project my-app: Compilation failure
[ERROR] /private/tmp/maven-multi/my-app/src/main/java/com/example/app/MyClass.java:[8,43] [NullAway] passing @Nullable parameter 'null' where @NonNull is required
[ERROR]     (see http://t.uber.com/nullaway )
```

Instead of Google's Error Prone + NullAway, one can use another static analysis tool: **Checker Framework**.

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

