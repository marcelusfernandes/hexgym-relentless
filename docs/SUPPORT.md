# Help with a HexGym deployment

Start with the [self-hosting guide and troubleshooting section](SELF_HOSTING.md#troubleshooting).
For a HexGym-specific deployment problem or question, open an issue in the
[HexGym repository](https://github.com/marcelusfernandes/hexgym-relentless/issues/new/choose).
The repository is private, so only people with access can open or view its issues. If you do not
have access, contact the person who provided your HexGym deployment or repository access.
The [support levels](SELF_HOSTING.md#support-levels) explain which hosting guides are maintained.

## What to include

- The HexGym version or commit, and whether you use prebuilt images or a source build.
- Your operating system, deployment method (for example Docker Compose), and relevant component
  versions; mention your browser and device if the problem occurs there.
- What you tried, steps to reproduce, what you expected, and what happened instead.
- Relevant error messages and short log excerpts, plus any relevant non-secret configuration and
  whether a reverse proxy or HTTPS is involved.

Remove passwords, tokens, API keys, private URLs, personal data, and other secrets from logs,
configuration, and screenshots before sharing them. Do not attach your `.env` file or database.
For a suspected vulnerability, follow the [security policy](../SECURITY.md) instead.

## When to ask openGym

For a question about openGym itself, use its [Discussions](https://github.com/DuarteSantos8/openGym/discussions)
or [Discord](https://discord.gg/e62jY6fwVb). Report a reproducible bug that also occurs in
unmodified openGym to [openGym issues](https://github.com/DuarteSantos8/openGym/issues), with
steps and versions for that setup. General shared fixes and features should be proposed upstream
first, as described in [Contributing](../CONTRIBUTING.md). For a problem specific to HexGym, or
when you cannot tell whether it also affects openGym, start with the HexGym issue route above.
