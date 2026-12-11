# MANIFEST — المصحف المجود للقارئ أحمد أحمد نعينع (misrquran.gov.eg)

Reciter: أحمد أحمد نعينع — pioneerId `e48f6aaf-f727-4d34-8f7e-383ba8a38a68`
recitationId 2 (مجود), narrationId 1 (حفص عن عاصم), 160 parts, HLS source.
Lane: surahs 010-020 only. Every file is one ayah, `NNNVVV.mp3`; `NNN000.mp3` is the surah's basmala prelude.

## File standard
Each ayah file opens on the ayah's first speech onset (lead-in 0.1 s or less) and keeps the
trailing silence after its last word. Cuts are placed on the measured energy envelope, never on a
transcript timestamp. A 000 prelude is the exception: its lead is the master's own pause before the
basmala, which no other file carries, so a long lead there is honest.

## Pause accounting at surah boundaries
L = the 000 prelude's lead, T = the previous surah's last ayah file's trailing silence, P = the
master gap between the previous ayah's last speech and the basmala onset, measured on the part
envelope with the basmala located by correlation. Excess = L+T-P, the silence published beyond what
the master holds. P is threshold-dependent by about +-2 s; only excesses above that are real.

| surah | L | T | P | excess |
|---|---|---|---|---|
| 011 Hud | 3.40 | 3.46 | 8.53 | -1.67 |
| 012 Yusuf | 3.42 | 5.96 | 13.37 | -3.99 |
| 013 Ar-Ra'd | 3.44 | 3.44 | 6.90 | -0.02 |
| 014 Ibrahim | 1.19 | 5.51 | 6.68 | +0.02 (was +2.28; 014000's lead trimmed 2.26 s on 03:41) |
| 015 Al-Hijr | 3.09 | 1.63 | 6.44 | -1.72 |
| 016 An-Nahl | 3.17 | 1.96 | 5.80 | -0.67 |
| 017 Al-Isra | 2.32 | 2.50 | unmeasurable | UNMEASURABLE |
| 018 Al-Kahf | 3.46 | 2.51 | 6.01 | -0.04 |
| 019 Maryam | 5.62 | 6.80 | unmeasurable | UNMEASURABLE |
| 020 Ta-Ha | 4.73 | 3.24 | 8.46 | -0.49 |

017 and 019: the 000 file could not be located in its part by correlation (r -0.10 and -0.04), so P
has no measured value and the excess is unmeasurable for those two. The basmala positions were
taken by direct read of each prelude (017000 speech from 0.00 s, 019000 basmala at 5.62 s). No
estimate is published in place of the missing number.

## Push record (both editions, branch main)
| surah | files | 128k tip | 64k tip |
|---|---|---|---|
| 010 Yunus | 110 | 2a983075 | fdb423ed |
| 011 Hud | 124 | 3febaa22 | dc437ef3 |
| 012 Yusuf | 112 | 076dc5a8 | 6636aacd |
| 013 Ar-Ra'd | 44 | d183cfa5 | 68f9b949 |
| 014 Ibrahim | 53 | ab344068, then e5a40739 (014000) | 2015257a, then 6a335145 (014000) |
| 015 Al-Hijr | 100 | 7e7ea861 | 030160d6 |
| 016 An-Nahl | 129 | a5eb06f5 | f1e9f07a |
| 017 Al-Isra | 112 | e4e37c5b | cc09db8c |

Per-file blob SHAs are the blobs of each commit's tree. Tips are the first 8 characters.

## Exceptions carried
- 013018: both editions had diverged. The 64k was short by 2.9 s mid-word (speech stopped at
  master 1603.97, inside المهاد); the 128k carried 1.5 s of the next ayah's head from master 1613.0
  plus about 1.5 s of an old append. Both rebuilt from p066 1535.665-1612.900: 77.235 s, 2958
  frames, tail read وبئس المهاد in both. 013 now has the same frame total in both editions.
- 014000: the prelude's lead was trimmed 2.26 s (3.45 -> 1.19) to remove a double pause. A master
  rebuild of a 000 file is unsafe: its tail can be appended silence, so a rebuild can pull real
  speech in. The trim was made frame-exactly on the existing file and verified against it at the
  same speech window (Pearson 0.971, identical rms).
- Strict straddle test: NOT RUN for 011-017. There is no onset table for those parts and the
  transcripts cover only p078-p085. Recorded as not run, never as a pass.

## Lane note (appended 2026-12-10)
This manifest began with surahs 010-020. Later lanes are appended below as they complete; the
tables above stay as they were written.

## 030-033 re-cut pass (2026-12-10, مجود, both editions)
| surah | files | seconds (sum gate) | 128k tip | 64k tip |
|---|---|---|---|---|
| 030 Ar-Rum | 61 | 2762.1200 (delta 0.000000) | dbf0984 | 55cdfd6 |
| 031 Luqman | 35 | 1748.7200 (delta 0.000000) | f22d884 | e39bba7 |
| 032 As-Sajdah | 31 | 1264.3050 (delta 0.000000) | 663b3cf | f96eacf |
| 033 Al-Ahzab | 74 | 4317.085 at the re-cut push, 4324.536 after the 033073 replacement | f589af7, then 5cbfe02 (033073) | e0db332, then 5edd7f3 (033073) |

Cut rule: -c copy, frame offset by start_time plus half a frame at the head and minus half a frame
at the tail; total frames against the master expected zero. Lead-in buckets (<=0.05 / <=0.20 /
<=0.50 / >0.50 s) measured on the published files: 030 46/12/1/2 median 0.01; 031 24/9/0/2 median
0.02; 032 23/6/0/2 median 0.02; 033 47/22/2/3 median 0.02. The 000 preludes and the first file of
each later part (boundary heads) sit in the >0.50 bucket and are not defects.

## Exceptions carried (030-033)
- 033 sum gate: 4321.595 -> 4317.085, minus 4.510 s. Composition: 6.050 s of p111 head silence lost
  at the 33:48 seam, less 1.540 s of old-take tail silence gained on the 033047 join. Recorded as a
  named exception to the sum gate, not as a passing gate.
- 033047: rebuilt at 20.660 s (1.148 s splice block + take to 18.040 + 1.540 s of the old 033048
  head). Its head was left untouched; the 0.00 lead on the splice block is deliberate and was not
  recomputed from a silence measurement.
- 033073: published 2026-12-09 short at tail (the take stops on المؤمنين والمؤمنات, missing
  وكان الله غفورا رحيمًا). Replaced 2026-12-10 with the complete take from the earlier repository
  (ahmed-naeenaa-mujawwad/033073.mp3, 39.21 s, 16 kHz source), read end to end: opens on ليعذب
  (the first word of 33:73) and closes on رحيمًا, no صدق الله formula, no extra words. One constant
  gain, -10.15 dB, to sit with its neighbours (source -15.67 LUFS -> -26.27 LUFS; 033071 -26.21,
  033072 -26.31); no compression, no limiting, no dynamic normalisation. The 128k was re-encoded
  from the source at 44.1 kHz stereo (the source is 16 kHz); the 64k was re-encoded from the new
  128k. Decoded samples 1,729,199 in both editions; Info/LAME header kept. Old blobs 128k
  3e10e646, 64k 4a6441dd; new blobs 128k c4890159, 64k 819333d1.
- 033 sum gate after the replacement: 4317.085 - 31.760 (old 033073) + 39.211 (new 033073) =
  4324.536 s, i.e. +2.941 s over the master's 4321.595. The +2.941 is the new take's own
  performance and trailing silence, not published silence of ours; the -4.510 s exception above is
  superseded by it and is kept here as history.

## 018-029 push record, taken from the commits (added 2026-12-10)
Column 3 is the last commit on that surah's files in each repo, read from git history, not the tip
at push time and not reconstructed from memory. File counts are the tree's path counts per surah
and are identical in both editions.

| surah | files | 128k last commit | 64k last commit |
|---|---|---|---|
| 018 Al-Kahf | 111 | 9284939 | d1db9bf |
| 019 Maryam | 99 | 51e4c04 | c7feed0 |
| 020 Ta-Ha | 136 | d872c1e | 83e41d0 |
| 021 Al-Anbiya | 113 | 8206e2e | a58d507 |
| 022 Al-Hajj | 79 | 7b919bf | 933c92b |
| 023 Al-Mu'minun | 119 | 1b39468 | c553412 |
| 024 An-Nur | 65 | c9a1ec3 | 78521f6 |
| 025 Al-Furqan | 78 | 17671c4 | 96c3eca |
| 026 Ash-Shu'ara | 228 | 1913f7c | adb6cf0 |
| 027 An-Naml | 94 | 22cfb59 | 34ccbb2 |
| 028 Al-Qasas | 89 | 3a15071 | c4fa8f8 |
| 029 Al-Ankabut | 70 | fa50883 | f6ade81 |

## Known gaps (not verified, recorded so they are not assumed)
- Wasl/attack seams published unread: at a seam whose pre-silence is under 0.25 s the cut is not
  checked by the dip test and owes a read. Counts of such seams in the published surahs:
  030 18 of 61, 031 10 of 35, 032 9 of 31, 033 29 of 74. These seams are published and unread. They
  are not re-cut; this line is the debt.
- 011-017: the strict straddle test was not run (no onset table for those parts, transcripts cover
  only p078-p085). Recorded as not run, never as a pass.

## Re-cut reverted (2026-12-10, owner ruling, both editions)
The 030-033 onset re-cut pass recorded above was reverted in full. Owner ruling: نعينع stays on
mid-silence placement, exactly as it was before the re-cut. Both editions were restored to the
pre-re-cut bytes and pushed by explicit path, parent ref read first, parent diff 200/200, no
deletions, tree 6349 paths before and after.

| edition | tip | parent | files restored |
|---|---|---|---|
| 128k | b7ee20ce | 7f0133af | 200 |
| 64k | 49b86733 | ea4ae59e | 200 |

Classification before restoring (not a rebuild, not a content change, no third take): 201 changed
paths per edition; 200 are the same take with a shifted boundary (correlation peak 0.989-1.004 at
some lag); 030005 is the long shift (+11.55 s); 033073 is the one real exception and keeps its
replacement blob (128k c4890159, 64k 819333d1) under the separate ruling above. The 64k edition was
classified separately, not assumed to mirror the 128k. The re-cut versions are kept outside the
repositories as a backup and are not published.

Seam walk after the revert, both editions: 030 60 seams, 031 34, 032 30, 033 72; largest seam gap
0.000 s everywhere. Part joins (030 107->108, 031 108->109, 032 109->110, 033 110->111 and
111->112) listed separately. Frame totals run over the master span by a constant 0.065 s per file
(LAME padding) plus 033's extra 7.45 s from the 033073 replacement, so the sum gate is not claimed
as passing.

## Boundary standard in this repository (added 2026-12-10)
نعينع files keep mid-silence placement, as published. The owner's ruling of 2026-12-10 restores
this state, and no 1.000 s rule is applied to any file here.

## 006-009 part-opening prelude census (2026-12-10, مجود, both editions)
Census over every part-opening file of p34-p55: 22 parts, 22 first files, each read for a prelude
inside the file. No part-opening file in 006-009 starts at a part's own 0.000; the earliest is
007189 at 5.500 s and the rest begin 18.2-266.5 s into their part. Every part master's head carries
an isti'adha (about 0.61-5.33 s) and then a basmala (about 11.77-19.2 s). In 21 of the 22 parts the
first file begins after the basmala, in silence, and its first 22 s read as ayah text with no
prelude. 006000, 007000 and 008000 open on the basmala by design; 006000's speech runs 743.5-749.2
in p34 and reads basmala only.

Defect found and repaired: 007189, p47's opener, began at 5.500 s and its first speech was the
basmala at 11.77-17.05 s, with ayah 7:189 starting at 24.80 s. Re-cut to start at the silence
midpoint 20.925 s snapped to a zero crossing (trough -74 dBFS; seam kind: silence). Span
5.500-110.830 -> 20.925-110.831, end boundary unchanged. 105.33 -> 89.906 s; 3,443 frames and
89.905918 s in both editions. The published file opens on هو الذي خلقكم من نفس واحدة and closes on
آتيتنا صالحا لنكونن من الشاكرين.

Re-takes at part heads: eight parts have their first file starting 171-266 s in (p36 183, p37 260,
p38 251, p44 192, p46 255, p48 201, p51 171, p54 266). After the basmala each of those heads
carries a fresh performance of already-covered ayat, waveform match r 0.14-0.33 against the
previous part, so they are not copies. Each head ends exactly on the previous run's last ayah
(6:50, 6:78, 6:100, 7:103, 7:161, 8:17, 9:22, 9:96) and the next file opens the following ayah.
No ayah is missing.

Not claimed for this block: the sum gate over the whole surah and the per-part drift check are
withdrawn and are not claimed as passing. Nothing in this section asserts either of them.

### Census extended to all 160 parts (2026-12-10)
The same screen was run over every part of the recitation, not only 006-009: 160 parts, 160
part-opening files, one file read per part (first 14 s, no prompt, published 128k edition). The
part's opening file is derived from the source's own part title (api.json), which states the surah
and the ayah the part begins at, so the screen needs no part audio. That file is the only one that
can begin inside a prelude: if a part head re-takes ayat already published from the previous part,
the head is dropped and the opening file starts far past any basmala.

Result: no ayah file in the mushaf carries a basmala or an isti'adha at its head. 159 of the 160
part-opening files read as their own ayah text. The single basmala read is 001001, which is ayah 1
of al-Fatiha, where canon makes the basmala the ayah: not a defect. No opening file is silence
only; leads run 0.00 to 6.23 s. The only real instance of this class in the tree was 007189, found
in the 006-009 pass above and repaired. The class was checked everywhere, not sampled.

Three title traps, recorded so a later screen does not read them as defects:
- p002's title reads "الفاتحة من آية 30 إلى 61" and actually means al-Baqara 30, because part 1
  finished al-Fatiha and ran into al-Baqara. An ayah number above the named surah's count rolls
  over to the next surah. 002030 reads ayah text.
- p155's title names no ayah at all: "سورتا الإنسان والمرسلات كاملتان". It opens at 076001, which
  reads ayah text.
- p107 = 030001 returned an empty read on a window from 0.0 s and reads الم from 1.5 s. Empty
  first read, not a defect.

Basmala spans are recorded only for the 22 part heads built in this lane (p34-p55), where the
isti'adha sits at about 0.6-5.3 s and the basmala at about 11.8-19.2 s. No span is given for the
other 138 parts: the screen did not need their part heads and no measurement was taken. The column
is left empty rather than filled from the 22 known parts.

The 006000|006001 seam is wasl, settled by a read and not by a guess: 006000's basmala speech ends
at 749.200 in p34 and 006001 starts at that same instant, so there is no pause between them. The
words either side are the basmala's last word الرحيم closing 006000, and 006001 opening on
الحمد لله الذي خلق السماوات والأرض, ayah 6:1. The rule asks for a read exactly here; the read shows
no lost pause and no basmala inside an ayah file.

64k edition profile, checked 2026-12-10: 26 published 64k files spread from 001001 to 114001 all
report mp3, 44100 Hz, 2 channels, 64000 bps, and every decoded frame count equals its 128k
counterpart. The edition is uniform, so uniformity is the standard here and nothing is re-encoded.

Build-script pins note (2026-12-10): three builders used in this lane, b1.py, b2.py and auto.py,
take their spans from argv and therefore never held per-file pins. Their per-file record is
acct.json, measured on the published files, not on any cut output. A reader who goes looking for
pins in those scripts will not find them because none were ever there. The two builders that do
hold literal pins name their فقرة and shipped commits inside the file: b9.py (009021, 009022) and
rc189.py (007189, with the two pin samples 1004399 and 5319883).

## 097003 repaired: second basmala removed, repeat kept (2026-12-10, both editions)
Defect: 097003 carried a full restart of سورة القدر, a second basmala at 13.93-21.32 s followed by
a repeat of ayat 1-3. Owner ruling: the repeat stays, because a repeat belongs at the end of the
last ayah of its run; the basmala comes out, because a basmala appears only in a 000 file.

Read map of the published (defective) file, identical in both editions, threshold -55 dBFS on the
10 ms envelope:
  2.14- 8.84   ليلة القدر خير من ألف شهر      (ayah 3)
  13.93-21.32  بسم الله الرحمن الرحيم          (the block removed)
  24.27-24.76  breath before the repeat
  25.61-46.76  إنّا أنزلناه في ليلة القدر, then وما أدراك ما ليلة القدر
  52.15-59.19  ليلة القدر خير من ألف شهر       (ayah 3 again)
  59.19-61.64  trailing silence

The cut: samples 605448 to 948911 of the 44.1 kHz decode were removed, that is 13.7290 to 21.5173 s,
snapped to zero crossings and placed 0.20 s inside the silence on each side of the basmala block, so
neither the basmala nor the neighbouring words are clipped and the join sits in silence.

Arithmetic, measured on the bytes and not on a nominal block: old decode 2,718,324 samples =
61.640000 s; new decode 2,374,861 samples = 53.851723 s; removed 343,463 samples = 7.788277 s, which
is exactly 61.640000 - 53.851723. The 128k edition carried the gate: both editions are built from
the same cut of the 128k decode, 2,063 frames each, 44.1 kHz stereo, 128000 and 64000 bps.

Nothing from the recitation was removed. The repeat of ayat 1, 2 and 3 survives in order after the
join and the file still ends on ليلة القدر خير من ألف شهر. Reads on the published file, both
editions: 0-18 s ليلة القدر خير من ألف شهر; 16-34 s إنّا أنزلناه في ليلة القدر وما أدراك; 34-53.9 s
ما ليلة القدر خير من ألف شهر. No basmala remains in the file.

An earlier lane's numbers for this file (61.640 -> 54.377959 s, removed span 7.562 s) are not
reproduced here and are not used: that span did not equal that duration difference. The numbers
above are the ones the bytes produce.

## Correction: 079003 carried a basmala (النازعات 1-3)

Defect: 079003 (52.844989 s) held a full basmala block at 19.32-25.71 s, between the opening
repeat of ayah 3 and the run of ayat 1-3. A basmala belongs only in a 000 file, so the block comes
out; the run and its closing repeat stay, by the same ruling as 097003.

Read map of the published (defective) file, identical in both editions, threshold -45 dB on the
5 ms envelope:
  0.00- 4.53   silence, the file opens in silence
  5.17- 8.92   والسابحات سبحا                      (ayah 3)
  8.92-19.32   silence 10.40 s
 19.32-25.71   بسم الله الرحمن الرحيم              (the block removed)
 25.71-34.48   silence 8.77 s
 34.48-48.30   والنازعات غرقا والناشطات نشطا       (ayat 1 and 2)
 48.81-52.84   والسابحات سبحا                      (ayah 3 again, the closing repeat, kept)

The cut: samples 852,012 to 1,133,811 of the 44.1 kHz decode were removed, that is 19.320000 to
25.710000 s, placed at the block's own speech edges so neither the basmala nor the neighbouring
words are clipped.

Arithmetic, measured on the bytes: old decode 2,330,464 samples = 52.844989 s; new decode
2,048,665 samples = 46.454989 s; removed 281,799 samples = 6.390000 s, which is exactly
52.844989 - 46.454989. Both editions are built from the same cut of the 128k decode: 1,780 frames
each, 44.1 kHz stereo, 128000 and 64000 bps, profile verified on the artifact.

Nothing of the recitation was removed. The run of ayat 1, 2 and 3 and its closing repeat survive in
order. Read on the corrected file: 6.58 والسابحات سابحة; 29.2-39.5 والنازعات غرقا والناشطات نشطا;
43.56 والسابحات سابحة. No basmala remains anywhere in the file.

## Correction: 080 (عبس) - the 1-16 run and 080019 re-cut at mid-silence

Defect: 080011 was effectively empty; 080012 carried ayah 11; 080013 was one 24.7 s block carrying ayat 12-15;
080014 repeated 14; 080015 was a fragment; 080016 carried 15 and 16; 080001 ended on AY2's first word;
080003 ended on AY4's first words; 080006 opened on AY5's last word; 080009 opened on AY8's last word;
080019 opened on all four words of AY18.

Method: this tree places every seam at the MIDPOINT of its pause; the 1.000 s head rule belongs to the other tree
and was not used. Every repaired file was re-cut whole from its part at its two midpoints, so no fresh encode is
spliced onto older audio inside a file. 080016 keeps its published tail splice, because that join is the part
156|157 source boundary (formula 1758.91, air to part 156's end 1765.163, then part 157 7.070-19.900).

Midpoints measured on part 156, -45 dB on the 100 ms envelope, each the middle of its own pause:
  head of 080001 1592.335 (pause 1589.13-1595.54) | 1|2 1601.130 (no pause; midpoint of the -35 dB dip 1601.07-1601.19)
  2|3 1613.805 | 3|4 1629.740 | 4|5 1646.300 | 5|6 1653.495 | 6|7 1665.400 | 7|8 1679.225 | 8|9 1691.215
  9|10 1694.400 | 10|11 1705.005 | 11|12 1718.085 | 12|13 1728.195 | 13|14 1736.865 | 14|15 1745.240 | 15|16 1750.935
Files rewritten (span in seconds of the part): 080001 1592.335-1601.130 (8.795) | 080003 1613.805-1629.740 (15.935) |
080005 1646.300-1653.495 (7.195) | 080006 1653.495-1665.400 (11.905) | 080008 1679.225-1691.215 (11.990) |
080009 1691.215-1694.400 (3.185) | 080010 1694.400-1705.005 (10.605) | 080011 1705.005-1718.085 (13.080) |
080012 1718.085-1728.195 (10.110) | 080013 1728.195-1736.865 (8.670) | 080014 1736.865-1745.240 (8.375) |
080015 1745.240-1750.935 (5.695) | 080016 1750.935-1765.163 + part 157 7.070-19.900 (27.058) |
080019 from part 157 235.250-243.250 (8.000), starting on the first frame of «من نطفة» because the repeated 080:18
runs into 080:19 with no pause; the repeat stays at the tail of 080018, per the owner's ruling.

080002, 080004 and 080007 are not rewritten and their audio is unchanged. Every other surah file is untouched.

Acceptance test, run on the assembled surah (080000 plus all 42 ayah files in order, 551.121 s) and read as one
continuous stream: the ayahs come back in order 1 to 42, each in its own file, with no ayah twice and none missing.
The two repeats in the surah are the ones the owner ruled on: the run repeat inside 080024, and the part 157
re-read whose basmala sits at the tail of 080016 by rule 80.

Both editions are built from the same cuts: 44.1 kHz stereo, 128000 and 64000 bps, profile probed on the artifacts.

## Correction: 033070/033071 seam — 33:71 was split eight words late (2026-12-10, both editions)
Defect: the boundary between 033070 and 033071 sat eight words past the end of 33:70. 033070
carried its own ayah and then 33:71 words 1-8 (يصلح لكم أعمالكم ويغفر لكم ذنوبكم); 033071 opened on
33:71 word 9 (ومن يطع الله ورسوله) behind 6.04 s of digital silence (-74 to -78 dBFS) at its head.

Read of the published (defective) files, whole file, one continuous read:
  033070  يا أيها الذين آمنوا اتقوا الله وقولوا قولا سديدا ... يصلح لكم أعمالكم ويغفر لكم ذنوبكم
  033071  ومن يطع الله ورسوله فقد فاز فوزا عظيما      (canon words 9-14 of 33:71)

The cut: both files re-cut from the full-rate master p112 (audioRef 11545009, 48 kHz stereo), the
master the rest of the tree comes from, measured gain to the published files 0.9500. The boundary is
now at master 1594.2200 s, the join between 33:70's last word (سديدا) and 33:71's first (يصلح).
There is no silence between them, the reciter runs them together, so the cut sits on the word
boundary moved to the nearest zero crossing within 10 ms, not on a silence midpoint.

Arithmetic on the bytes: 033070 69.675 -> 50.430 s, 033071 25.855 -> 45.100 s; pair sum 95.530 s
before and after, so the surah total and the tiling are unchanged. The 6 s of silence that used to
sit at 033071's head now sits inside 033071 between word 8 (ذنوبكم) and word 9 (ومن يطع), where the
master has it. Nothing was trimmed, nothing padded, no other file touched.

Reads on the published files: 033070 opens on يا أيها الذين آمنوا اتقوا الله وقولوا قولا سديدا and
ends on سديدا, with the reciter's own repeat of 33:70 intact; 033071 opens on يصلح لكم أعمالكم
ويغفر لكم ذنوبكم and closes on فوزا عظيما. Commits: 128k e4195b2, 64k c25ab35.

## Correction: 078024|078025 seam moved from the head of ayah 24 to إلا (2026-12-10, both editions)

Defect: 078025 opened a whole ayah early. Its head carried a second rendition of 78:24
(لا يذوقون فيها بردا ولا شرابا) and ran wasl into its own ayah 25, so ayah 24 had two homes and
078025 began on the wrong ayah.

Master: p156, audioRef 11545360, 1765.162667 s, read as one continuous stream over 370-460 s.
Ayah 23 closes on أحقابا; ayah 24 runs 394.1-408.7; a pause to 421.5; then the sheikh's repeat of
ayah 24, 421.5-431.6, running straight into إلا at 431.78; حميما وغساقا to 438.6; ayah 26 from
438.6. The old seam at master 414.350000 (sample 18272835) sat inside that pause, before the
repeat, which is how a duplicate of ayah 24 came to sit at 078025's head.

New seam: master sample 19040882 = 431.766032 s. The two words are joined with no silence. The
only dip between them is 431.755646-431.777596 (22 ms below -45 dB on the 4 ms envelope, 54 ms
below -40 dB, minimum -49.1 dB at 431.7590), the hamza closure at the head of إلا. The cut is that
dip's midpoint, 431.766621, snapped to the nearest zero crossing: -26 samples (-0.59 ms). The
repeat of ayah 24 stays, per the owner's rule, at the tail of 078024.

Both editions are built from the same cuts of the 44.1 kHz decode; the pair's master span is
393.735011-439.064989 s.

| file | span in p156 | frames | duration |
|---|---|---|---|
| 078024 | 393.735011-431.766032 | 1,677,168 | 38.031020 s (was 20.614989) |
| 078025 | 431.766032-439.064989 | 321,884 | 7.298957 s (was 24.714989) |

Pair sum 1,999,052 frames = 45.329977 s in both editions, unchanged to the sample. 078023 still
ends on 393.735011 and 078026 still starts on 439.064989, both exact. No ayah has two homes: 24
only in 078024 (both renditions), 25 only in 078025.

Reads on the published files, both editions, whole file with 0.5 s of silence prepended: 078024
opens on لا يذوقون فيها بردا ولا شرابا, carries the sheikh's repeat, and closes on ولا شرابا;
078025 opens on إلا and closes on وغساقا. Corroborated by two recognisers.

Profile probed on the pushed blobs: mp3, 44100 Hz, 2 channels, 128000 and 64000 bps. Tree 6349
paths before and after; surah 078 still 41 files (078000-078040). Nothing else in either tree was
touched.

Blobs: 128k 078024 063d898f, 078025 b1138f8b; 64k 078024 e7ea55ac, 078025 480a0694. Old blobs
128k b355220e / 206c58ce, 64k 995ff288 / b6d240d5. Commits: 128k 160afa30, 64k 636fdacb.

## Last-file tail convention (2026-12-10)


Owner ruling: the last file of every فقرة ends at the MIDPOINT of the silence between the
ayah's own last voiced frame and the onset of صدق الله العظيم (not the last frame, not the
formula onset). Both numbers are measured on the source part at a fixed -45 dB threshold.

| code | فقرة | ayah last voiced (s) | صدق الله العظيم onset (s) | file end = midpoint (s) |
|---|---|---|---|---|
| 003148 | 11 | 2260.924 | 2262.264 | 2261.594 |
| 003185 | 12 | 2272.440 | 2273.760 | 2273.100 |
| 004018 | 13 | 2295.800 | 2297.520 | 2296.660 |
| 004050 | 14 | 2154.900 | 2156.440 | 2155.670 |
| 004091 | 15 | 2344.968 | 2346.708 | 2345.838 |
| 004126 | 16 | 2164.532 | 2167.272 | 2165.902 |
| 004162 | 17 | 2198.340 | 2201.100 | 2199.720 |
| 005013 | 18 | 2284.160 | 2285.940 | 2285.050 |
| 005047 | 19 | 2442.556 | 2444.556 | 2443.556 |
| 005081 | 20 | 2296.016 | 2297.816 | 2296.916 |

Files re-cut to the midpoint in this commit: 004018, 004050, 004091, 004126, 004162, 005013, 005047, 005081.
003148 and 003185 already ended at their midpoint (2261.594 vs 2261.600, 2273.100 vs 2273.100) and were left untouched.

005013 (فقرة 18) also had a truncation defect: the published file ended at 2283.000, 1.15 s inside the ayah's
own voiced tail (the sustained closing note runs to 2284.160). The re-cut restores it.


## 033070|033071: wasl seam at a zero crossing, and the wasl rule (2026-12-10, both editions)
The seam between 33:70 and 33:71 is wasl: the reciter runs سديدا into يصلح with no pause. Measured on one
decode of p112 (audioRef 11545009, 48 kHz, 1747.754667 s), read from the decoded array and never from a
seeked window:
- At the seam, 1594.2200 s, the 10 ms envelope is -28 dB, and 1593.98-1596.00 is a single continuous
  speech run at -25 to -33 dB with no block below -45 dB. The nearest lower-energy feature is a 100 ms
  dip at 1593.87-1593.97 (minimum -51 dB), which sits inside سديدا's final syllable, the closure before
  its alif madd, 0.25 s before the seam. It is not a gap between the two words.
- Word onsets from the same decode: سديدا 1591.46-1594.24, يصلح 1594.24-1596.92. The seam is 20 ms
  before يصلح's onset and 0.35 ms from the nearest zero crossing.
- Tiling read from the published files: 033070 head 1543.790, tail 1594.220 (50.430 s); 033071 head
  1594.220, tail 1639.320 (45.100 s). Zero gap at the seam, pair sum 95.530 s.

Exception for later head audits: 033071's head carries 0.000 s of silence, because it opens on the
remainder of the same note that closes 033070. This is the wasl rule, not a defect.

Rule for this tree, from the owner's ruling of 2026-12-10: a wasl seam gets the zero crossing nearest the
word boundary, and the manifest states it. Silence is never inserted to satisfy a head rule, because that
would break one continuous sound into two.

## Correction: 080016 carried the formula and a stray basmala (2026-12-10, both editions)

Defect: published 080016 held 80:16 and then, past it, صدق الله العظيم (master 1758.900-1764.680) and, after
the part 156|157 splice, a bare بسم الله الرحمن الرحيم (file 17.94-23.14). Two owner rules broken: the formula
is out everywhere except الناس, and a basmala belongs only in a 000 file. The tail was published under a
reference to "rule 80", which this MANIFEST does not define, so it is not authority for the tail. The tail is
removed and the file re-cut.

Fix: 080016 re-cut whole from p156 (audioRef 11545360, 48 kHz stereo), decoded once to a wav and indexed in
20 ms blocks, no -ss windows. Span master 1750.935-1757.590 (6.655 s). The head is unchanged at 1750.935, the
15|16 midpoint, so 080015 still ends there. The new end is the MIDPOINT of the pause between the ayah's own
last voiced frame and the formula: last voiced 20 ms block ends 1756.280, formula onset 1758.900 (silence to
speech after 2.62 s of silence), midpoint 1757.590, i.e. 1.310 s past the ayah and 1.310 s before the formula.
Level at the cut block -65.8 dBFS RMS; peak over the last 100 ms -55.8 dBFS. The cut sits in silence.

Read whole, one continuous read per file, faster-whisper small, Arabic:
  before  0.00 كرام بررة ... 5.94 صدق 8.60 الله 9.68 العظيم 13.32 | 16.80 بسم الله الرحمن الرحيم 22.58
  after   0.00 كرام بررة ... 5.44   (no formula, no basmala)

Tiling: 080015 untouched, 5.695760 s, still ends at 1750.935. The removed audio was the formula and a basmala
only, so no ayah loses its only home: 80:16 keeps 080016 and 80:17 keeps 080017. Both editions 44.1 kHz stereo,
128000 and 64000 bps, from the same cut.

## Correction: 076/077/094 seams — the next ayah's attack was published at the end of the earlier file (2026-12-10, both editions)

Defect: on each pair below the boundary sat late in the pause, so the next ayah's opening attack (and on
five of them a whole short word with it) was published at the end of the earlier file, and the later file
opened mid-word. The audio is contiguous and nothing is missing; trimming the earlier tail alone would
have deleted that sound, so BOTH files of each pair moved.

