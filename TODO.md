# Shuoting Gallery — TODO

## 🔴 Audio hosting (self-host + multiple speakers)

The current audio comes from `zispace/hanyu-pinyin-audio` (yabla.com recordings) via
jsDelivr CDN. This is fine for prototyping but the files are from a commercial site and
shouldn't be redistributed long-term.

### Path forward

**Option A — Generate with a TTS API (recommended for v1)**
Use a cloud TTS service to synthesize every valid syllable+tone combination (~400 files).
Host the resulting MP3s on Cloudflare R2 or Vercel Blob.

| Service | Mandarin voices | Notes |
|---|---|---|
| Azure TTS | Xiaoxiao (F), Yunxi (M), Yunyang (M), Xiaochen (F), + more | Most voices, SSML tone control, free tier 500k chars/mo |
| Google Cloud TTS | Standard + WaveNet / Neural2 voices | Good quality, free tier 1M chars/mo |
| OpenAI TTS | alloy, nova, etc. (limited Chinese quality) | Simpler API, less control |
| ElevenLabs | Various | Good but expensive at scale |

Generate audio with a one-off script (Node or Python), commit the ~400 MP3s, done.
~400 files × ~30 KB each ≈ **~12 MB total** — fine for Cloudflare Pages / Vercel.

**Option B — Use an existing open dataset**
- **AISHELL-1**: 178h Mandarin corpus, ~400 speakers, Apache 2.0.
  Would need to extract per-syllable clips (doable but work).
- **Common Voice (zh-CN)**: Mozilla, CC-0, community recordings.
  Coverage of isolated pinyin syllables is inconsistent.
- **Forvo API**: Real multi-speaker human recordings, free tier available.
  Per-request latency; would need to pre-fetch and cache.

### Multiple speaker support (UI side)
- Add a speaker selector in settings (e.g. 🧑 Male · 👩 Female · 🔀 Random)
- Store audio in subfolders by speaker: `/audio/{speaker}/{syllable}{tone}.mp3`
- `AUDIO_BASE` becomes a function that picks the active speaker path
- "Random" mode picks a different speaker each question — best for generalization

### Immediate next steps
- [ ] Pick TTS service (Azure or Google recommended)
- [ ] Write a generation script: iterate all valid syllable+tone combos, call TTS, save MP3
- [ ] Upload files to Cloudflare R2 bucket (or just commit to the repo)
- [ ] Update `AUDIO_BASE` in `index.html` to point at new host
- [ ] Add at least 2 speakers (male + female) for variety
- [ ] Speaker toggle in the settings row on main home

---

## 🟡 Hosting

- [ ] Deploy to Vercel (`npx vercel` from project root) or Cloudflare Pages (drag-and-drop)
- Both are free for static files; audio can stay on the same host or Cloudflare R2

---

## 🟢 Feature ideas

- [ ] Track per-group accuracy over time (localStorage) — show which sounds trip you up most
- [ ] "Weak spots" mode — automatically focus on groups you score lowest on
- [ ] Longer words / phrases (not just syllables)
- [ ] Pinyin chart reference page
