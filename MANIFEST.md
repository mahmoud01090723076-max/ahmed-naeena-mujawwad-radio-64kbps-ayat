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