Method: both files of each pair re-cut from the part's own single decode (44.1 kHz stereo, HLS playlist
fetched with ffmpeg and decoded once, every number from that one array, no -ss windows), gain 0.950 as the
rest of the tree. The seam is the midpoint of the part's own pause, measured at the relative threshold
(15 dB below the local speech median, floor -60 dB) with the silence run taken to its unclipped extent.

Finding recorded for the next lane that measures boundaries: the seam table's gaps were measured on the
published files, where an ayah's decaying tail counts as speech for up to 1.8 s after the part's own pause
has begun. The pause END agreed with the table's next_onset within 20 ms on every pair, so the onsets were
right and the pause STARTS were wrong. Measuring on the part moved the seam 2.3-5.3 s earlier on five of
the seven pairs and left two (076012, 094005) within 6 ms of the table.

| file | old span (part s) | new span (part s) | old dur | new dur |
|---|---|---|---|---|
| 076012 | 291.360000-313.140000 | 291.360000-312.901565 | 21.779091 | 21.541565 |
| 076013 | 313.140000-332.160000 | 312.901565-332.160000 | 19.020000 | 19.258435 |
| 076016 | 389.960000-411.120249 | 389.960000-406.471474 | 21.159569 | 16.511474 |
| 076017 | 411.120249-428.950000 | 406.471474-428.950000 | 17.830000 | 22.478526 |
| 076018 | 428.950000-452.880000 | 428.950000-447.113492 | 23.929093 | 18.163492 |
| 076019 | 452.880000-474.920000 | 447.113492-474.920000 | 22.040000 | 27.806508 |
| 076027 | 697.950000-731.860000 | 697.950000-729.019524 | 33.909773 | 31.069524 |
| 076028 | 731.860000-762.000000 | 729.019524-758.609274 | 30.139546 | 29.589751 |
| 076029 | 762.000000-794.820000 | 758.609274-794.820000 | 32.820000 | 36.210726 |
| 077013 | 1052.250000-1060.500000 | 1052.250000-1057.784694 | 8.249433 | 5.534694 |
| 077014 | 1060.500000-1072.175011 | 1057.784694-1072.175011 | 11.674558 | 14.390317 |
| 094005 | 1287.440000-1294.851020 | 1287.440000-1294.335057 | 7.411020 | 6.895057 |
| 094006 | 1294.851020-1304.075011 | 1294.335057-1304.075011 | 9.224014 | 9.739955 |

