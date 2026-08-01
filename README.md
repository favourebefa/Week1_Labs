Container Vulnerability Triage — Trivy Scan Report

Security triage of postgres:15 and redis:7.0 container images, scanned with Trivy. This report prioritizes the top CVEs requiring remediation within a 2-hour incident window, focusing on actionable findings (fix available) with the highest real-world risk.

Scan Summary
Image	OS Findings	gosu (Go binary) Findings	Critical	High
postgres:15 (debian 13.6)	299	39	17	38
redis:7.0 (debian 12.7)	265	104	8	38

Triage methodology: With hundreds of raw findings per image, prioritization is based on three factors, in order:

Fix availability — many CVEs in this report have no Fixed Version, meaning they cannot be patched today regardless of severity; those are tracked, not actioned.
Severity + reachability — Critical/High findings on network-facing paths (TLS, cert parsing) outrank local-only or build-time issues.
Blast radius per fix — a single package/binary upgrade that closes many CVEs at once is prioritized over isolated low-leverage fixes.
postgres:15 — Top 3 Priorities
1. CVE-2025-68121 — Go stdlib (CRITICAL, embedded in gosu)

Incorrect certificate validation during TLS session resumption in crypto/tls. The only Critical finding in this image with a clean fix path (Go 1.24.13 / 1.25.7 / 1.26.0-rc.3). gosu is statically built with Go 1.24.6 — stale enough to matter. Fix: Rebuild/replace the gosu binary against a patched Go toolchain.

2. Go stdlib CVE cluster (~15 HIGH findings in gosu)

CVE-2025-61726, CVE-2025-61729, CVE-2026-25679/27145/32280/32281/32283/33811/33814, CVE-2026-39820/39822/39823/39825/39826, CVE-2026-42504/42505/42507 — all rooted in the same stale Go toolchain as #1. Fix: Same binary swap as #1 closes ~16 tracked CVEs in one action — highest ROI fix in this scan.

3. CVE-2026-24882 — GnuPG stack-based buffer overflow (HIGH → RCE)

Appears across gnupg, gpg, gpg-agent, gpgconf, gpgsm, dirmngr. No fixed version available yet. Mitigation: Confirm GnuPG is not invoked in any runtime path (it's base-image cruft, not used by Postgres). Consider stripping it from the Dockerfile rather than waiting on an upstream fix.

Deferred (no fix available): CVE-2026-13221 (Perl, CRITICAL — regex correctness, not RCE), CVE-2026-6653 (libxml2, CRITICAL — DoS only), CVE-2026-53615 (util-linux, HIGH — local mount-time attack surface only).

Secondary finding: A private key was flagged at /etc/ssl/private/ssl-cert-snakeoil.key. This is the standard Debian ssl-cert self-signed placeholder, not a leaked secret — confirm nothing trusts it in production.

redis:7.0 — Top 3 Priorities
1. CVE-2026-31789 — libssl3 / OpenSSL (CRITICAL, fixed version available)

Heap buffer overflow on 32-bit systems from large X.509 certificate processing. Installed 3.0.14-1~deb12u2 is 5 patch releases behind fixed 3.0.19-1~deb12u2. The same upgrade also resolves CVE-2025-15467 (HIGH, RCE/DoS) and CVE-2026-28387 (HIGH, use-after-free RCE in DANE TLSA). Fix: apt-get install libssl3 in the Dockerfile and rebuild — directly reachable if Redis TLS is enabled.

2. CVE-2026-33845 — libgnutls30 (CRITICAL, fixed version available)

DoS via DTLS zero-length fragment. Installed 3.7.9-2+deb12u3 → fixed 3.7.9-2+deb12u7, also resolving CVE-2025-32988 (HIGH) and CVE-2026-42010 (auth bypass). Fix: Same apt upgrade sweep as #1.

3. Go stdlib cluster in gosu — CVE-2023-24538 (CRITICAL) + ~90 tracked CVEs

gosu's embedded Go toolchain is v1.18.2 — over 3 years stale, notably worse than the Postgres image's 1.24.6. This accounts for the 104 vs. 39 gosu findings between the two images: multiple years of unpatched net/http request-smuggling, html/template XSS, TLS timing side-channels, and DoS bugs. Fix: Rebuild/replace gosu against a current Go toolchain — same remediation as the Postgres image, higher priority here given the larger gap.

Deferred (no fix available or not reachable): CVE-2023-45853 (zlib1g, CRITICAL — will_not_fix, affects unused minizip contrib code, not core zlib), CVE-2026-13221 (Perl, CRITICAL — no fix, Perl unused at runtime), CVE-2026-53615 (util-linux, HIGH ×7 — local-only).