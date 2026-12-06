# cts-rules

Vetted YARA rule bundles for CyberThreat Secure's automatic malware-pattern updates.

Each GitHub Release here carries one `rules.zip` asset: a reviewed snapshot of the app's rule set
(mostly Neo23x4/signature-base and related public threat-research rules), published only after
Donovan has checked it. The app itself only ever downloads a release asset from here — it never
pulls rules directly from upstream repos at runtime.