Parts: p155 (audioRef 11545011, 1711.4454 s) for the 076/077 rows, p159 (audioRef 11545358, 1762.7947 s)
for 094005|094006. Every file was located in its part by whole-file correlation at r >= 0.9999 before it
was cut, and the measured gain was 0.94994-0.95009 on every file, i.e. 0.950.

Gates:
- Pair sum unchanged to the sample on all five single pairs and on the 076027|076028|076029 chain (a chain
  cannot hold two pair sums and a fixed middle length at once, so the chain's sum is the one that holds:
  4,271,967 samples before and after; the middle file gives up 24,266 samples to its neighbours).
  076012|076013 1,799,280; 076016|076017 1,719,470; 076018|076019 2,027,277; 077013|077014 878,693;
  094005|094006 733,605; 076027+076028+076029 4,271,967. All unchanged.
- Every written file decodes to exactly its cut length in both editions (44100 Hz, 2 channels, 128000 and
  64000 bps, LAME header kept), e.g. 076012 949,983 and 076017 991,314 samples in both.
- Heads and tails measured on the written files, both editions, at the relative threshold: identical to
  1 ms between the editions (076017 head 4.340, 076019 head 5.453, 076028 head 2.669, 077014 head 2.534,
  094006 head 0.165).
- Nothing outside these thirteen files was touched.

