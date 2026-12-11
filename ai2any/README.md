# AI2Any Community

AI2Any Community is an initial product layer built on top of
the existing IntelliJ Platform and PyCharm Community codebase.

## Current milestone

The first milestone focuses on establishing an independent
AI2Any module structure and run configuration.

The initial version intentionally retains PyCharm Community
functionality and the `PyCharmCore` platform prefix.

## Modules

- `intellij.ai2any.community`
- `intellij.ai2any.community.customization`
- `intellij.ai2any.community.main`

## Running

After the modules have been registered in the project model,
select the `AI2Any` run configuration in IntelliJ IDEA.

The configuration uses separate runtime directories under:

`build/idea-sandbox/ai2any/`

## Development strategy

1. Establish the module structure.
2. Integrate the modules into the project model.
3. Generate any required build metadata using repository tools.
4. Build AI2Any.
5. Start AI2Any and validate its runtime directories.
6. Implement branding and product-specific functionality later.