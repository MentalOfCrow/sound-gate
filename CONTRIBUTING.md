# Contributing to Sound Gate

Bug reports, false positives, missed defects, and pull requests are welcome.

## Report a problem

Open an issue with:

- the Sound Gate version or commit,
- the exact command you ran,
- the full output (`--json` output is the most useful),
- what you expected instead.

If a WAV file triggers a wrong verdict, attach a short clip when you can share it, or describe how to generate a similar one. A clip of a few seconds is usually enough.

## Set up

Use Python 3.10 or newer.

```sh
git clone https://github.com/shyup2004-arch/sound-gate.git
cd sound-gate
python -m venv .venv
. .venv/bin/activate        # Windows: .venv\Scripts\activate
python -m pip install -e ".[test]"
python -m pytest
```

## Make a change

- Keep a pull request to one fix or feature.
- Add or update a test in `tests/` for every behavior change. The tests build their WAV inputs in code, so do not commit audio files.
- If you change a default threshold, a defect rule, or the JSON fields, update the tables and examples in `README.md` in the same pull request.
- Keep the runtime dependencies to NumPy and SciPy.
- Run `python -m pytest` before you push. CI runs the same tests on Linux and Windows.

AI-assisted contributions are fine. Say so in the pull request description, and make sure you have run and understood the change yourself.

## License

By contributing, you agree that your contribution is licensed under the MIT License in `LICENSE`.
