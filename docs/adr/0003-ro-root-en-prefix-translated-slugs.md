# Romanian at the root, English under /en/, each with its own slugs

Romanian pages live at the site root (`/portofoliu/oameni/`) and English pages under `/en/` with
English slugs (`/en/portfolio/people/`), without diacritics. Romanian is the default because local
clients search in Romanian; English serves agencies and expats. Translated slugs put each language's
own words in its URLs, at the cost of a Romanian↔English page mapping that the language switch and
hreflang links depend on. URLs are hard to change once search engines have indexed them, so this is
settled before launch.
