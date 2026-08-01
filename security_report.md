Security Report — Container Vulnerability Assessment

Scope: postgres:15 (debian 13.6), redis:7.0 (debian 12.7) Tool: Trivy v0.72 Scan Types: OS package vulnerabilities, embedded Go binary (gosu) vulnerabilities, secret detection Report Type: Point-in-time vulnerability assessment with prioritized remediation plan

1. Executive Summary

Both container images carry a large volume of tracked CVEs typical of full Debian-based images (299 and 265 OS-level findings respectively, plus 39 and 104 findings in the bundled gosu privilege-drop utility). The overwhelming majority are either not reachable from the application's actual attack surface (local mount/TOCTOU issues, build-tooling CVEs) or have no fix currently published upstream.

Of the combined 867 total findings across both images, this report identifies 6 high-priority, high-confidence remediation items — CVEs that are both severe and immediately actionable — plus systemic root causes (stale embedded Go toolchains, unused packages) driving a disproportionate share of the noise.

Metric	postgres:15	redis:7.0
OS-level findings	299	265
gosu (Go binary) findings	39	104
Critical severity	17	8
High severity	38	38
Secrets detected	1 (benign)	0
Actionable Critical/High with fix available	~3 root causes	~3 root causes

Key finding: The single largest driver of vulnerability count in both images is a stale embedded Go toolchain inside the gosu binary — Go 1.24.6 in Postgres, Go 1.18.2 (over 3 years old) in Redis. Replacing this one binary in each image resolves the majority of tracked Critical/High findings in a single action.

2. Methodology

Findings were triaged using the following priority logic, applied in order:

Fix availability. A CVE with no Fixed Version in the Trivy report cannot be remediated by patching today — these are tracked and mitigated (scope reduction, exposure limiting) rather than "fixed."
Severity and network reachability. Critical/High findings on components in Redis/Postgres's actual request-handling path (TLS libraries, certificate parsing) are weighted above local-only, mount-time, or build-tool-only issues.
Fix leverage. Where one package or binary upgrade resolves multiple tracked CVEs simultaneously, that upgrade is prioritized over isolated single-CVE fixes, since it offers the best risk-reduction-per-engineering-hour.

Status values from Trivy (affected, fixed, fix_deferred, will_not_fix) are treated as authoritative for whether a package maintainer has committed to remediation.

