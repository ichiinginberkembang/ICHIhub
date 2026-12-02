# Catatan Proyek Video Bobi (Roblox)

## Suara (ElevenLabs)
- Suara terpilih: Suara Pria Indonesia NPC
- voice_id: `BSiuHWDgVlCBuGpext0k`
- Model: eleven_v4, output mp3_44100_128
- Suara Rizky dinilai kurang ekspresif
- Alternatif energik: Zandhira (cerah, upbeat), Afri (muda, gaya kreator Jakarta)
- Flow ElevenLabs: `CDm6JBQFGXIqIfeh3lF7` (node TTS `hbazeowjbrbRNA6Vey0U`, 2 take sudah jadi)
- Biaya: sekitar 791 kredit per take (naskah 791 karakter)

## Naskah VO (versi ekspresif, teks asli dari node ElevenLabs)
Gaya: huruf kapital untuk teriakan, kata diulang untuk ritme, tag emosi seperti `[gasps]`, `[sighs]`, `[laughs]`.
Satu paragraf = satu scene, urutannya sama dengan 8 gambar visual.

**Scene 1**
[excited] WAAAH?! Tiba-tiba ada pintu aneh di kamar gue?! Siapa yang masang ini, hah?!

**Scene 2**
[whispering] Pelan-pelan... gue intip dikit ya... [gasps] Hah?! Kamarnya SAMA PERSIS! Dan ada orang lagi tidur di kasur gue!

**Scene 3**
[gasps] [short pause] DIA BANGUN! Mukanya... persis gue! Tapi kok marah banget?!

**Scene 4**
[shouting] LU SIAPA?! NGAPAIN LU DI KAMAR GUE?! [shouting] Lu yang ngapain di sini?!

**Scene 5**
[angry] Kita debat, debat, DEBAT... sampai lupa waktu! Sampai lupa makan! [sighs]

**Scene 6**
[long pause] [mysterious] Tapi tiba-tiba... [short pause] muncul pintu kedua... di belakang kita.

**Scene 7**
[whispering] Pintunya... kebuka sendiri... [gasps] cahayanya silau banget! [short pause] Kita cuma bisa saling pandang...

**Scene 8**
[excited] Ternyata... ada RATUSAN Bobi! [laughs] Nah lu, bakal masuk pintu yang mana? Komen di bawah ya!

Alur cerita singkat (buat acuan animasi): Bobi nemu pintu aneh di kamarnya, ngintip, ketemu kamar kembar dengan Bobi lain yang tidur di kasurnya, dia bangun, mereka berantem lalu debat lama, muncul pintu kedua yang kebuka sendiri dengan cahaya silau, ternyata isinya ratusan Bobi, ditutup ajakan komen.

Catatan: pembagian paragraf ke scene ini berdasarkan urutan naskah. Cocokkan lagi dengan 8 gambar di OpenArt sebelum animasi.

## Visual (OpenArt)
- 8 gambar rasio 9:16
- Saldo OpenArt terakhir dicek: 40 kredit
- Rencana hemat: gambar pakai GPT Image 2.5 Sunburst (Scene 1 sekitar 10 kredit, Scene 2-8 sekitar 12 kredit tiap gambar, total sekitar 94 kredit)
- Animasi: Vivix W1, sekitar 25 kredit per klip, 8 klip sekitar 200 kredit
- Opsi paling murah: gambar saja, gerakan zoom/pan dan VO digabung di CapCut
- UPDATE: OpenArt DITINGGALKAN (kredit nggak cukup). Pindah ke alternatif gratis di Hugging Face.

## Status terbaru (3 Des 2026)
- VO: sudah jadi di ElevenLabs (2 take, flow di atas). Tinggal dipilih take terbaik dan diunduh.
- Konektor Hugging Face sudah tersambung di Claude (akun `Ichiocha2244`), gratis.
- Space HF yang relevan (hasil `dynamic_space discover`):
  - Gambar: `mcp-tools/FLUX.1-Krea-dev` (kualitas), `mcp-tools/Qwen-Image-Fast` (cepat), `evalstate/flux1_schnell` (tes cepat)
  - Edit/konsistensi karakter: `mcp-tools/FLUX.1-Kontext-Dev`
  - Gambar jadi video: `zerogpu-aoti/wan2-2-fp8da-aoti-faster`
  - Transisi awal-akhir: `mcp-tools/wan-2-2-first-last-frame`
- Risiko: kuota GPU harian dan antrean di Space gratis; konsistensi wajah Bobi lebih susah.
- Rencana: bikin Scene 1 dulu, lalu Scene 2-8 lewat FLUX Kontext dari Scene 1, animasi pakai Wan 2.2, VO + gabung di CapCut.
- BELUM ADA: ciri visual Bobi dan suasana kamar (gambar OpenArt lama tidak terbaca). Perlu dari user sebelum Scene 1.
- Repo notes ini bisa di-push (izin GitHub sudah beres).
