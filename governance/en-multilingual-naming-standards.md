# Multilingual naming standards

**EN** | *[ES](./es-estándares-archivos-multilingües.md)*

*Summary: how the Sona Coalition names files across languages so that both humans and machines can find their way. Filenames speak the reader's language; the map between language versions lives in the vocabulary, measurable like everything else we build. Adopted by about-private#86.*

## The standard

1. **Filenames are localized and prefixed by language code.** A file has one name per language, meaningful in that language: `en-multilingual-naming-standards.md`, `es-estándares-archivos-multilingües.md`. The language code is a lowercase ISO prefix followed by a hyphen.

2. **`README.md` is the neutral link index.** Unprefixed, in every directory, and containing *only* links to the language versions of its content (plus whatever directory listing the directory needs). It answers "which languages does this directory have?" and nothing more.

3. **The map between language versions lives in a `skos.ttl` at the same directory level.** One concept per document, language-neutral; each language's filename is a `skos:prefLabel` in that language — none of them primary. Terms used only at this level are defined here; **terms used at other levels are defined at the lowest level in the file tree so that all instances are covered** (the coalition-wide components live in the sona repository's `i18n.skos.ttl`).

4. **Links are the filenames.** In lists and tables, link with the filename itself (`[en-README.md](./en-README.md)`). In prose, link with whatever text reads naturally, to the language-matching filename. External references link the version that suits the reader.

5. **No primary language.** Any language's file may be written first. The requirement is not primacy but parity: every version exists, and the versions match. Each version names its language-mates at the top of the file. Any language may carry a correction first; the others catch up by review.

6. **Directories take one language, and own it.** We do not duplicate directory trees per language (`en-governance/` + `es-gobernancia/` would fork the content). A directory picks the language that fits its content — English for code, as a rule — and its `README.md` / `LEEME` links cover the languages. The directory's name in other languages lives in the skos mapping, not in the filesystem.

7. **It is measurable.** jichi-measure checks, when the rig exists: every file named in a skos.ttl exists; every localized file in a directory is registered in that directory's skos.ttl; versions of a document match (section by section, not word by word). Meaning-fidelity stays with human review.

## Why

For non-English-speaking humans, an English filename is a wall. For machines and for the coalition's memory, an unmapped localized name is a missing link. This standard keeps both: names a reader understands, and a map a measure can check. And it keeps the languages themselves level: the map is a set of neutral nodes with a label per language, not an English spine with translations taped on.

---

*Adopted by the coalition on 2026-12-17 (about-private#86). Changes by pull request, like everything else shared.*
