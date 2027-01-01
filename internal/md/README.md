# sacha.house intent

This folder records the intent of the site, as <https://srcmd.org> describes: the purpose, the design decisions, the
refused alternatives and the subtle points. The operating notes stay in `AGENTS.md`.

## Overview

The site is one Go binary. templ renders the pages, Datastar adds progressive navigation, and the blog is files on disk.

## Subtleties

- Links from Froment Software land on `/#services`. Both languages share one section so a direct link works
  without a language preference or JavaScript. Project enquiries use the business address and booking calendar.
  The personal address stays available for other messages.
- The career pages (`/resume`, `/cv`) default to English, because most readers are recruiters who read English.
  `?lang=fr` gives the French version. The data of both versions lives in `internal/web/career.go`.
- The shared footer uses the page language for the statement about development in France. Its decorative flag is
  an SVG because some systems do not render flag emoji.

## File Index

- [features/christmas.md](features/christmas.md): the Christmas decoration and the rules that keep its cost low.