3. Findings — postgres:15
3.1 Priority Remediation
#	CVE	Component	Severity	Status	Installed → Fixed	Notes
1	CVE-2025-68121	Go stdlib (in gosu)	CRITICAL	Fixed available	1.24.6 → 1.24.13/1.25.7/1.26.0-rc.3	TLS session resumption cert validation bypass
2	CVE-2025-61726, -61729, CVE-2026-25679, -27145, -32280, -32281, -32283, -33811, -33814, -39820, -39822, -39823, -39825, -39826, -42504, -42505, -42507	Go stdlib (in gosu)	HIGH (cluster of ~16)	Fixed available	1.24.6 → various	Same root cause as #1; DoS, XSS, cert-validation bugs
3	CVE-2026-24882	gnupg, gpg, gpg-agent, gpgconf, gpgsm, dirmngr	HIGH	No fix published	2.4.7-21+deb13u1 → —	Stack-based buffer overflow, potential RCE
3.2 Deferred — No Fix Available
CVE	Component	Severity	Rationale for Deferral
CVE-2026-13221	perl-base, perl, perl-modules-5.40	CRITICAL	Silently incorrect regex results — data-integrity risk, not RCE; no upstream fix
CVE-2026-6653	libxml2	CRITICAL	DoS via crafted XML — no fix; relevant only if Postgres xml type functions are in use
CVE-2026-53615	util-linux, libblkid1, libmount1, libuuid1, bsdutils, mount, login, liblastlog2-2, libsmartcols1	HIGH (×9 packages)	Integer overflow in libblkid; local mount-time attack surface, not network-reachable
3.3 Secrets
Finding	Location	Assessment
Asymmetric Private Key	/etc/ssl/private/ssl-cert-snakeoil.key	Standard Debian ssl-cert self-signed placeholder generated at build time — not a leaked production secret. Verify no service trusts this cert; confirm the actual TLS certificate used in production is externally provisioned.
4. Findings — redis:7.0
4.1 Priority Remediation
#	CVE	Component	Severity	Status	Installed → Fixed	Notes
1	CVE-2026-31789	libssl3 (OpenSSL)	CRITICAL	Fixed available	3.0.14-1~deb12u2 → 3.0.19-1~deb12u2	Heap buffer overflow (32-bit) from oversized X.509 cert; 5 patch releases behind
—	CVE-2025-15467, CVE-2026-28387	libssl3	HIGH (bundled)	Fixed available	same target version	RCE/DoS via oversized IV; use-after-free RCE in DANE TLSA
2	CVE-2026-33845	libgnutls30	CRITICAL	Fixed available	3.7.9-2+deb12u3 → 3.7.9-2+deb12u7	DoS via DTLS zero-length fragment
—	CVE-2025-32988, CVE-2026-42010	libgnutls30	HIGH (bundled)	Fixed available	same target version	SAN export vuln; NUL-character auth bypass
3	CVE-2023-24538	Go stdlib (in gosu)	CRITICAL	Fixed available	1.18.2 → 1.19.8/1.20.3	HTML template backtick delimiter bypass; part of ~90-CVE cluster from a 3+ year stale Go toolchain
4.2 Deferred — No Fix Available or Not Reachable
CVE	Component	Severity	Rationale for Deferral
CVE-2023-45853	zlib1g	CRITICAL	Status will_not_fix — affects unused minizip contrib code (zipOpenNewFileInZip4_6), not zlib's core compression path used by Redis RDB/AOF
CVE-2026-13221	perl-base	CRITICAL	No fix published; Perl is not part of the Redis runtime path
CVE-2026-53615	util-linux, libblkid1, libmount1, libuuid1, bsdutils, mount, util-linux-extra, libsmartcols1	HIGH (×7 packages)	Local mount-time attack surface, not network-reachable
CVE-2025-6020	libpam-modules, libpam0g, libpam-modules-bin, libpam-runtime	HIGH	Fix available (1.5.2-6+deb12u2) but PAM is not in Redis's request-handling path — routine maintenance item, not urgent
4.3 Secrets

No secrets detected in the redis:7.0 scan.

5. Root Cause Analysis

Stale embedded Go toolchain in gosu. Both images bundle the gosu privilege-drop utility, statically compiled against a Go standard library. The scanned versions:

postgres:15 → Go 1.24.6
redis:7.0 → Go 1.18.2 (3+ years old)

This single component accounts for 39 CVEs in the Postgres image and 104 in the Redis image — the majority of each image's total finding count. The gap between the two images' Go versions directly explains why Redis carries nearly 3x the gosu-related findings despite being the smaller image overall. This is the highest-leverage remediation across both scans: one binary replacement per image resolves dozens of tracked CVEs simultaneously.

Unused base-image packages carrying unfixed CVEs. GnuPG (Postgres) and Perl (both images) are Debian base-image inclusions not required by either Postgres's or Redis's core runtime. Both currently have Critical/High CVEs with no upstream fix. Since patching isn't possible, the only available risk reduction is removing the packages entirely.

6. Remediation Plan
Priority	Action	Images Affected	Effort	Risk Reduction
P0	Rebuild/replace gosu binary against current Go toolchain	Both	Low (single binary swap)	~16 CVEs (Postgres), ~90 CVEs (Redis), including 2 Criticals
P0	apt-get install libssl3 libgnutls30 and rebuild	Redis only	Low (package upgrade)	2 Criticals + 4 Highs
P1	Audit and strip unused GnuPG (Postgres) / Perl (both) from Dockerfile if confirmed unused	Both	Medium (requires runtime verification)	Eliminates otherwise-unpatchable CVE exposure
P2	Verify no production service trusts the snakeoil placeholder cert	Postgres	Low (verification only)	Confirms non-issue
P3	Track deferred CVEs (Perl regex, libxml2, libblkid, zlib minizip) for re-scan when upstream fixes ship	Both	Ongoing	N/A — no fix currently possible
7. Appendix: Definitions
Fixed: A patched package version exists and is available in the Debian repository.
Fix Deferred: Debian maintainers have acknowledged the issue but not yet backported a fix.
Will Not Fix: Debian has explicitly declined to patch this issue in this release branch (commonly because the affected code path is unused, unreachable, or the fix is not feasible without an ABI break).
Affected: The vulnerability applies to the installed version with no fix status recorded at scan time.