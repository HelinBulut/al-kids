# decisions (D-NNN)

> Auto-seeded by `kintsugi_bootstrap`. Safe to edit, replace, or delete.

A binding call the project has made.

**Owner:** burhan + owner + saadettin  
**Schema:** `vault-doc.v1` (type: `decision`)

Bu klasor `decision` tipindeki vault dokuman'larini barindirir.
Her dosya `<id>-<slug>.md` adlandirma kuralina uyar (orn. `D-001-ornek-slug.md`).
Tum yazimlar `kintsugi_write_vault_doc` uzerinden gecer; ham dosya editi
schema validation'i atlar — production'da kullanmayin.

Bkz. `spec/schemas/vault-doc.v1.md`.
