# Harvey · AI Code Verification

[harveyi.com](https://harveyi.com/) is the public site for Harvey’s open-source verification tools. Cloudflare Pages deploys the static homepage from `main`. The page uses inline HTML, CSS, and JavaScript with no build step.

## Published tools

| Tool | GitHub release | Purpose |
| --- | --- | --- |
| [AI Diff Audit](https://github.com/haiwei971-ui/ai-diff-audit) | [v1.7.0](https://github.com/haiwei971-ui/ai-diff-audit/releases/tag/v1.7.0) | Review changed tests and files locally or in GitHub Actions. |
| [AI Verify Guards](https://github.com/haiwei971-ui/ai-verify-guards) | [v1.3.0](https://github.com/haiwei971-ui/ai-verify-guards/releases/tag/v1.3.0) | Check shell scripts, JSON and Python tests as agents edit files. |
| [AI Signal Radar](https://github.com/haiwei971-ui/ai-signal-radar) | [v1.3.0](https://github.com/haiwei971-ui/ai-signal-radar/releases/tag/v1.3.0) | Monitor opportunities using RSS and webhooks. |

[Guards v1.4.0](https://github.com/haiwei971-ui/ai-verify-guards/pull/6) is an unreleased candidate. Install commands use published tags.

## Verification examples

- The [Quick Start](https://github.com/haiwei971-ui/ai-diff-audit#quick-start) runs v1.7.0 against a test with missing parentheses. Expect a FAIL verdict, two critical findings and exit 0 in report-only mode.
- The [benchmark](https://github.com/haiwei971-ui/ai-diff-audit/blob/main/benchmarks/REVIEW_BENCHMARK.md) compares v1.7.0 with the v1.6.2 baseline on five public PR excerpts and ten controlled patches.
- [Snippets](https://harveyi.com/#snippets) include five copyable checks and five failure examples. [Field notes](https://harveyi.com/#receipts) contains twelve filterable records with reproducible commands.

To check a site update, preview `index.html` on desktop and mobile. Compare each product badge and clone command with the corresponding published tag. Verify the demo against the README and check the benchmark table against the linked evidence.

## License

[MIT](LICENSE)
