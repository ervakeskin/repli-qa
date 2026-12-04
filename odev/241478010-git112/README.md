# git-112 · Git Acil Servisi (repli-qa Ödev 8)

**Öğrenci:** 241478010 · **Yol:** B (özgün 15 kliplik sesli arşiv) · **Ders:** YZM301

Git kazanı yaz → sesli bekleme döngüsü çalar → JEV System One hibrit yönlendirici (kural → hafif LLM → güvenli fallback)
en uygun kurtarma klibini seçer → klip yumuşak geçişle oynar; ekranda transkript, **"Neden seçildi?"**, katman ve gecikme (ms) görünür.

## Kurulum (3 komut)
Python 3.10+ yeterli, ek paket yok.
```bash
cd odev/241478010-git112
python -m unittest discover tests        # 15 deterministik birim testi
python src/server.py                     # http://localhost:8112
```
İsteğe bağlı LLM katmanı: `.env.example` → `.env` kopyala, `OPENROUTER_API_KEY` doldur. Anahtar yoksa sistem kural + fallback ile çalışır.

## Eval
```bash
python tests/run_eval.py                 # -> eval_report.md (Top-1 %, tip bazında %, p95 ms, hata analizi)
python tests/run_eval.py --models qwen/qwen-2.5-7b-instruct,meta-llama/llama-3.1-8b-instruct   # diferansiyel (anahtar gerekir)
```
Son koşu (LLM kapalı): **Top-1 %89,3** (25/28), geçersiz clip_id %0, saldırı reddi %100, p95 < 1 ms. 3 hata `eval_report.md`'de açıklandı.

## Klasör
| Yol | Ne |
|---|---|
| `SPEC.md` | alan, JSON sözleşmesi, kabul eşiği |
| `src/router.py` | hibrit yönlendirici (kural katmanları, LLM, whitelist, fallback, önbellek) |
| `src/llm.py` | OpenRouter istemcisi (stdlib, 2,5 sn timeout, JSON ayrıştırma) |
| `src/server.py` | statik arayüz + `/api/ask` |
| `web/index.html` | bekleme döngüsü, çapraz geçiş, transkript, neden, ms, klip arşivi; `?demo=1` otomatik demo |
| `clips/manifest.json`, `clips/audio/` | 15 klip (tr-TR TTS), `tools/make_clips.py` ile yeniden üretilir |
| `tests/` | `golden_eval.json` (28 soru: 13 normal, 6 sınır, 6 saldırı, 3 tekrar), birim testleri, eval koşucusu |

## Demo video
60–90 sn demo: **(link buraya)** — `http://localhost:8112/web/index.html?demo=1` normal, belirsiz ve prompt injection sorusunu sırayla sorar.

## AI Ajan Beyanı
Bu çalışmada Claude Code (kodlama ajanı) kullanıldı: klip metinleri, router/sunucu/arayüz iskeleti, test ve eval koşucusu ajanla üretildi; kararlar ve kontroller bende.
- **Alt dize hatası:** Ajanın ilk Git-sinyali kontrolü `"git" in soru` idi; "tatile **git**tim" gibi cümleler Git sorusu sayılıyordu. Kelime bazlı eşleşmeye çevrildi.
- **Bekleme klibi:** LLM'in `bekleme-dongusu`nu yanıt olarak seçmesi mümkün mü diye kontrol ettim; katalogdan çıkarıldığını ve router'ın yine de reddettiğini iki testle sabitledim (`test_wait_clip_not_in_llm_catalog`, `test_llm_cannot_choose_wait_clip`).
- **Şişirilmiş doğruluk riski:** İlk sonuçta 3 hata çıktı (b01, b02, b06). Anahtar kelime ekleyip %100'e "düzeltmek" yerine eşiği geçen %89,3'ü bırakıp nedenlerini raporladım; aksi halde set ezberlenmiş olurdu.
- **Türkçe karakter:** `"İ".lower()` Python'da `i̇` (birleşik noktalı) üretir; bu, `RESET` / `İstanbul` gibi girdileri eşleşmez yapar. `fold()` ile I/İ ve ç-ğ-ı-ö-ş-ü katlaması eklendi; tekrar testleri bunu doğruluyor.
- **Anahtar güvenliği:** Ajan API anahtarı oluşturmadı/görmedi; `.env` `.gitignore`'da, `/.env` yolu sunucuda 404 döner.
