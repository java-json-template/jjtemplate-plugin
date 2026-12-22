# JJTemplate for JetBrains IDEs

JJTemplate is an IntelliJ Platform plugin for editing, validating, compiling and optimizing [Java JSON Template (JJT)](https://github.com/java-json-template/jjtemplate) files. Use it to develop dynamic JSON documents, such as API payloads, configuration files and notification messages, directly in your IDE.

The plugin supports both `.jjt` and `.jjtemplate` files and includes the JJTemplate engine for local rendering.

## Features

- **Syntax highlighting and completion.** Write JSON and embedded template expressions with completion for built-in namespaces, functions, local variables and range bindings. Function suggestions include signatures and descriptions.
- **Navigation and refactoring.** Navigate to local variable declarations, rename variables across their usages and apply spelling corrections that keep references in sync.
- **Diagnostics.** Detect malformed expressions, duplicate JSON keys, duplicate declarations and unused definitions. External context variables are visually distinguished from local variables.
- **JSON Schema support.** Use the IDE's standard JSON Schema mappings for property and value completion and validation on JJTemplate files.
- **Editing assistance.** Format templates with configurable indentation, match braces and fold sections of larger documents.
- **Compiler.** Generate a skeleton for the template's input context, supply sample JSON values or mock method calls, and inspect the rendered JSON in a separate read-only editor tab.
- **Optimizer.** Apply constant folding, variable inlining and unused variable elimination. Review the optimized template before saving it elsewhere.
- **Copy Minified JSON.** Copy a valid JSON template or ordinary JSON file as a compact JSON string using the IDE's Find Action or Copy/Paste Special menu.

## Installation

The plugin targets IntelliJ IDEA 2024.2 (build 242) and later IntelliJ Platform versions with JSON support.

### JetBrains Marketplace

1. Open **Settings/Preferences → Plugins → Marketplace** in your IDE.
2. Search for **JJTemplate** and select **Install**.
3. Open an existing `.jjt` file or create one to enable language support.

### Install from ZIP

Download a plugin ZIP from the [GitHub releases](https://github.com/sibmaks/jjtemplate-plugin/releases) or build it locally. In **Settings/Preferences → Plugins**, open the settings menu and choose **Install Plugin from Disk**. Select the ZIP file and restart the IDE if requested.

## Quick start

Create `greeting.jjt` with a template and a reusable definition.

```json
{
  "definitions": [
    {
      "greeting": "{{ string:concat 'Hello, ', .customer.name }}"
    }
  ],
  "template": {
    "message": "{{ .greeting }}",
    "customerId": "{{ .customer.id }}"
  }
}
```

Place the caret inside a template expression to use Basic Completion. For example, typing `string:` lists functions in the `string` namespace. Use Go to Declaration or Rename on `.greeting` to navigate to or update its definition.

### Compile a template

1. Select the template in the editor and open the **JJTemplate** tool window on the right.
2. In the **Compiler** tab, choose **Generate Context** to create placeholders for referenced input data.
3. Fill in the context JSON with values such as the following.

```json
{
  "customer": {
    "name": "Alex",
    "id": 42
  }
}
```

4. Choose **Compile** to open `greeting-compiled.json` and inspect the rendered result.

```json
{
  "message": "Hello, Alex",
  "customerId": 42
}
```

### Mock method calls

To preview templates that call methods on context objects, provide argument/result cases in the context JSON. For instance, the expression `{{ .service.lookup('demo') }}` can be evaluated with this context.

```json
{
  "service": {
    "lookup": [
      {
        "in": ["demo"],
        "out": {
          "enabled": true
        }
      }
    ]
  }
}
```

The compiler matches the call arguments against `in` and returns the associated `out` value. Add one case for each input you want to test.

### Optimize a template

Open the **Optimizer** tab in the JJTemplate tool window and select the transformations you want to apply.

| Optimization | Effect |
| --- | --- |
| Constant folding | Evaluate expressions whose values can be determined at compile time. |
| Variable inlining | Substitute eligible local definitions where they are referenced. |
| Unused variable elimination | Remove definitions that are no longer referenced. |

Choose **Optimize** to open `<filename>-optimized.jjt` in a read-only tab. Inspect the result and copy it to a file when you want to adopt the changes.

### Configure JSON Schema

Open **Settings/Preferences → Languages & Frameworks → Schemas and DTDs → JSON Schema Mappings** and map a JSON Schema to your `.jjt` or `.jjtemplate` files. The editor uses the mapped schema for property and value suggestions and schema diagnostics.

## Build from source

The build requires JDK 21 and uses the Gradle wrapper to resolve the IntelliJ Platform SDK and JJTemplate dependencies.

```bash
./gradlew build
./gradlew buildPlugin
```

The plugin ZIP is written to `build/distributions/`. To launch a development IDE with the plugin loaded, run `./gradlew runIde`.

## Resources

- [JJTemplate engine and language reference](https://github.com/java-json-template/jjtemplate)
- [Plugin releases](https://github.com/sibmaks/jjtemplate-plugin/releases)
- [Report a bug or request a feature](https://github.com/sibmaks/jjtemplate-plugin/issues)

## License

Licensed under the [Apache License 2.0](LICENSE).
