# Vue SSG engineering

Vue SSG contains the Core package, the scaffold CLI, the `default` and `docs` templates, and a demo application. Apply the UI profile to the rendered site and demo. For Core changes, cover affected Markdown rendering, frontmatter, route generation and navigation, and the Node and build runtime contracts. Run the existing Core tests with `npm test --workspace @codemonster-ru/vue-ssg-core`.

For CLI, package boundary, or template changes, run `npm run release:check`. Pack the affected packages locally and use the packed CLI to generate both `default` and `docs` with `--template`. In a clean directory for each template, install the packed Core and declared dependencies and verify that the generated site builds. Where UI Devtools integration changes, verify the affected CodeBlock or Playground rendering in a built site, including SSR imports, hydration, and keyboard and preview behavior when applicable.

Use the existing CI workflow for PRs and main. Follow the Core → build both templates → CLI order in the [release guide](../RELEASE.md) for authorized publication. Keep generated sites, build output and pack archives in the central Engineering evidence working area and apply the Core closure policy after acceptance.
