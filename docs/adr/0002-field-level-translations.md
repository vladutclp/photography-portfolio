# Translations sit side by side in each field

Each translatable field in Sanity holds a Romanian and an English value next to each other, instead
of a separate document per language. The site is image-led: a Category's Photos, their order and its
Theme are the same in both languages and only the text differs, so separate documents would mean
keeping two copies of every Category in sync. The cost: adding a third language (such as Hungarian)
means changing every translatable field in the schema and filling in the new values.
