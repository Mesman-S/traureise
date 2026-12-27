---
status: accepted
date: 2026-12-27
decision-makers: Fork maintainer
---

# English is the default locale in this fork

## Context and Problem Statement

Upstream ADR `0006-i18n-with-next-intl.md` established a German-first application with `de` as its
initial fixed locale. This fork adds an English catalogue and switches the default locale to English
while retaining German. The fork needs to record how this amends the upstream decision and how UI copy
is maintained across languages.

## Considered Options

* Keep German as the default and offer English as an alternative
* Make English the default and retain both language catalogues
* Make English the only locale

## Decision Outcome

Chosen option: "Make English the default and retain both language catalogues", because the fork is
prototyping an English-first experience without dropping German.

* `src/i18n/config.ts` lists `de` and `en` as available locales and sets `defaultLocale` to `en`.
* New or changed UI copy, including login emails and error messages, goes into every language catalogue
  in `messages/` (`de.json` and `en.json`), rather than only the default locale's catalogue. Domain
  errors remain codes that the UI translates.
* Adding another language requires a complete catalogue in `messages/` and listing that locale in
  `src/i18n/config.ts`.
* This ADR amends upstream ADR 0006 for this fork only; the upstream ADR remains unchanged.

### Consequences

* Good, because the default experience matches the fork's English-first audience.
* Good, because German remains available instead of being removed.
* Bad, because every copy change requires translations in all language catalogues.
* Bad, because each additional locale increases the translation and review work for every new feature.

### Confirmation

`src/i18n/config.ts` lists `de` and `en` and sets `defaultLocale` to `en`; both `messages/de.json` and
`messages/en.json` exist.
