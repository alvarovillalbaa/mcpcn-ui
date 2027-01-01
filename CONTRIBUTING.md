# Contributing

Use Node 20+ and pnpm 10. Run `pnpm install` and `pnpm check` before opening a pull request. Add catalog entries in `packages/registry/src/catalog.ts`; generated exports and registry JSON are committed and checked for drift.

## Reviewing MCPCN examples

Check keyboard navigation, focus restoration, changed inputs and cancellation. Record mock, SDK and live-host checks separately. Keep generated registry payloads aligned with the authored source.

1. Reproduce the smallest case. Record the platform and runtime version, the expected result and the observed result. Use synthetic data and leave out secrets and identifying information.
2. For a change under `packages`, add a focused regression check or reproducible example. Keep the existing behavior for unrelated cases.
3. For an edit to the [portable exercise](docs/launch/index.html), disconnect from the network and try all five examples. Change **Review stage** with the keyboard. Check the saved JSON against the selected values, then reset. Update the [recipes](docs/launch/use-cases.md), image and captioned film if the interaction changes.
4. Open a pull request with the rationale, a before/after example, the checks you ran and anything still untested. Keep generated data, local configuration and unrelated changes out of the diff. Respect the [project license](LICENSE) and separate third-party terms.
