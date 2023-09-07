# Kanji Alive API
KanjiAlive is the API service KanjiEveryday will be using for gathering the information everyday.

## Notes
- KanjiAlive has its language data available on [github][KanjiAliveGithub] if using the API becomes an issue
- mnemonic hints are disabled in the API due to licensing issues
- There is no way to just send a UUID to grab a specific Kanji
  - have to use some other qualifier such as english meaning or romaji spelling
  - This may lead to using the language data instead
  - Could maybe use study list qualifier in the advanced search to compensate

[KanjiAliveGithub]: https://github.com/kanjialive/kanji-data-media