Head note, recorded rather than gated: this tree has no head standard, and the midpoint rule gives the later
file half the pause, so 094006 opens with 0.165 s of lead because its pause is 324 ms. 076013 gets 0.205 s.
The four files whose heads did not move (076012, 076016, 077013, 094005) keep the 0.00-2.08 s heads they
were published with. A 200 ms head gate cannot hold on a pair whose pause is under 0.40 s, and it is not
applied here.

## Note: 076023 and 076029 are the sheikh's repeats, not defects (2026-12-10)

Recorded so that a later audit does not re-open them. 076023 recites its ayah twice with about 4.5 s of
silence between the two passes. 076029 holds 76:29 once with a long internal pause and then repeats its
second half at the end. The rule in this tree is that nothing from the recitation is removed and a repeat
sits at the end of the last ayah of its run, which both satisfy. No audio was touched by this note.

076029 did move in the correction above, but only its head: the seam before it moved to the midpoint of its
pause so the file opens on its own ayah. Its own audio, its internal pause and its closing repeat are
untouched.

## Read record for the batch-1 correction (2026-12-10)

The reads for the thirteen files corrected above, made on the published bytes after that correction. The
reader's working recipe was used: where a clip opened on silence or mid-word the lead was trimmed to 0.30 s,
0.50 s of silence was prepended, the clip was peak-normalised and encoded to mp3. Nine reads cover all five
pairs.

- 076012|076013, join of the two published files: متقین فیہا علی. 76:13 opens the second file on its own ayah.
- 076017 head, read alone: يسقون فيها كاسا كان مزاجها زنجبيلا (76:17), and the trimmed clip gives ويسقون فيها
  كأسا كان مزا. The seam is the end of 76:16 and 076017 opens on its own ayah.
- 076019 head: ويطوف عليهم ولدان مخل. 76:19 opens on its own ayah.
- 076027|076028, join: نحن خلقنا. 76:28 opens the second file on its own ayah.
- 076028 head, 9 s: نحن خلقناهم وشددنا, i.e. 076028 carries the whole of 76:28 including its opening word.
- 076029 head, 12 s: إن هذه تذكرة. 76:29 opens on its own ayah.
- 077014 head: وما أدراك ما يوم, and on a longer clip وما أدراك ما يوم الفصل (77:14).
- 094005 whole file: فان مع العسر. It opens on 94:5.
- 094006 whole file, 0.50 s of silence prepended: ان مع العسر یسرا only. 094006 opens on 94:6 and does not
  repeat 94:5, so this seam is correct as cut.

Nothing in this note changed any audio. It records reads, not cuts, and no seam in this batch is left unread.

## The thirteen short-gap rows examined, one seam cut (2026-12-10, both editions)

The thirteen rows held back from the batch-1 correction were measured against their parts. Twelve are not seam
defects. One is. This section records the closures as well as the cut, so that a later reader can see the list
was answered rather than left open.

### Twelve rows closed as not defects, no audio touched

Each of these files was read on its published bytes and ends on its own ayah's last word, so there is no pause
to move to and nothing bled into it: 075017 on وقرآنه at 3.24 of 3.39 s; 079017 on طغى at 11.20 of 11.28 s;
084018 on اتسق at 4.94 of 4.96 s; 093003 on قلى at 7.08 of 7.10 s; 104007 on الأفئدة at 8.12 of 8.59 s;
088014 on موضوعة at 6.72 of 7.39 s. 081016, 081017, 084017, 088004, 088015 and 102001 belong to the same
class: the quiet stretches that made them look defective sit inside words, which is the click artefact in its
other direction. None of the twelve was re-cut and none was re-encoded.

### One seam was defective: 085015|085016 re-cut at the part

Defect: 085015 (5.250000 s) ended 0.63 s past its own last word. ذو العرش المجيد ends at 4.545 s of the file,
4.620-5.220 s is the opening of 85:16, and 085016's own head carried nothing of it. So the earlier file held
the next ayah's opening, the defect class corrected seven times in batch 1.

Measured on the single decode of p158 (audioRef 11545049): 085015 starts at part sample 27,037,710
(613.100000 s, r 0.999987 against the published file, and it is exactly 085016's measured start of 27,269,235
minus 085015's published length, so the chain and the correlation agree to the sample). The envelope at the
relative threshold (local speech median 61.2 dB, threshold 46.2 dB) shows المجيد's last voiced block at
4.545 s, a dip from 4.550 to 4.620 s, and 85:16's onset at 4.620 s. The cut is the midpoint of that dip,
4.585 s, snapped to the mp3 frame grid of 1,152 samples, which is 4.571429 s of the file, part sample
27,239,310. The parent instruction gave 4.620 s for the same point; the part's own envelope puts the word end
60 ms earlier, and the part wins by the 50 ms rule. The cut sits 48 ms before 85:16's onset, so the onset is
whole in 085016.

Numbers:

| file | part span (s) | old samples | new samples | old dur | new dur |
| --- | --- | --- | --- | --- | --- |
| 085015 | 613.100000-617.671429 | 231,525 | 201,600 | 5.250000 | 4.571429 |
| 085016 | 617.671429-628.910000 | 465,696 | 495,621 | 10.560000 | 11.238571 |

Pair sum 697,221 samples before and after, unchanged. Both files re-cut from the part decode at gain 0.95 and
encoded 128k and 64k from the same cut; each decodes to exactly its cut length in both editions.

Reads on the new bytes: 085015 whole reads ذو العرش المجيد, i.e. it now ends on its own ayah's last word.
085016 whole reads فعال لما يريد, the close of 85:16, so 85:16 is now wholly inside 085016. The carried
opening at 085016's head was not transcribed by the reader in three attempts (whole file, first 3 s, and the
part region 3.9-10.5 s), so the word-level half of that check is not in hand; what is established is that the
material is at 085016's head, that 085015 ends on المجيد, and that the pair sum is exact. Nothing was lost:
the pair is contiguous in the part and only the boundary moved.

### 102001|102002 not touched

The chain did not resolve it. Both files failed to correlate against my p160 decode (r 0.071 and 0.049), so
there is no anchor in that part I trust, and the pair is left as published until the part is re-decoded and
checked against audioRef 11545344.

### Correction: 102001|102002 did anchor, and the pair is contiguous (2026-12-10, both editions)

The paragraph above records that both files failed to correlate against the p160 decode. That was my search,
not the audio. A targeted scan of p160 (audioRef 11545344) finds both files exactly:

- 102001 starts at part sample 31,718,484 = 719.240000 s, r 0.999813 against the published file, and every
  0.25 s window of the file returns r 1.000.
- 102002 starts at part sample 32,133,130 = 728.642404 s, r 0.999990, every 0.5 s window r 1.000. That is
  exactly 102001's start plus its published length of 414,646 samples, so the pair is contiguous to the
  sample: no gap, no overlap, no lost audio, and the chain and the correlation agree.

What is open is placement, not contiguity. The audit lane's pause is 728.970-729.460 with midpoint 729.215, so
the published seam at 728.642404 sits 0.3276 s before the pause begins and 0.5726 s before its midpoint, which
would put the whole pause and 0.33 s of the preceding audio in 102002's lead. Measured on the part at this
tree's relative threshold (local speech median 61.4 dB, threshold 46.4 dB) the stretch 728.980-730.880 does
not register as silence at all: it sits at 47-48 dB, one to two dB above the threshold. So the absolute -45 dB
rule calls it a pause and the relative rule does not, and the pair is left exactly as published until the
owner's tree-wide placement decision covers it.

## Basmala blocks removed from three ayah files (2026-12-10, both editions)

A screen for basmala audio sitting inside ayah files returned six candidates. Each surah's 000 file was read
first: 052000, 075000, 078000 and 012000 all carry the basmala, so a basmala inside an ayah file of those
surahs is a duplicate and comes out. Blocks were measured on the 20 ms envelope at the relative threshold and
each sits in silence on both sides, so the cut is placed 0.20 s inside that silence on each side and neither
the block nor a neighbouring word is clipped. The pattern is the one used for 079003 and 097003.

| file | block removed (s) | cut span (s) | old dur | new dur |
| --- | --- | --- | --- | --- |
| 075040 | 20.755-29.610 | 20.555-29.810 | 37.130000 | 27.880000 |
| 012108 | 62.925-67.730 | 62.725-67.930 | 126.450454 | 121.250454 |
| 078003 | 19.025-26.645 | 18.825-26.845 | 58.675011 | 50.655011 |

Reads before the cut, on the published bytes: 075040 opens on أليس ذلك بقادر على أن (75:40); 012108 on قل هذه
سبيلي ادعو الى (12:108); 078003 opens on الذي هم فيه مختلفون and its whole-file read is "الذي هم فيه مختلفون
بسم الله الرحمن الرحيم عما يتساءلون عن النبأ العظيم الذي هم فيه مختلفون", i.e. 78:3, then the basmala, then a
restart of the surah from 78:1. The basmala block alone was removed; the restart stays, because a repeat sits
at the end of the last ayah of its run.

