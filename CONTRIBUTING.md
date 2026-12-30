# Contributing

Thanks for wanting to help! Small fixes, new lint rules, tests and docs are all welcome.

## Set up

You need Python 3.10 or newer. mcp-tool-lint has no runtime dependencies.

```bash
git clone https://github.com/tidybytetools/mcp-tool-lint
cd mcp-tool-lint
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
python -m pip install -e .
python -m pip install pytest
```

## Run the tests

```bash
python -m pytest -q tests
# or, without pytest:
python -m unittest discover -s tests
```

Try the linter on the bundled examples:

```bash
mcp-tool-lint examples/bad-tools.json
mcp-tool-lint --list-rules
```

## Where to start

- Look for issues labeled [good first issue](https://github.com/tidybytetools/mcp-tool-lint/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22).
- **Found a bug?** Open an issue. Say what you ran, what you expected, and what happened.
- **Have an idea?** Open an issue first so we can talk about it.
- **Questions?** Ask in [Discussions](https://github.com/tidybytetools/mcp-tool-lint/discussions).

## Sending code

- Keep the change small and focused.
- Add or update a test in `tests/`. New rules go in `mcp_tool_lint/rules.py` with an ID, a level and a short title.
- Run the tests before you open a pull request.
- Outside contributors are thanked by name in the changelog and release notes.

Please be kind to everyone. By sending a change, you agree it is shared under the MIT license.
