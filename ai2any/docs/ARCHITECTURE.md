# AI2Any Community — Initial Architecture

## Objective

Create an independent AI2Any product entry point on top of
the existing IntelliJ Platform and PyCharm Community implementation.

The first milestone is intentionally limited:

- Build the project.
- Start the IDE using an AI2Any run configuration.
- Keep the existing PyCharm Community functionality.
- Use separate AI2Any runtime configuration and system directories.

## Initial module structure

### intellij.ai2any.community

The AI2Any base module.

Initially delegates to the existing
`intellij.pycharm.community` module.

### intellij.ai2any.community.customization

The AI2Any customization module.

Initially delegates to the existing
`intellij.pycharm.community.customization` module.

### intellij.ai2any.community.main

The main AI2Any runtime module.

Initially reuses the existing
`intellij.pycharm.community.main` module and includes
the AI2Any base and customization modules.

## Runtime

Main class:

`com.intellij.idea.Main`

Initial platform prefix:

`PyCharmCore`

The PyCharm prefix is retained to preserve compatibility
with the existing PyCharm product descriptors and resources.

## Runtime directories

AI2Any uses separate directories:

- `build/idea-sandbox/ai2any/config`
- `build/idea-sandbox/ai2any/system`

This prevents the AI2Any run configuration from sharing
its runtime state with the regular PyCharm run configuration.

## Out of scope for the first milestone

The following items are intentionally postponed:

- AI2Any branding and product identity.
- A dedicated application-info configuration.
- A custom New Project experience.
- Installer generation.
- Distribution packaging.
- A separate build/distribution pipeline.

## Build integration

The modules must be registered in the project model.

Generated Bazel files must not be manually invented.
Use the repository's existing JPS-to-Bazel generation process
after the module model is integrated.

## Validation criteria

The first milestone is complete when:

1. The project model recognizes all AI2Any modules.
2. The AI2Any run configuration resolves its main module.
3. The project builds successfully.
4. AI2Any starts successfully.
5. AI2Any uses its own config and system directories.