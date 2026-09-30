# Contributing

Sculk Sight is developed in a repository with shared code plus Fabric and NeoForge loader modules. The current product target is Minecraft 26.2 with Java 25.

## Before opening a change

Read the current [README](https://github.com/scr0ols/Sculk-Sight/blob/main/README.md), [changelog](https://github.com/scr0ols/Sculk-Sight/blob/main/CHANGELOG.md), and the relevant source. Keep Minecraft behavior, client-side modeling, and unverified observations separate in documentation and issue reports.

## Build and test

Run from the repository root with JDK 25:

```bash
bash gradlew build
bash gradlew test
```

The build covers the shared code and both loader modules. Development clients can be launched with `:fabric:runClient` or `:neoforge:runClient` when a live check is needed.

## Submitting a translation

Locale files live under each loader's `lang/` directory: `fabric/src/client/resources/assets/sculksight/lang/` and `neoforge/src/main/resources/assets/sculksight/lang/`, one JSON file per locale code (for example `de_de.json`, `pt_br.json`). A new locale needs the same set of keys as `en_us.json` in that directory — no missing and no extra keys — and every placeholder (`%s`) in a translated string must match the English source in count and order. Submit both loaders' copies together, since the two directories are kept byte-identical.

## Reporting a product issue

Include the loader, Minecraft and Java versions, the Sculk Sight jar filename, the world/setup, the exact command or key sequence, and the relevant log output. Say whether the report concerns shell geometry, an event-aware preview, the J indicator, settings persistence, or a visual presentation issue.

Use the [issue tracker](https://github.com/scr0ols/Sculk-Sight/issues) for bugs and feature discussion. Do not include account names, access tokens, server addresses, or personal paths in logs.
