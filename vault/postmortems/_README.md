# postmortems (PM-NNN)

> Auto-seeded by `kintsugi_bootstrap`. Safe to edit, replace, or delete.

What broke in production, why, and what prevents it next time.

**Owner:** burhan + saadettin  
**Schema:** `vault-doc.v1` (type: `postmortem`)

Bu klasor `postmortem` tipindeki vault dokuman'larini barindirir.
Her dosya `<id>-<slug>.md` adlandirma kuralina uyar (orn. `PM-001-ornek-slug.md`).
Tum yazimlar `kintsugi_write_vault_doc` uzerinden gecer; ham dosya editi
schema validation'i atlar — production'da kullanmayin.

Bkz. `spec/schemas/vault-doc.v1.md`.