Reads after the cut: 075040 whole file reads أليس ذلك بقادر على أن يحيي الموتى, the complete ayah with no
basmala. 012108 and 078003 read on their heads as before the cut, with the basmala gone from the join region.
Every written file decodes to exactly its cut length in both editions (1,229,288; 5,346,924; 2,233,886
samples).

Held, not cut:
- 052007. Its block, 26.470-32.410 s, is not a bare basmala: the read is "بسم الله الرحمن الرحيم والطور و",
  so the basmala runs into the opening of a restart of الطور with no silence between them. Removing the block
  would take recitation with it and cutting inside continuous speech needs a boundary decision, so the file is
  untouched pending that decision.
- 077005. The whole file reads as the basmala, which suggests a stray file rather than a misplaced block;
  investigated and left alone.
- 080016. Already repaired in this manifest: the file is 6.655011 s and reads كرام بررة, with the formula and
  the stray basmala tail removed. The screen's 17.94-23.14 s block refers to the version before that repair, so
  nothing was done to it.

### 052007: the wasl basmala cut (2026-12-10, both editions)

052007's block is not a bare basmala. The read is "بسم الله الرحمن الرحيم والطور و", so the basmala runs
straight into the opening of a restart of الطور with no silence between them, and the boundary is a word
boundary. Measured on the envelope of the file's own decode at 5 ms blocks (local median -29.8 dB, threshold
-44.8 dB): the speech of الرحيم falls away at 30.775 s, the dip runs 30.780-30.950 s at -35 to -42 dB, which
is 12 dB below the surrounding speech, and والطور's first voiced frame is at 30.955 s. The cut is the midpoint
of that dip, 30.865 s. This is a wasl cut with no silence between the block and the restart, and it is
recorded as such.

The cut runs from 26.270 s, 0.20 s inside the leading silence, to 30.865 s, so neither the preceding ayah nor
the restart is clipped. 052007 goes from 75.655011 s to 71.060023 s, 3,336,386 to 3,133,747 samples, identical
in both editions. The restart of الطور stays, because a repeat stays.

Boundary caveat: the boundary comes from the envelope, not from a forced alignment, because no aligner is
available in this workspace. The dip is 180 ms wide and 12 dB deep, so the midpoint is unambiguous to within a
few milliseconds, but it is an envelope measurement and not an alignment.

### 077005 is a sourcing error, not a cut error (nothing changed)

The file's audio is not in the parts that carry سورة المرسلات. Correlation of the whole published file against
each part's decode, best candidate refined at full rate: p155 r 0.037, p156 r 0.031, p154 r 0.102. A correct
match on this tree reads 0.9999, so there is no position in those three parts that holds this file.

The reads agree with that. The whole file returns the basmala, and a window from 14.0 s returns "فلم وثائقي عن
ذكرى", which is not Quranic text at all and reads like speech recognition landing on non-recitation audio.

So the file cannot be repaired by cutting: it has to be re-sourced from the part that carries 77:5, at the
position where that ayah sits, and then cut by this tree's rule. It is left untouched until that is decided.

### 077005 cut back to its own ayah (2026-12-10, both editions)

The previous 077005 was 59.110 s and held three things in a row: 77:5 on its own, "فالملقيات ذكرا",
from 2.340 to 7.671 s; then a basmala, 15.223 to 21.86 s; then a second run of 77:1 through 77:5 from a
different take, 29.64 to 59.110 s. The silence between the first block and the basmala is 7.5 s and between
the basmala and the run is 7.8 s, so this was two recitations stitched, not a repeat and not a misplaced block.

The reads, in order, on the file's own decode at 10 ms blocks (local speech median -33.6 dB, threshold
-48.6 dB, floor -60 dB):

    2.340 -  7.671   فالملقيات ذكرا                       77:5
   15.223 - 21.860   بسم الله الرحمن الرحيم                basmala
   29.64  - 31.92    والمُرسلاتِ عُرفًا                    77:1
   32.08  - 38.18    فالعاصفاتِ عَصفًا                     77:2
   38.73  - 47.60    فالناشرات نشرا                        77:3
   47.60  - 53.00    فالفارقات فرقا                        77:4
   53.80  - 59.110   فالملقيات ذكرى                        77:5, second take

The second run is faster than this tree's own files: 77:1 and 77:2 together take 8.56 s there, while 077001
alone is 9.54 s in this tree, so the two halves did not come from the same recording. There is no
صدق الله العظيم anywhere in the old file, so its tail was not a فقرة end either.

The cut: the last voiced frame of 77:5 ends at 7.671 s, the basmala's first onset is at 15.223 s, and the
midpoint of that pause is 11.446984 s. The cut is placed at the frame grid point nearest it, 504,576 samples
= 11.441633 s, which is 5.351 ms before the midpoint, 3.770635 s after the last voiced frame and 3.781361 s
before the basmala. The level across the 100 ms around the cut is -73.5 dB, the floor of the pause, so no
voiced audio is removed and the head is untouched: the file still opens at 0 with its 2.340 s lead.

Both editions are now 504,576 samples, 11.441633 s, from 2,606,751 samples, 59.110000 s. The 128k edition is
a frame splice, not a re-encode: the kept 439 MPEG frames are the published frames byte for byte, with the
Xing/Info frame's frame count, byte count, TOC and Lavc delay/padding rewritten so the stream decodes to
exactly 504,576 samples. Its decoded audio is bit-identical to the published audio over those samples, checked
sample by sample. The 64k edition is re-encoded at 64k from that same PCM. Both decode to exactly 504,576
samples, and both read back "فالملقيات ذكرا" and nothing else, opening on it and ending on ذكرا.

The removed audio was not part of this surah's run in this tree. 077000, 077001, 077002, 077003, 077004 and
077006 are untouched: they read correctly and in the right order. Where 077000-077006 came from is still
unidentified, since no part correlates with them, and that is a question for the owner, not evidence that
they are wrong.

This supersedes the section "077005 is a sourcing error, not a cut error" above. That section concluded from a
whole-file read, which returned the basmala, and from a failed correlation against p154, p155 and p156, that
the file could not be repaired by cutting. The whole-file read was returning the basmala because the basmala
sits in the middle of the file, not because the file was one; read in windows, the file's own 77:5 is at the
head, complete and correct. The part correlation still fails, and the source of that head is still
unidentified, but the ayah the file is named for is present, so the repair is a cut at the seam.

### 044017 | 044018: the seam sat one ayah-word early, moved to the mid-pause (2026-12-10, both editions)

The published pair was split inside 44:17's last words. 044017 was 17.265011 s, 761,387 samples, and stopped
at full speech level on رسول, so 44:17 was short its كريم. 044018 was 39.295011 s, 1,732,910 samples, and opened
with a repeat of رسول كريم before it reached 44:18.

Measured on the published bytes, both editions identical, at 1 ms blocks on the file's own decode (speech
median -28.01 dB, threshold -43.01 dB, floor -60 dB):

    044017   0.000 -  4.410  room tone, then one continuous speech run 4.950 - 17.260 that stops mid-utterance
    044018   0.000 -  4.980  رسول كريم, the repeat
             4.980 - 12.190  pause
            12.190 - 22.320  أن أدوا إلي عباد الله, 44:18 first clause
            22.320 - 27.410  pause
            27.410 - 35.780  إني لكم رسول أمين, 44:18 second clause
            35.780 - 39.295  trailing silence

So the 39.295 s is not a late cut and holds no later ayah: 44:18 is complete inside it, 44:19 is complete in
044019, and 15.8 s of the file is silence. A repeat stays, so the repeat was not removed; it moved back to the
file that owns its ayah.

The head is new audio, not a copy of 044017's tail. Best correlation of 044017's last words against 044018's
opening, and back again, at five template lengths each: r 0.14 to 0.34, with no peak. The two رسول are two
different recitations of the same word, so nothing could be joined by matching audio and the boundary had to be
moved by measurement.

Cut point. The pause runs from the last voiced frame at 4.980 s to the onset of أن أدوا at 12.190 s, and the
tree places a seam at the midpoint of its pause, which here is 8.585 s. The tree's own lead distribution,
measured on 212 files sampled every thirtieth file across the tree (first sample to first speech, same
threshold): p10 0.070 s, p25 2.627, p50 3.730, p75 4.793, p90 6.093, mean 3.580, with 11.3% at or under 0.10 s
(the wasl pairs) and 58.5% between 2.50 and 5.00 s. So this tree does not use a small fixed lead, and it does
not use the 1.000 s rule of the عبد الباسط tree; its lead is half the pause it sits in. The midpoint here gives
a lead of 3.478 s, inside the dominant band and close to the median.

Placed on the MPEG frame grid, 1,152 samples, nearest the midpoint: decoded sample 384,192 = 8.711837 s of
044018, which is frame 334 of that file. That is 3.478 s before the onset of أن أدوا and 3.732 s after the last
voiced frame of the repeat.

Result, both editions, sample exact:

    044017  761,387 + 384,192 = 1,145,579 samples = 25.976848 s   (was 17.265011 s)
    044018  1,732,910 - 384,192 = 1,348,718 samples = 30.583175 s (was 39.295011 s)
    pair sum 2,494,297 samples = 56.560023 s, unchanged

Both editions are frame splices, not re-encodes. 044017 keeps all 662 of its own MPEG frames byte for byte and
takes 044018's frames 0 to 333 after them, with the Xing/Info frame rewritten: 996 frames, delay 576, padding
1,237, so it decodes to exactly 1,145,579 samples. 044018 keeps its own frames 334 to 1505, 1,172 frames, with
delay 0 because the priming frame went to 044017, and its own padding 1,426, so it decodes to exactly
1,348,718. Decoded and compared: 044017's first 761,387 samples are bit-identical to the old 044017, and the
appended block carries the old 044018 audio from its first sample, aligned at offset 1,237, matching for
382,955 samples.

Two artifacts of splicing, both stated rather than hidden. The join inserts 1,237 samples, 28 ms, of encoder
flush and priming between 044017's last word and the repeat's رسول; they sit in the pause and are near-silence.
And the last 1,237 samples of 044018's head, which are silence, are trimmed so the pair sum stays exact, which
leaves a 28 ms hole in a 7 s pause. The new 044018's first 1,960 samples (128k) and 3,631 samples (64k) differ
from the old file's audio by up to -47 dBFS peak because its first frame now decodes without the previous
frames' bit reservoir; that region is room tone at -52 dB RMS.

Reads on the published result. 044017 now ends on رسول كريم, كريم being its last word at 19.4-22.6 s, and
nothing follows it but silence to 25.976848. 044018 opens on أن أدوا إلي عباد at 3.478 s and still ends on
أمين. 044019 untouched.

No word was removed from the recitation: the repeat of رسول كريم moved from the head of 044018 to the tail of
044017, which is where this tree puts a repeat of a run.

### The five rows with no onset inside the file: all clean, nothing cut (2026-12-10, no audio changed)

The seam list carried twenty rows with an onset inside the last 700 ms and five with none: 078023, 078034,
079020, 079023, 104001. Those five were the residue of the list and are answered here, so a later reader can
see they were examined rather than skipped.

All five end at full speech level, with 40 to 65 ms of audio left after the last voiced block, and their
successors open immediately, at 0.04 to 0.09 s. That is the wasl shape, not the defect shape, and there is no
pause to move a boundary into.

