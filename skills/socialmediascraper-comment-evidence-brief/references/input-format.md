# Input and interpretation

UTF-8 JSON object with a `comments` array. Each record needs nonempty string
`text`; `id`, `source_url` and `created_at` are optional strings. Empty or unknown
dates stay unknown. URLs must be HTTP(S) without embedded username/password.
Only these four comment fields are retained; no extra fields are inspected or
certified safe. Use a sanitized export and do not include credentials.

The optional top-level `synthetic: true` marks a demonstration. The bundled
fixture is synthetic and uses example.com; no records were retrieved.

Deduplication uses exact source URL plus ID when both exist. Otherwise it uses
exact source URL plus whitespace-normalized text. It is not a measure of unique
people and may collapse repeated identical remarks without IDs. Check raw input
before using counts for decisions. Script limits: 2000 records, text up to10000
characters each, input file up to5MiB. A focused agent brief should use a smaller
sample that fits the model’s context. Dates and source authenticity are not
validated. No language model, network or paid provider runs in the script.
