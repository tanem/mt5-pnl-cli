---
name: verify-mt5-pnl-cli
description: Runs mt5-pnl-cli's tests, then the built program on an invented snapshot without touching the keychain. Use before opening a PR that touches Go code or go.mod, and to see what a command really prints.
---

# Verify mt5-pnl-cli

Run `go test -race ./...` first. It covers every command in-process and the golden tables, but the binary it builds stops before reading a snapshot. Then run the program as below and read its output. `CONTRIBUTING.md` has the lint commands and how to regenerate golden files. Never run `pnl`, `accounts` or `set-passphrase` by hand from a normal build: the first two read the stored passphrase before they open the snapshot, and the third overwrites it. The build below replaces `internal/secrets` with a fixed test passphrase and changes nothing else.

## Run it

From the repository root, in bash. Everything goes in `dist/`, which git ignores. After an edit, repeat the `go test` and `go build` lines.

```bash
mkdir -p dist/verify
cat > dist/verify/secrets.txt <<'EOF'
package secrets
import "errors"
var ErrNotFound = errors.New("unused")
func Get() (string, error) { return "test-pass", nil }
func Set(string) error { return errors.New("no keychain in this build") }
EOF
echo 'package main; import ("os"; "testing"); func TestWriteFixtures(t *testing.T) { for name, path := range map[string]string{"usd": fixture(t), "mixed": mixedFixture(t)} { b, _ := os.ReadFile(path); os.WriteFile("dist/verify/"+name+".age", b, 0o600) } }' > dist/verify/fixtures.txt
echo '{"Replace": {"internal/secrets/secrets.go": "dist/verify/secrets.txt", "verify_test.go": "dist/verify/fixtures.txt"}}' > dist/verify/overlay.json
go test -count=1 -overlay dist/verify/overlay.json -run TestWriteFixtures .
go build -overlay dist/verify/overlay.json -o dist/verify/ .
dist/verify/mt5-pnl-cli accounts --snapshot dist/verify/usd.age
dist/verify/mt5-pnl-cli pnl --snapshot dist/verify/usd.age --from 2026-01-01 --to 2026-01-31
dist/verify/mt5-pnl-cli pnl --snapshot dist/verify/mixed.age --from 2026-01-01 --to 2026-01-31
```

Add the flags your change affects. Check that columns line up, that the rows agree with the summary and with the deals in `cli_test.go`, and that `mixed` shows `n/a` for every combined amount. The staleness warning is expected, because the fixtures have a fixed date. If neither fixture shows your change, add invented data to `cli_test.go` with its test, and write it out the same way.

## Evidence for the PR

- **Any Go code or `go.mod`**: the result of `go test -race ./...`, and the real output of each command the change affects.
- **Output or a calculation**: also the output before and after, in each `--format` it reaches, and the golden diff if there is one.
- **A bug fix**: also a test that fails without the fix, and the failure it gave.
- **`internal/secrets` or `set-passphrase`**: the tests only, as this build leaves that package out. Say that the real keychain was not checked.
- **`internal/snapshot`**: also say that only invented snapshots were read, not one the exporter wrote.
- **Docs only**: nothing, unless they show output. Then run what they show.