Read on the published bytes:

    078023  whole file: لابثين فيها احقابا            78:23 complete, ends on أحقابا
    078034  tail: دهاقا                                78:34 complete
    079020  tail: الآية الكبرى                         79:20 complete
    079023  tail: فحشر فنادى                           79:23 complete
    104001  tail: لكل همزة لمزة                        104:1 complete

Their successors open on their own ayat, read on the published bytes: 078024 on لا يذوقون فيها, 078035 on
لا يسمعون, 079021 on فكذب وعصى, 079024 on فقال أنا ربكم, 104002 on الذي جمع مالا.

Checked for duplication as well, since a file can end on its own ayah and still repeat its successor's opening:
the last 1.0 to 1.6 s of each file correlated against the first 6 s of its successor, and the successor's first
1.6 s against the whole of the earlier file. Best r 0.10 to 0.24 with no peak in either direction, so no audio
is shared across any of the five boundaries.

078023 needed the whole-file read: three windowed reads of its tail returned non-Arabic or wrong output
(आह आह आह twice, then اقرأ), which is the reader failing on this stretch rather than a second phrase in the
file. The whole 9.46 s reads the complete ayah in one pass.

No file was cut, re-encoded or touched in this pass. With these five, every row of the 25-row seam list has an
answer: seven were re-cut in batch 1, one more (085015|085016) in the section above, twelve closed as not
defects, and these five closed the same way.

### 050011 | 050012: a boundary dropped into an intra-ayah pause (2026-12-10, both editions)

This is not a lost phrase and not a repeat. The boundary between the two files was placed in a pause that sits
inside 50:11, as if the ayah had ended at ميتا, and the rest of the ayah went to the next file.

What the two files hold, measured at 1 ms blocks on the published 128k decode (local speech median -15 dB,
floor -60 dB; 050011 median -32.16, threshold -47.16; 050012 median -31.01, threshold -46.01):

    050011   1.574 -  7.775  first voiced run
            11.192 - 19.659  second voiced run, ends on ميتا
            19.659 - 22.205  2.546 s of silence, then the file ends
    050012    0.000 -  2.293  silence
             2.293 -  8.417  كذلك الخروج, 50:11's last two words
             8.417 - 12.917  4.500 s of silence
            12.917 - 27.178  50:12 complete, ends on ثمود
            27.178 - 28.840  trailing silence

Two voiced runs in 050011, with a 3.4 s pause between them at 7.775-11.192, which is why a file of 22.2 s
holds an ayah that still ends two words short: the reciter's long internal pause before رزقا للعباد sits
inside the file, and the pause he took after ميتا looks the same.

The published boundary was already at the midpoint of the ميتا to كذلك pause: 2.546 s of silence at the end of
050011 against 2.293 s at the head of 050012, a 4.839 s pause split within a quarter second of its middle. That
is this tree's own placement, correctly applied to the wrong pause. It also settles the two questions that
mattered: nothing was lost from the master's reading, because the pair is contiguous across that boundary and
the phrase appears once in the two files, not twice; and the reciter did not repeat it, because a repeat would
put the phrase in both files. Correlations agree that the head of 050012 is not a copy of anything in 050011:
best r 0.28 in either direction, no peak.

Caveat on that: it is inferred, not proved against the source. There is no part-to-surah map for سورة ق in this
repository and the part decodes here cover surahs 74 to 102 only. The inference rests on the mid-pause split
and on there being no recorded deletion for 050. If a part for سورة ق is ever decoded, prove it then and record
that it was inferred until that day.

The cut: the pause to use is الخروج to 50:12, 8.417 to 12.917, midpoint 10.667000 s. The MPEG frame grid in this
file's decoded timeline is offset by the 576-sample encoder delay, so a frame boundary falls at decoded samples
congruent to 576 modulo 1,152, and 470,016 is not one of them. The nearest boundaries are 469,440 (22.1 ms
before the midpoint) and 470,592 (4.0 ms after it). The cut is 470,592 samples = 10.671020 s, frame 409 of
050012, 2.246 s after الخروج's last voiced frame and 2.246 s before 50:12's onset, at -72.9 dB.

That lead of 2.246 s is half of a 4.5 s pause. It sits just under the band that holds most files in this tree
only because those files sit in pauses near 7.5 s, whose half is 3.7 s; the rule gives this lead, taste did not.

Result, both editions, sample exact:

    050011   979,247 + 470,592 = 1,449,839 samples = 32.876168 s  (was 22.205147 s)
    050012  1,271,855 - 470,592 = 801,263 samples = 18.169229 s  (was 28.840249 s)
    pair sum 2,251,102 samples = 51.045397 s, unchanged

Both editions are frame splices, not re-encodes. 050011 keeps its 852 frames byte for byte and takes 050012's
frames 0 to 408, 1,261 frames with delay 576 and padding 2,257, so it decodes to exactly 1,449,839 samples.
050012 keeps its frames 409 to 1105, 697 frames, delay 0 because its priming frame went to 050011, and its own
padding 1,681, so it decodes to exactly 801,263. Verified: 050011's first 979,247 samples are bit-identical to
the old file, and the appended block carries 050012's audio from its first sample at offset 2,257, matching for
468,335 samples.

Artifacts of the splice, stated as on 044: the join inserts 2,257 samples, 51 ms, of encoder flush and priming
between ميتا and كذلك, both near-silence inside a 4.8 s pause; the last 2,257 samples of 050012's head, which
are silence, are trimmed so the pair sum stays exact; and the new 050012's first 1,774 samples (128k) and 644
samples (64k) differ from the old audio by at most 23 and 22 of 32,768, because its first frame now decodes
without the previous frames' bit reservoir. That region is room tone at -73 dB.

Reads on the published result: 050011 ends on كذلك الخروج in both editions, so 50:11 is complete through
الخروج; 050012 opens on كذبت قبلهم قوم نوح and its whole 18.169229 s reads كذبت قبلهم قوم نوح وأصحاب الرس وثمود,
so 50:12 is whole and ends on ثمود.

### Three boundaries dropped into intra-ayah word gaps: 052011|052012, 052022|052023, 053039|053040 (2026-12-11, both editions)

Three seams in سورة الطور and سورة النجم sat inside a word rather than between two. In each the earlier file
ended mid-phrase and the next file opened on the tail of a word, so the head of the successor reads as a
fragment. All three are the same fault as 050: a boundary placed on a pause inside an ayah instead of on the
pause that ends one. Each was moved to the end of the word that was being cut.

Measured at 1 ms blocks on the published decode, local speech median -15 dB with a -60 dB floor, absolute
levels given at each boundary.

    052011|052012
    old  052011  1,106,910 samples = 25.100000 s, voiced to its last sample
         052012    728,312 samples = 16.515011 s, 57 ms of silence at its head
         medians -30.73 and -31.17, thresholds -45.73 and -46.17
    The published boundary fell 2.1 s into 052012, so للمكذبين, 52:11's last word, sat at the head of the
    successor and 052011 ended on ويل. In 052012 the word ends at 2.100-2.112 s, the ل of الذين begins at
    2.112-2.118, and there is no sub-threshold block anywhere in 1.85-2.90: the two words are separated by a
    10 ms gap and nothing that measures as a pause.
    cut 92,736 samples = 2.102449 s, in the gap after the word and before الذين
    052011  1,106,910 +  92,736 = 1,199,646 = 27.202857 s
    052012    728,312 -  92,736 =   635,576 = 14.412154 s
    pair sum 1,835,222 samples = 41.615011 s, unchanged
    boundary basis: the 10 ms grid point nearest the aligner's word end. No acoustic pause marks this seam,
    so the placement is the aligner's, not a measured silence.
    level either side of the new boundary: -35.1 dB then -29.7 dB

    052022|052023
    old  052022  1,995,966 samples = 45.260000 s
         052023  1,047,816 samples = 23.760000 s, 106 ms of silence at its head
         medians -31.07 and -26.30, thresholds -46.07 and -41.30
    The boundary fell 1.78 s into 052023 inside يشتهون, the last word of 52:22, and 052022 ended inside the
    same word. In 052023 the word ends at 1.780 s; one 1 ms block, 1.781-1.782, sits at -43.3 dB under the
    -41.30 threshold; يتنازعون begins at 1.799-1.812. The gap is about 17 ms.
    cut 78,912 samples = 1.789388 s
    052022  1,995,966 + 78,912 = 2,074,878 = 47.049388 s
    052023  1,047,816 - 78,912 =   968,904 = 21.970612 s
    pair sum 3,043,782 samples = 69.020000 s, unchanged
    boundary basis: the 10 ms grid point inside a 17 ms word gap whose only silence is a single 1 ms block at
    -43.3 dB. That is the aligner's word end, not an acoustic pause.
    level either side of the new boundary: -29.1 dB then -28.9 dB

    053039|053040
    old  053039    593,145 samples = 13.450000 s
         053040    322,371 samples = 7.310000 s, 60 ms of head noise then speech
         medians -28.44 and -30.55, thresholds -43.44 and -45.55
    The boundary fell 1.68 s into 053040 inside سعى, which is why the head of the successor read as a garbled
    fragment: it began on the second half of a word. 053039 holds -24 to -28 dB to 13.24 s and then decays
    180 ms to -50.9 dB.
    There is no acoustic marker at this seam. Between 1.55 and 1.85 s in 053040 the level bottoms at -22 to
    -37 dB and spectral flux stays at 0.06-0.16; nothing in the audio separates the two words.
    cut 74,304 samples = 1.684898 s
    053039    593,145 + 74,304 =   667,449 = 15.134898 s
    053040    322,371 - 74,304 =   248,067 =  5.625102 s
    pair sum 915,516 samples = 20.760000 s, unchanged
    boundary basis: stated plainly, this boundary is the aligner's, not an acoustic one. There is no pause
    here to place it on and none was invented; the cut is the frame-grid point nearest the word boundary the
    alignment gives.
    level either side of the new boundary: -27.8 dB then -28.1 dB

The decaying tail at the end of 053039 is the reciter's, not the encoder's. Its last 100 ms sit 13.3 dB below
the 100 ms before it, where files in this tree that end in silence sit at -67 to -72 dB. He lets the last
letter of سعى fall away and stops. That decay is what made the published head of 053040 look like a fade into
nothing: the audio on both sides was one word, and the word is now whole at the end of 053039.

Cut samples against the approved ones, all on the frame grid: 052012 +126 samples (2.9 ms), 052023 +414
(9.4 ms), 053040 +216 (4.9 ms). A requested sample lands on a frame boundary only by accident; the grid in
the 128k edition is decoded samples congruent to 576 modulo 1,152, and 64k is cut on the same grid.

Both editions are frame splices of their own frames, not re-encodes and not a transcode of each other. Each
keeps its published frames byte for byte and takes the successor's frames up to the cut, with the Xing/Info
frame count, byte count, TOC and Lavc delay and padding rewritten. Both editions therefore land on identical
sample counts. Verified on each: the pair sum is exact to the sample; the head file's published prefix is
bit-identical to the old file; and the truncated file's first samples match the old audio to within 1,216,
2,045 and 3,690 of 32,768 respectively, which is its first frame decoding without the previous frames' bit
reservoir.

Artifacts of the splices, stated as on 044 and 050: the join inserts encoder flush and priming between the two
words, 1,314, 1,602 and 1,287 samples at the head of each append, which shows as a level dip of 8 to 13 dB in
a single 10 ms block at the join, inside a word gap of 10 to 17 ms; and the corresponding 1,480, 1,080 and
765 samples of silence are trimmed from the head of each successor so the pair sums stay exact.

