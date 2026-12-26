# English Dictionary offline WordNet packs

Upload catalog.json and the three ZIP files to the same GitHub release. Use the
public download URL for catalog.json in the app. Each catalog entry points to a
ZIP in the same directory and includes its byte size, SHA-256, and source link.

Each ZIP contains dictionary.sqlite3, a README, and the upstream license
notices. Keep these notices with the download. Japanese and Spanish data came
from the Open Multilingual Wordnet tables for Japanese WordNet and MCR 3.0.
German uses OdeNet 1.4 and the official CILI crosswalk. All three packs use
Princeton WordNet 3.0 for English words and definitions.

SQLite schema version 1

- metadata contains language, schema_version, source_url, and synset_namespace.
- sense contains the Princeton WordNet 3.0 ID, part of speech, English gloss,
  and a native gloss when one is available.
- term contains the sense ID, language, display spelling, and lookup key.
  Keys use NFKC, lowercase, and surrounding whitespace removal.
  Source underscores in terms are converted to spaces.
- term_lookup covers language and lookup key. Use en to search from English or
  the pack language for reverse lookup. Keep results grouped by sense ID to
  avoid mixing homonyms. Filter by the installed pack's language and optionally
  sense.pos. POS codes are n, v, a, and r.

Example SQL for an exact English lookup in the Spanish pack

    SELECT DISTINCT s.id, s.pos, s.english_gloss, s.local_gloss, shown.word
    FROM term AS query
    JOIN sense AS s ON s.id = query.sense_id
    JOIN term AS shown ON shown.sense_id = s.id AND shown.language = 'es'
    WHERE query.language = 'en' AND query.lookup_key = 'bank'
    ORDER BY s.id, shown.word;

German entries without a usable English WordNet 3.0 mapping are outside this
bilingual pack. Missing local glosses appear as NULL. The source pack files
contain word and sense data for offline lookup.
