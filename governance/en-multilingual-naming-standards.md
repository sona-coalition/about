# Multilingual naming standards

**EN** | *[ES](./es-estándares-archivos-multilingües.md)*

*Summary: how the Sona Coalition names files across languages so that both humans and machines can find their way. Filenames speak the reader's language; the map between language versions lives in the vocabulary, measurable like everything else we build. Adopted by about-private#86.*

## The standard

1. **Filenames are localized and prefixed by language code.** A file has one name per language, meaningful in that language: `en-multilingual-naming-standards.md`, `es-estándares-archivos-multilingües.md`. The language code is a lowercase ISO prefix followed by a hyphen.

2. **`README.md` is the neutral link index.** Unprefixed, in every directory, and containing *only* links to the language versions of its content (plus whatever directory listing the directory needs). It answers "which languages does this directory have?" and nothing more.

3. **The map between language versions lives in a `skos.ttl` at the same directory level.** One concept per document; each language's filename is the `skos:prefLabel` in that language. Terms used only at this level are defined here; **terms used at other levels are defined at the lowest level in the file tree so that all instances are covered** (the coalition-wide components live in the sona repository's `i18n.skos.ttl`).

4. **Link text is localized; filenames are the mapped pairs.** A Spanish document links Spanish filenames with Spanish link text. External references link the English canonical filename.

5. **English is canonical for meaning.** Every other language's file is a translation of record — marked as such, with the English original named at the top of the file.

6. **It is measurable.** jichi-measure checks, when the rig exists: every file named in a skos.ttl exists; every localized file in a directory is registered in that directory's skos.ttl; every translation names its English original. Meaning-fidelity stays with human review.

## Why

For non-English-speaking humans, an English filename is a wall. For machines and for the coalition's memory, an unmapped localized name is a missing link. This standard keeps both: names a reader understands, and a map a measure can check.

---

*Adopted by the coalition on 2026-12-17 (about-private#86). Changes by pull request, like everything else shared.*