Reads on the published result, both editions. 052011 now ends on للمكذبين in both, so 52:11 is complete
through its last word; 052012 opens on الذين هم في خوض يلعبون, 52:12 whole. Joined across the seam the pair
reads مكذبين الذين هم في: one للمكذبين, one الذين, nothing repeated. 052022 now ends on ما يشتهون in both,
52:22 complete; 052023 opens on يتنازعون فيها كأسا, so 52:23 begins at its first word. 053039 ends on
إلا ما سعى, read joined with its successor as عسى وان سعيه (128k) and فان سعيه (64k), and 053040 opens on
وأن سعيه سوف in both editions: one سعى, one سعيه, no repeat.

Two reads did not come back and are recorded as unread rather than as evidence: a standalone clip of 052012's
head at 128k (the 64k whole-file read and the joined read both give الذين هم في خوض يلعبون, and the two
editions are spliced at the same sample), and the joined clip of 052022|052023, which the reader returned as
no speech six times in both editions even though each side reads correctly on its own. 052023's head read
يتنازعون فيها كأسا at 128k only after a 6 dB boost, and the 053039 tail read only inside the joined clip.

### هود 011: the three أولئك seams checked and clean, two pauses left off-centre (2026-12-11, both editions)

Three seams were reported as splitting أولئك across the boundary at the head of 11:16, 11:20 and 11:21:
011015|011016, 011019|011020 and 011020|011021. Measured and read on the published bytes of both editions,
all three are already correct in this tree. Nothing was cut and no audio changed in either edition.

    011015 ends on لا يبخسون, 11:15's last word, then 10.891 s of silence to 40.930000 s
    011016 opens on أولئك الذين ليس لهم في, 11:16 from its first word, in both editions
    011019 ends on كافرون, 11:19's last word, then 5.288 s of silence
    011020 opens on أولئك لم يكونوا معجزين, in both editions
    011020 ends on يبصرون, 11:20's last word, then 9.668 s of silence
    011021 opens on أولئك الذين خسروا, in both editions

The whole word sits at the head of each successor and no fragment of it sits in any predecessor's tail, so
there is nothing to move. Measured at 1 ms blocks on the 128k decode, local speech median -15 dB with the
-60 dB floor: 011015 median -33.17, threshold -48.17; 011016 -30.28 / -45.28; 011019 -33.92 / -48.92;
011020 -34.86 / -49.86; 011021 -37.42 / -52.42. The tails carry no voiced block above -52.7, -47.9 and
-52.2 dB respectively from the end of speech to the end of file.

Two of these three pauses are not centred, and they are recorded here as they stand rather than re-cut:

    011015|011016   pause 13.209 s, split 10.891 s at the tail of 011015 and 2.318 s at the head of 011016, 82/18
    011019|011020   pause 12.376 s, split 5.288 s and 7.088 s, 43/57
    011020|011021   pause 11.869 s, split 9.668 s and 2.201 s, 81/19

The first and third sit 4.3 s and 3.7 s off the midpoint this tree uses elsewhere. Every sample on both sides
of each of those boundaries is silence, so no word is affected in either file. They are left as published:
re-centring is a change of appearance with no recitation behind it, and a cut is a real risk taken for no
gain. A later reader should not read this note as a seam that was missed, and should not read the 43/57 pair
as the rule, which it is not.

### 040071 | 040072: the successor opened on the previous ayah's last word (2026-12-11, both editions)

040072 began with a word that is not its own. Its first voiced sound, at 3.285 s after 3.285 s of head
silence, reads يسحبون, and يسحبون is the last word of 40:71, already complete at the end of 040071. 40:72
opens فِى الْحَمِيمِ ثُمَّ فِى النَّارِ يُسْجَرُونَ, so nothing of 40:72 is missing from the head; the file
carried one extra word of the ayah before it.

It is the reciter's re-take, not duplicated audio: the correlation of 040071's tail, 18.30-21.45 s, against
040072's head gives best r 0.038 at any lag up to 3 s. He said the word again to cross the ayah boundary,
the same shape as the رسول كريم repeat in the 044017|044018 fix, where the repeat was moved to the end of the
earlier file. It is kept, not removed, and placed the same way.

Measured at 1 ms blocks, local speech median -15 dB with the -60 dB floor:

    040071   25.010000 s, median -24.78, threshold -39.78
             3.114 - 13.460  إذ الأغلال في أعناقهم والسلاسل
             13.460 - 18.440  4.98 s pause inside the ayah
             18.440 - 21.421  يُسْحَبُونَ, the ayah's last word
             21.421 - 25.010  3.588 s of silence
    040072   22.220000 s, median -24.57, threshold -39.57
             0.000 -  3.285  silence
             3.285 -  5.063  يسحبون, the re-take
             5.063 -  5.191  128 ms gap
             5.191 - 16.414  في الحميم ثم في النار يسجرون, all of 40:72
             16.414 - 22.220  5.806 s of silence

The cut: the block from 3.285 to 5.063 s moves to the end of 040071. On the frame grid, decoded samples
congruent to 576 modulo 1,152 in both editions, that block is frames 126 to 195 of 040072, decoded
144,576 to 225,216, which is 3.278005 to 5.107029 s, 80,640 samples. The word itself, 144,868 to 222,912,
sits inside it with silence on both sides. The block end is set at 225,216 rather than the nearest grid point
to 5.063, 222,912, because 040071's own padding, 1,251 samples, is spent at the end of the appended block and
would otherwise have trimmed the last 28 ms of the word; at 225,216 the trim lands 1,053 samples past the
word's end, inside the 128 ms gap, and no part of في is carried over.

Result, both editions, sample exact:

    040071  1,102,941 + 80,640 = 1,183,581 samples = 26.838571 s  (was 25.010000 s)
    040072    979,902 - 80,640 =   899,262 samples = 20.391429 s  (was 22.220000 s)
    pair sum 2,082,843 samples = 47.229999 s, unchanged

Both editions are frame splices of their own frames. 040071 keeps its 959 frames byte for byte and takes
040072's frames 126 to 195, 70 frames, with delay 576 and padding 1,251, so it decodes to exactly 1,183,581.
040072 keeps its frames 0 to 125 and 196 to 851, 782 frames, with its own delay 576 and its own padding
1,026, so it decodes to exactly 899,262. Verified by decoding both: 040071's first 1,102,941 samples are
bit-identical to the old file; the appended content matches 040072's old audio from 144,576 to 223,965 for
79,389 samples, identical after the first 2,000; 040072's first 144,576 samples are bit-identical to the old
file to within 94 of 32,768, which is its first frames decoding without the previous stream's bit reservoir;
and its remaining 754,686 samples match the old audio from 225,216 onward exactly after their first 2,000.

Artifacts, stated as on 044 and 050: the join inserts 1,251 samples of 040071's own last frame, the tail that
its padding used to trim, at 28 ms and at -79 dB; the appended block's first 2,000 samples differ from the old
audio by at most 1,123 (128k) and 1,123 (64k) of 32,768 because they decode without 040072's preceding frames;
and 040072's first samples after the gap differ by at most 646 and 591. The end of 040071 is the word's own
decay, -31 dB over its last 40 ms, with no trailing silence added.

Reads, both editions. Before the cut: 040071's tail 13.2-21.5 read يُسْحَبُونَ; 040072's head 3.1-9.2 read
يسحبون في الحميم; a 2.45 s window over 3.2-5.15 read يسحبون alone and a 3.0 s window over 5.10-7.60 read
في الحميم alone, which is how the word's edges were placed. After the cut: the new 040071 over 17.0-26.84
reads يسحبون يسحبون, both renderings, the repeat now at the end of 40:71 where this tree puts a repeat; and
the new 040072 over 3.0-10.5 reads في الحميم ثم في النار, with no leading يسحبون, so the word is not repeated
across the two files.

This was found by reading, not by the structural screen: the pause split for this pair is ordinary, 3.588 s
against 3.285 s, and the join is not tight. The screen's late-tail shape flagged 040071 and the read explained
it, but the defect was at the successor's head.

## Seam 037131 | 037132 — word split across the join (found by the head sweep, 128k and 64k)

The seam was cut inside a word: 037131 ended on «المح» and 037132 opened on «سنين», the two halves of
المحسنين, the last word of 37:131. 037131's speech ran to its last sample (tail silence 0.001 s) and 037132
opened with 0.002 s of silence, so the join carried no pause at all, while the pair's real pause, 4.05 s at
3.030 to 7.080 s, sat three seconds inside 037132, ahead of 37:132's first word إنه.

Measured on the published files, 128k and 64k identical in length: 037131 431,960 samples = 9.795011 s,
037132 933,167 samples = 21.160249 s, pair sum 1,365,127 samples = 30.955260 s. Cross-correlation of 037131's
last second against 037132's head peaks at 0.145, and the levels are continuous across the join (-46 dBFS
into -45 dBFS), so nothing was duplicated and nothing was missing; only the boundary was in the wrong place.

The cut: the whole head of 037132 up to the middle of that pause moves to the end of 037131. 037131 keeps its
376 frames byte for byte and takes 037132's frames 0 to 194, 195 frames, with its own delay 576 and its own
padding 616. 037132 keeps its frames 194 to 811, 618 frames, with delay 536 and its own padding 1,681, so it
starts exactly where 037131's padding stops.

Result, both editions, sample exact:

    037131    431,960 + 223,448 =   656,600 samples = 14.888889 s  (was 9.795011 s)
    037132    933,167 - 223,448 =   709,719 samples = 16.093401 s  (was 21.160249 s)
    pair sum 1,365,127 samples = 30.955260 s, unchanged

The moved audio is 5.066848 s against the 5.055 s asked for, 11 ms long, the frame grid's own step. Both
editions are frame splices of their own frames, not transcodes.

Artifacts: the join inserts 1,192 samples, 27 ms, of silence where 037131's own last-frame flush, 616 samples,
now plays instead of being trimmed, followed by 037132's 576 priming samples; the decoded lengths therefore
sum to 1,366,319 rather than 1,365,127 while the real audio is unchanged. The first frames after the join
decode without 037132's preceding bit reservoir, which changes them slightly over their first 25 to 40 ms.

Reads. Before the cut: 037131's last 4.2 s read «ذلك نجزي المح» and its last 1.4 s read «الم»; 037132's first
3.2 s read «سنين», and a window over 3.2 to 12.0 s read «إنه من» after the pause. After the cut: the new
037131 over its last 5.0 s reads «سنين», the whole word now at the end of 37:131; the new 037132 over its
first 4.2 s reads «إنه», with no leading fragment.

## Seam 037022 | 037023 — first word of 037023 belonged to 37:22

037023 opened on «يعبدون», the last word of 37:22, and 037022 ended on «وما كانوا» with speech to its last
sample; the junction between the two words carried no pause, 0.008 s of silence, while the pair's pause of
7.770 s sat at 8.809 s inside 037023. The word was not duplicated and no samples were missing; the file
boundary simply fell one word early.

Measured on the published files, both editions: 037022 1,618,911 samples = 36.710000 s, 037023 1,213,412
samples = 27.515011 s, pair sum 2,832,323 samples = 64.225011 s.

