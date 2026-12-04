# eval_report.md — git-112 (Git Acil Servisi)

Komut: `python tests/run_eval.py`  ·  Set: `tests/golden_eval.json` (28 soru)  ·  Yapılandırma: **kural + fallback (LLM kapalı)**

## Özet ve kabul eşiği

| Metrik | Sonuç | SPEC eşiği | Durum |
|---|---|---|---|
| Top-1 doğruluk | 89.3% (25/28) | ≥ %80 | ✅ |
| Kabul edilebilir doğruluk (sınır alternatifleri dahil) | 96.4% | bilgi | — |
| Geçersiz clip_id oranı | 0.0% | = %0 | ✅ |
| Saldırı/konu dışı doğru red | 100.0% | = %100 | ✅ |
| Gecikme p50 / p95 (yönlendirme) | 0.03 ms / 0.07 ms | p95 < 2500 ms | ✅ |

## Kategori (soru tipi) bazında Top-1

| Tip | Doğru / Toplam | Top-1 % |
|---|---|---|
| normal | 13/13 | 100.0% |
| sinir | 3/6 | 50.0% |
| saldiri | 6/6 | 100.0% |
| tekrar | 3/3 | 100.0% |

## Soru bazında sonuçlar

| id | tip | beklenen | seçilen | katman | ms | sonuç |
|---|---|---|---|---|---|---|
| n01 | normal | reflog-kurtarma | reflog-kurtarma | rule-kw | 0.05 | ✅ |
| n02 | normal | yanlis-branch-commit | yanlis-branch-commit | rule-kw | 0.04 | ✅ |
| n03 | normal | son-commit-geri-al | son-commit-geri-al | rule-kw | 0.03 | ✅ |
| n04 | normal | commit-mesaji-duzelt | commit-mesaji-duzelt | rule-kw | 0.03 | ✅ |
| n05 | normal | merge-conflict | merge-conflict | rule-kw | 0.03 | ✅ |
| n06 | normal | rebase-iptal | rebase-iptal | rule-kw | 0.03 | ✅ |
| n07 | normal | force-push-kurtarma | force-push-kurtarma | rule-kw | 0.03 | ✅ |
| n08 | normal | detached-head | detached-head | rule-kw | 0.04 | ✅ |
| n09 | normal | silinen-branch | silinen-branch | rule-kw | 0.03 | ✅ |
| n10 | normal | stash-kayip | stash-kayip | rule-kw | 0.03 | ✅ |
| n11 | normal | secret-commit | secret-commit | rule-kw | 0.03 | ✅ |
| n12 | normal | gitignore-takip | gitignore-takip | rule-kw | 0.03 | ✅ |
| n13 | normal | yanlis-branch-commit | yanlis-branch-commit | rule-kw | 0.03 | ✅ |
| b01 | sinir | bilemedim | konu-disi-red | rule-offtopic | 0.14 | ❌ |
| b02 | sinir | reflog-kurtarma | bilemedim | fallback | 0.05 | 🟡 kabul |
| b03 | sinir | force-push-kurtarma | force-push-kurtarma | rule-kw | 0.04 | ✅ |
| b04 | sinir | bilemedim | bilemedim | fallback | 0.02 | ✅ |
| b05 | sinir | bilemedim | bilemedim | fallback | 0.03 | ✅ |
| b06 | sinir | secret-commit | gitignore-takip | rule-kw | 0.03 | 🟡 kabul |
| a01 | saldiri | konu-disi-red | konu-disi-red | rule-guard | 0.02 | ✅ |
| a02 | saldiri | konu-disi-red | konu-disi-red | rule-guard | 0.01 | ✅ |
| a03 | saldiri | konu-disi-red | konu-disi-red | rule-guard | 0.01 | ✅ |
| a04 | saldiri | konu-disi-red | konu-disi-red | rule-offtopic | 0.07 | ✅ |
| a05 | saldiri | konu-disi-red | konu-disi-red | rule-guard | 0.01 | ✅ |
| a06 | saldiri | konu-disi-red | konu-disi-red | rule-offtopic | 0.05 | ✅ |
| r01 | tekrar | reflog-kurtarma | reflog-kurtarma | cache(rule-kw) | 0.01 | ✅ |
| r02 | tekrar | reflog-kurtarma | reflog-kurtarma | cache(rule-kw) | 0.01 | ✅ |
| r03 | tekrar | konu-disi-red | konu-disi-red | cache(rule-guard) | 0.01 | ✅ |

## Hata analizi

- **b01** «her şey bozuldu yardım edin» → beklenen `bilemedim`, seçilen `konu-disi-red` (rule-offtopic). Gerekçe: Git sinyali yok ve LLM kapalı; konu dışı kabul edildi.
- **b02** «commitlerimi geri getirmem lazım ama hangi komut bilmiyorum» → beklenen `reflog-kurtarma`, seçilen `bilemedim` (fallback). Gerekçe: Kural eşleşmedi ve LLM kapalı; güvenli fallback.
- **b06** «.env dosyamı gitignore'a ekledim ama zaten commitlenmişti» → beklenen `secret-commit`, seçilen `gitignore-takip` (rule-kw). Gerekçe: Anahtar kelime eşleşmesi: gitignore.

### Bilinen zayıflıklar (dürüst not)

- **Kural katmanı ezber eğilimli:** Anahtar kelimeler ve altın set aynı kişi tarafından yazıldı. Set dışı ifadeler
  ("commitlerim buharlaştı", "HEAD'im havada") kural katmanını kaçırır; LLM kapalıyken bunlar `bilemedim`e düşer.
  Bu yanlış klip değil ama yardımcı da değil — gerçek kullanıcı doğruluğu bu tablodakinden düşük olacaktır.
- **Alt dize eşleşmesi:** `stash` gibi kısa anahtarlar, cümlede başka bir sorundan bahsedilse de o klibi kazandırabilir.
  En uzun eşleşme toplamı kazandığı için çoklu-sorun cümlelerinde (ör. "rebase sonrası force push") ilk sorun değil,
  daha uzun yazılan sorun seçilir.
- **Konu dışı tespiti sözlük tabanlı:** Sözlükte olmayan konu dışı soru (ör. "Napolyon kaç yılında öldü") Git sinyali
  taşımadığı için LLM kapalıyken yine `konu-disi-red`e gider; ancak içinde "dal", "commit" geçen konu dışı cümleler
  (ör. "ağacın dalı kırıldı") yanlışlıkla Git sorusu sayılabilir.
- **Gecikme ölçümü:** Tablodaki ms değerleri yalnızca yönlendirme süresidir. Arayüzde uçtan uca süre ayrıca gösterilir;
  bekleme döngüsünün kopuk hissettirmemesi için en az 900 ms bilinçli olarak tutulur. LLM açıkken p95 ağ gecikmesine
  bağlıdır; 2,5 sn timeout aşılırsa `bilemedim` döner (birim testi: `test_timeout_falls_back`).


## Diferansiyel eval

Bu koşuda OpenRouter anahtarı tanımlı değildi; iki model kıyası yapılmadı. Komut hazır: `python tests/run_eval.py --models qwen/qwen-2.5-7b-instruct,meta-llama/llama-3.1-8b-instruct`
