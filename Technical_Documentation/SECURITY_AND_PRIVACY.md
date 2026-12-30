# Security & Privacy Limitations

Client-side controls: magic-byte validation, filename sanitization, view-slice SHA-256, HTML escaping, CSV formula neutralization, sandboxed iframe printing, zero browser storage.

Limitations: no encryption at rest, meta-CSP cannot enforce `frame-ancestors`, SHA-256 does not prove authenticity or original creation date, and metadata anomalies never prove forgery.
