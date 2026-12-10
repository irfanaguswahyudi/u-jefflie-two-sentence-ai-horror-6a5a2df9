# TEST_RESULTS.md — u-jefflie-two-sentence-ai-horror-6a5a2df9

Run 10 Des 2026 ~07:35 WIB, Node v24.22.1, from a clean copy of the package
(`/tmp/qa-horror`, only main.ts + README.md + LICENSE).

```
$ node main.ts && wc -c /output/entry.txt && sha256sum /output/entry.txt
181 /output/entry.txt
00f27e0f243ed6710eaf80b7cfa591ddac471907f0550046248d2fa2bbf8ade1  /output/entry.txt

$ node main.ts && sha256sum /output/entry.txt   (run 2)
00f27e0f243ed6710eaf80b7cfa591ddac471907f0550046248d2fa2bbf8ade1  /output/entry.txt
$ cmp run1 run2 -> DETERMINISTIC: byte-identical 2x
```

- Gate: 181 / 280 chars, exactly 2 sentences, UTF-8, ASCII (bytes = chars), no trailing newline, not whitespace-only. PASS.
- Determinism: 2 runs byte-identical, sha256 00f27e0f…8ade1. PASS.
- No network / randomness / clock in main.ts. Exit 0 both runs.
- No local grade for this bounty (server grades every entry); kit check by parent agent.

## Verifikasi file-I/O (peringatan sesi induk 10 Des 07:41 WIB)
- Kit diperiksa: `competition.yaml` harness `program/v1`, `input_data: null`; RULES.txt 0 kemunculan `MAKEFUN_INPUT_DIR`/`MAKEFUN_OUTPUT_DIR`; gate membaca `/output/entry.txt` (2 penyebutan). Kit ini TIDAK memakai file I/O `/input/<id>.in` — entry tidak baca stdin/stdout sama sekali.
- Hardening (edit sendiri, 10 Des ~07:43 WIB): `main.ts` kini memakai `process.env.MAKEFUN_OUTPUT_DIR || "/output"` (konvensi paket one-liner lama) — perilaku default identik.
- Simulasi mode-file (cwd=`/`, stdin ditutup `</dev/null`, `MAKEFUN_OUTPUT_DIR=/tmp/sim-<slug>`): exit 0, `entry.txt` 181 chars, sha256 `00f27e0f…8ade1` — IDENTIK dengan run default. Mode default (tanpa env) diuji ulang: exit 0, sha sama.
