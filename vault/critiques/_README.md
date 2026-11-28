# critiques (CRIT-<slug>)

> Auto-seeded by `kintsugi_bootstrap`. Safe to edit, replace, or delete.

A decision's critique, in the critic's own text, recorded by the deciding role before the decision is applied.

**Owner:** the deciding role: burhan / sahika / saadettin / yaprak  
**Schema:** `vault-doc.v1` (type: `critique`)

Bu klasor `critique` tipindeki vault dokuman'larini barindirir.
Id slug'i zaten icerir, bu yuzden yeni dosya `<id>.md` adini alir (orn. `CRIT-ornek-slug.md`); farkli bir slug verilirse `<id>-<slug>.md` olur. Id'nin sonunu tekrar eden slug adi ikiler ve reddedilir (#1077).
Tum yazimlar `kintsugi_write_vault_doc` uzerinden gecer; ham dosya editi
schema validation'i atlar — production'da kullanmayin.

Bkz. `spec/schemas/vault-doc.v1.md`.
