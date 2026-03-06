# RHVoice Swedish Language Module

Swedish (`sv-SE`) language support for the [RHVoice](https://github.com/RHVoice/RHVoice) speech synthesizer.

## Status

**Work in progress** — This module provides the language processing pipeline (G2P, tokenization, numbers, etc.) but requires voice data to produce speech.

## Module Structure

### Configuration Files
| File | Description |
|------|-------------|
| `language.info` | Module metadata (name, format, data_only=true) |
| `locale.info` | ISO locale codes (sv/swe, SE/SWE) |
| `language.conf` | Runtime settings (case-insensitive G2P, no EOS) |

### Compiled FST Files (binary, for RHVoice runtime)
| File | Description |
|------|-------------|
| `g2p.fst` | Grapheme-to-phoneme transducer |
| `tok.fst` | Tokenizer (words, numbers, symbols) |
| `numbers.fst` | Number verbalization |
| `syl.fst` | Syllabification |
| `spell.fst` | Letter-by-letter spelling |
| `downcase.fst` | Case folding |

### Source Files (Foma format, for compilation)
| File | Description |
|------|-------------|
| `g2p.foma` | G2P rules source |
| `stress.foma` | Stress assignment rules |
| `tok.foma` | Tokenization rules |
| `numbers.foma` | Number verbalization rules |
| `syl.foma` | Syllabification rules |
| `spell.foma` | Spelling rules |
| `downcase.foma` | Case folding rules |

### Other Files
| File | Description |
|------|-------------|
| `phonemes.xml` | Swedish phoneme inventory (vowels, consonants, retroflexes) |
| `graph.txt` | Grapheme-to-category mapping (vowel/consonant) |
| `labelling.xml` | HTS label format (standard across RHVoice languages) |
| `g2p_rules.txt` | Human-readable G2P rule documentation |
| `numbers_rules.txt` | Number system documentation |
| `syl_rules.txt` | Syllabification documentation |
| `userdict/src/dict.txt` | Exception dictionary |
| `compile_fsts.py` | Build script for FST compilation |

## Swedish Phoneme Inventory

### Vowels (9 qualities × 2 lengths = 18 phonemes)

| Letter | Short | Long | Example (short) | Example (long) |
|--------|-------|------|------------------|-----------------|
| a | `a` /a/ | `aa` /aː/ | katt | far |
| e | `e` /ɛ/ | `ee` /eː/ | keps | ek |
| i | `i` /ɪ/ | `ii` /iː/ | fisk | bi |
| o | `o` /ɔ/ | `oo` /uː/ | lock | bo |
| u | `u` /ɵ/ | `uu` /ʉː/ | buss | hus |
| y | `y` /ʏ/ | `yy` /yː/ | bygg | by |
| å | `ao` /ɔ/ | `aoo` /oː/ | åtta | åka |
| ä | `ae` /ɛ/ | `aee` /ɛː/ | häst | ät |
| ö | `oe` /œ/ | `oee` /øː/ | stöt | öl |

### Consonants

| Phoneme | IPA | Description | Example |
|---------|-----|-------------|---------|
| `p` | /p/ | voiceless bilabial stop | pappa |
| `b` | /b/ | voiced bilabial stop | boll |
| `t` | /t/ | voiceless alveolar stop | tak |
| `d` | /d/ | voiced alveolar stop | dag |
| `k` | /k/ | voiceless velar stop | kaka |
| `g` | /g/ | voiced velar stop | gata |
| `f` | /f/ | voiceless labiodental fricative | fisk |
| `v` | /v/ | voiced labiodental fricative | varm |
| `s` | /s/ | voiceless alveolar fricative | sol |
| `h` | /h/ | voiceless glottal fricative | hund |
| `sj` | /ɧ/ | sj-sound (Swedish-specific) | sjö, sked |
| `tj` | /ɕ/ | tj-sound | tjugo, kär |
| `m` | /m/ | bilabial nasal | mat |
| `n` | /n/ | alveolar nasal | natt |
| `ng` | /ŋ/ | velar nasal | ring |
| `l` | /l/ | alveolar lateral | lampa |
| `r` | /r/ | alveolar trill/tap | röd |
| `j` | /j/ | palatal approximant | ja |

### Retroflex Consonants (from r + dental assimilation)

| Phoneme | IPA | Spelling | Example |
|---------|-----|----------|---------|
| `rt` | /ʈ/ | rt | sort |
| `rd` | /ɖ/ | rd | bord |
| `rn` | /ɳ/ | rn | barn |
| `rl` | /ɭ/ | rl | karl |
| `rs` | /ʂ/ | rs | mars |

## Building

### Prerequisites

1. **foma** — Finite-state toolkit for compiling FST files
   ```bash
   # Debian/Ubuntu
   sudo apt install foma-bin
   
   # Fedora
   sudo dnf install foma
   ```

2. **unicodechars.foma** — Unicode character handling from RHVoice source
   ```bash
   # Copy from RHVoice source tree:
   cp /path/to/RHVoice/src/scripts/general/unicodechars.foma .
   ```

### Compilation

```bash
# Using the build script:
python3 compile_fsts.py --rhvoice-src /path/to/RHVoice

# Or manually with foma:
echo "source g2p.foma
save stack g2p.fst" | foma
```

### Integration with RHVoice

1. Compile all FST files
2. Copy the entire module directory to `data/languages/Swedish/` in the RHVoice data directory
3. A voice trained on Swedish speech data is required for actual synthesis

## Key G2P Rules

1. **sj-sound** (`/ɧ/`): sj, stj, skj, sch, sk+front vowel → `sj`
2. **tj-sound** (`/ɕ/`): tj, kj, k+front vowel → `tj`
3. **Retroflexes**: rt→`/ʈ/`, rd→`/ɖ/`, rn→`/ɳ/`, rl→`/ɭ/`, rs→`/ʂ/`
4. **ng** → `/ŋ/`
5. **Silent initials**: dj-, gj-, lj-, hj- → /j/
6. **-tion** → `/ʂuːn/`
7. **Vowel length**: short before CC, long before C or word-final

## Known Limitations

- Compound word syllabification needs improvement
- Stress in loanwords and prefixed words (be-, för-, ge-) not fully handled
- Some G2P rules are simplified (especially g→j contexts)
- The `-ig` suffix pronunciation (/ɪj/ vs /ɪg/) is context-dependent
- No pitch accent (accent 1 vs accent 2) distinction — would require prosody model

## Additional FSTs Needed

The following FSTs exist in the Czech reference but are not yet created for Swedish:

| File | Description | Status |
|------|-------------|--------|
| `gpos.fst` | Part-of-speech guesser | Not yet implemented |
| `lseq.fst` | Letter sequence pronunciation | Not yet implemented |
| `key.fst` | Keyboard key names | Not yet implemented |
| `msg.fst` | System message patterns | Not yet implemented |
| `pg2p.fst` | Post-G2P rules | Not yet implemented |
| `emoji.fst` | Emoji verbalization | Not yet implemented |
| `phrasing.dt` | Phrasing decision tree | Needs training data |
| `dur-mod.dt` | Duration model | Needs training data |
| `pitch-mod.dt` | Pitch model | Needs training data |

These can be added incrementally. The core G2P, tokenization, and number handling are the most critical components.

## License

LGPL-2.1+ (same as RHVoice)

## Credits

- Based on the [Czech RHVoice module](https://github.com/RHVoice/czech-src) structure
- Swedish phonology references: espeak-ng sv rules, Swedish Academy grammar
- Created by Daniel Nylander, 2026
