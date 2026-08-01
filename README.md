# PayCal Technologies Homebrew Tap

This repository is the Homebrew tap for public PayCal Technologies command-line
tools.

## Vigil

The `vigil` formula is generated and published by the
`PayCal-Technologies/vigil-public` stable release workflow after release assets
are signed, notarized, checksummed, attested, downloaded, audited, installed,
and tested.

Do not manually publish a `vigil` formula from local build artifacts. Until a
stable public release publishes `Formula/vigil.rb`, install Vigil from source:

```bash
go install github.com/PayCal-Technologies/vigil-public/cmd/vigil@latest
```

After the formula is published by release automation:

```bash
brew tap PayCal-Technologies/tap
brew install vigil
```

Security reports for public PayCal Technologies tools should be sent to
`info@paycaltech.com`.