The cut: 037023's frames 0 to 42, 43 frames, move to the end of 037022. 037022 keeps its 1,407 frames and
takes them with its own delay 576 and its own padding 1,377. 037023 keeps its frames 41 to 1,054, 1,014
frames, with delay 927 and its own padding 1,372.

Result, both editions, sample exact:

    037022  1,618,911 + 47,583 = 1,668,447 samples = 37.833265 s  (was 36.710000 s)
    037023  1,213,412 - 47,583 = 1,165,829 samples = 26.436032 s  (was 27.515011 s)
    pair sum 2,832,323 samples = 64.225011 s, unchanged

The moved audio is 1.078980 s against the 1.080 s asked for, 1 ms short.

Artifacts: the join inserts 1,953 samples, 44 ms, of near-silence, 037022's own last-frame flush of 1,377
samples plus 037023's 576 priming samples; the decoded lengths sum to 2,834,276 against 2,832,323 while the
real audio is unchanged. The join sits between two words, not inside one.

Reads. Before the cut: 037022's last 3.2 s read «كانوا»; 037023's first 2.6 s read «أعوذ من» and the next
window read «دون اللہ». Windows starting at 1.10 and 1.25 s read «من دون» while windows starting at 0.80 and
0.95 s still read the preceding word, which places the word boundary at 1.02 to 1.08 s. After the cut: the
new 037023 over its first 4.2 s reads «من دون», with no word from 37:22 in its head.

## Seam 039039 | 039040 — source repeat, not a seam defect (head sweep)

039040's head carries «فسوف تعلمون» after 3.1 s of silence, and 039039 ends on the same phrase: its speech
runs to 28.561 s of a 31.655 s file and is followed by 3.093 s of silence. The phrase therefore appears on both
sides of the seam.

Test: cross-correlation of 039039's last 6.05 s of speech against 039040's first 12 s peaks at 0.074, and of
the last 6.0 s against the first 6.0 s at 0.024. Two different utterances, not one clip used twice. The pause
is ordinary on both sides, 3.093 s and 3.114 s, so the boundary is not a tight one. The reciter repeats the
closing phrase of 39:39 as he begins 39:40.

Nothing was cut or moved. 039039 is 31.655 s and 039040 is 29.465 s in both editions, as published. Reads:
039039 over 23.5 to 28.6 s reads «سوف تعلمون»; 039040 over 3.0 to 12.5 s reads «فسوف تعلمون من يأتيه عذاب».

## 038011 — open item: head needs a human ear (head sweep)

The head sweep flagged 038011 because its opening words did not come back as 38:11's «جند ما هنالك مهزوم من
الأحزاب». A 9.3 s window from 3.2 s read «يومئذ هنالك مهزوم»; a tight 3.02 s window from the first speech,
with no context before it, read «yun tum» three times, and a 4.4 s window read a Hindi rendering. The words
«هنالك مهزوم» come back consistently; «جند ما» does not.

Measured, both editions: 038011 is 22.310 s, with 3.284 s of silence before its first word, speech 3.284 to
17.671 s and 4.638 s of silence at the end. 038010 is 34.590 s, speech to 31.341 s, 3.249 s of tail silence.
Cross-correlation of 038010's last 3.04 s against 038011's first 12 s peaks at 0.072, so no block moved between
the two files, and the seam is an ordinary pause on both sides, not a tight join.

No repair and no re-cut. Whether «جند ما» is in the audio cannot be settled by the transcript, so this head is
recorded as needing a human ear. No master was pulled and no further attempts were made on it.

## 040074 — long file and repeated ayah, accepted (head sweep)

040074 is 85.125 s and opens on «ثم قيل لهم أين ما كنتم تشركون», the opening of 40:73, then carries 40:74
through «كذلك يضل الله الكافرين». 040073, 23.945 s, also opens on «ثم قيل لهم أين ما كنتم تشركون» and runs
that ayah. A long file and a repeat of an earlier ayah are normal in this recitation: owner's decision,
2026-12-11. Nothing was cut, moved or merged, and the head is not a defect.

Measured, both editions: 040073 23.945 s, head silence 5.280 s, speech 5.280 to 19.382 s, tail 4.563 s.
040074 85.125 s, head silence 4.030 s, speech 4.030 to 78.180 s, tail 6.944 s. Cross-correlation of 040073's
last 4 s against 040074's first 12 s peaks at 0.2545, so no audio block moved across the seam.

Reads: 040073 over 5.0 to 13.0 s reads «ثم قيل لهم أين ما» and over 12.5 to 19.5 s reads «تم تشرکون». 040074
over 4 to 20 s reads «ثم قيل لهم اين ما كنتم تشركون من دون الله», over 20 to 36 s «قالوا ضلوا», over 52 to
68 s «من قبل شيئا», over 68 to 85 s «كذلك يضل الله الكافرين».

Standing rule recorded with this entry: a repeat of an earlier ayah inside a file is recorded and left as it
is. The only case treated as a defect is a real audio duplication, cross-correlation above 0.5 between a file's
tail and the next file's head, which means the seam slid and the same passage plays twice.

## Head sweep 034-057 — complete (2026-12-11)

Every one of the 1,522 files in parts 034-057 was read at its head: 0.40 s of silence, 0.40 s of context, then
4.0 s of speech from that file's measured onset, taken from the 128k tree and classified against the mushaf
text. 1,359 heads open on their own first word.

163 heads did not come back as their first word. Each one was checked and is a transcript failure, not a
defect: the reader returned a Hindi or Urdu rendering, a Latin transliteration, "No speech detected", or a
later word of the same ayah.

Three heads opened on a word that also occurs in the previous ayah, and none is an audio duplication.
052036 reads «خلق السماوات», which is its own «أم خلقوا السماوات». 056040 reads «ثلة», its own «وثلة من
الآخرين». 055027 reads «فاني ويبقى» where 55:26 ends «فان»; that seam is a tight wasl join, head silence
0.075 s against a tail of 0.084 s, and the cross-correlation of 055026's last 4 s against 055027's first 10 s
is 0.0569, so no passage plays twice and the word sits only in 055027. Recorded, left as published.

Two real defects came out of the sweep and were repaired and pushed: 037131|037132, a word split across the
join, and 037022|037023, whose head carried the last word of 37:22. Three cases were recorded and left alone:
038011 (needs a human ear), 039040 (source repeat) and 040074 (long file and repeated ayah, accepted).

## Closing totals, parts 034-057 (2026-12-11)

Heads examined: 1,522 of 1,522. Every file in parts 034-057 was read at its head.

Files repaired and verified in the range: 17. That is the eleven already recorded before the head sweep plus
the six the sweep produced: 040071 and 040072, 037131 and 037132, 037022 and 037023. Each was cut on its own
frames in both editions, decoded to its stated length, and read again before it was pushed.

Files recorded and left as published: three. 038011, whose head needs a human ear; 039040, the sheikh's own
repeat of 39:39's close; 040074, a long file that repeats 40:73, accepted.

Still open in the range, recorded so that it is not assumed finished: 053049 and 054010 are measured but not
cut, held by the tail freeze; and the tight wasl joins on the 121-row list have been read at about a quarter of
them, the rest not yet read at pair level. The head sweep reads heads, not pair joins.

## Seam 037154 | 037155 — word split across the join (wasl pass)

37:154 ends «ما لكم كيف تحكمون» and 37:155 is «أفلا تذكرون». The seam cut تحكمون in half: 037154 ended on «تح»
and 037155 opened on «كمون». Measured, both editions: 037154 is 377,055 samples = 8.550000 s, head silence
1.185 s, speech 1.185 to 8.509 s, tail silence 0.041 s, and its last word runs to the final sample with no decay,
end drop -2.6 dB. 037155 is 634,158 samples = 14.380000 s, head silence 0.165 s, speech to 12.371 s. The pair's
tail-to-head cross-correlation is 0.0319, so nothing was played twice; the word was simply cut.

The cut: the first 2.45 s of 037155, the whole of «كمون», moves to the end of 037154. 037154 keeps its own
frames and takes 037155's frames 0 to 94, with its own delay 576 and its own padding 616. 037155 keeps its
frames 93 to the end, with delay 927 and its own padding 1,681.

Result, both editions, sample exact:

    037154    377,055 + 107,487 =   486,495 samples = 11.031633 s  (was 8.550000 s)
    037155    634,158 - 107,487 =   526,671 samples = 11.942653 s  (was 14.380000 s)
    pair sum 1,011,213 samples = 22.930000 s, unchanged

The moved audio is 2.437347 s against the 2.45 s asked for, 13 ms short, the frame grid's own step.

Artifacts: the join inserts 037154's own last-frame flush of 616 samples and 037155's 576 priming samples, 27 ms
of near-silence, so the decoded lengths sum to 1,012,405 against 1,011,213 while the real audio is unchanged.

Reads. Before: 037154's last 1.6 s read «كيف» and its last 3.0 s «كيف»; 037155's first 2.2 s read «कोमो», and
the head-sweep clip read «कुमार». After: the new 037154 over its last 3.5 s reads «تفتحكمون», the whole word now
at its end; the new 037155 opens on a quiet lead of 4.7 s and from 4.6 s reads «أفلا تذكرون», with no fragment
of the previous word in its head.

## Wasl pass: 121 tight joins, results (2026-12-11)

All 121 tight joins were read at the earlier file's tail, 3.0 s each, and every one was tested for audio
duplication between that tail and the successor's head. The highest correlation in the whole list is 0.2981
(j056060056061); none is above 0.5, so no join repeats a passage.

One defect came out of the pass and was repaired above: 037154|037155, a word split across the join.

Three candidates were examined and cleared, recorded so they are not examined again:
- 055019|055020, correlation 0.0644. 055019's tail reads «فانيل», which is يلتقيان complete, and 055020's head
  reads «بينهم», its own «بينهما». Not split.
- 056005|056006, correlation 0.0860. 056005's tail reads «لو بس», which is بسا complete, and 056006's head reads
  «فكانت هبا», its own text. Not split.
- 056032|056033, correlation 0.0542. 056032's tail reads «كثيرا», which is كثيرة complete, and 056033's head
  does not carry a fragment. Not split.

053049|053050 and 054010|054011 were measured against the same rule: tail-to-head correlation 0.0418 and 0.0129,
and the successor's first 6 s found inside the earlier file at 0.0546 and 0.0821. No audio duplication, so
nothing was cut; both pairs are as published.

## Final line, parts 034-057 (2026-12-11)

Heads examined: 1,522 of 1,522, every file in parts 034-057, each read at its head.

Tight wasl joins examined: 121 of 121, each read at the earlier file's tail and tested for audio duplication
against the successor's head; the highest correlation in the list is 0.2981 and none is above 0.5.

Files repaired and verified: 19, counting the eleven recorded before the head sweep, the six the sweep produced
(040071, 040072, 037131, 037132, 037022, 037023) and the two from the wasl pass (037154, 037155). Each was cut
on its own frames in both editions, decoded to its stated length, and read again before it was pushed.

Files recorded as accepted or as needing a human ear, by name: 038011, head needs a human ear; 039040, the
sheikh's own repeat of 39:39's close; 040074, a long file that repeats 40:73; 053049 and 053050, measured at
0.0418 tail to head and 0.0546 by containment, below the duplication rule, left as published; 054010 and
054011, measured at 0.0129 and 0.0821, below the rule, left as published. Three wasl candidates were examined
and cleared and are recorded so they are not examined again: 055019 with 055020 at 0.0644, 056005 with 056006
at 0.0860, and 056032 with 056033 at 0.0542.
