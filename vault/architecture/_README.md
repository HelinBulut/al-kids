# architecture (ARCH-<slug>)

> Auto-seeded by `kintsugi_bootstrap`. Safe to edit, replace, or delete.

How a subsystem is put together and why.

**Owner:** sahika + saadettin  
**Schema:** `vault-doc.v1` (type: `architecture`)

Bu klasor `architecture` tipindeki vault dokuman'larini barindirir.
Id slug'i zaten icerir, bu yuzden yeni dosya `<id>.md` adini alir (orn. `ARCH-ornek-slug.md`); farkli bir slug verilirse `<id>-<slug>.md` olur. Id'nin sonunu tekrar eden slug adi ikiler ve reddedilir (#1077).
Tum yazimlar `kintsugi_write_vault_doc` uzerinden gecer; ham dosya editi
schema validation'i atlar — production'da kullanmayin.

Bkz. `spec/schemas/vault-doc.v1.md`.
