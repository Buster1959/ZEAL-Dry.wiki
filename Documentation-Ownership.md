# Documentation Ownership

This map prevents the README, wiki and repository documents from becoming
three conflicting manuals. Link to the owner instead of copying its detailed
content elsewhere.

## Wiki-owned subjects

The GitHub wiki is the maintained source of truth for:

- installation walkthrough and first-time setup;
- current Instructions for Use;
- user troubleshooting;
- readable feature explanations and navigation;
- moisture demand and protection behaviour.

Primary pages are [Getting Started](Getting-Started),
[Instructions for Use](Instructions-for-Use), [Troubleshooting](Troubleshooting)
and [Home](Home).

## Repository-owned subjects

The main `Buster1959/ZEAL-Dry` repository remains the source of truth for
material that must change atomically with code or be verified in CI:

- code, manifests, licence and HACS packaging;
- architecture, control model and entity model contracts;
- the development plan and coding-block acceptance gates;
- project definition and project positioning;
- automated tests and fixtures;
- brand assets ([`docs/brand`](https://github.com/Buster1959/ZEAL-Dry/tree/main/docs/brand)).

The repository README is deliberately a concise landing page containing the
product summary, essential scope boundary, installation entry point, current
development status and links. It is not a second user manual.

## Update rule

1. Change detailed user behaviour in the relevant wiki owner page.
2. Change code contracts and design documents in the repository owner file.
3. Keep non-owner locations to a short summary and link.
4. When code and user behaviour change together, update both repositories in
   the same work block and cite both commits.
5. Never delete repository technical contracts merely because a readable wiki
   summary exists.

The wiki is distributed separately from downloaded integration releases. The
repository README therefore retains the minimum installation and scope
information needed to identify the project and reach the maintained wiki.

## Sibling product

ZEAL-Dry shares its brand family with [ZEAL-Heat](https://github.com/Buster1959/ZEAL-Heat)
— zone-based heating control for Home Assistant. The two are independent
integrations with independent documentation sets; this ownership map only
covers ZEAL-Dry. See ZEAL-Heat's own
[Documentation Ownership](https://github.com/Buster1959/ZEAL-Heat/wiki/Documentation-Ownership)
page for that project's equivalent split.
