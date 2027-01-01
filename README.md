### Hi, I'm Luca 👋

I'm the founder of [DeepReturn GmbH](https://github.com/DeepReturn) in Bern, Switzerland. In my free time, I build open source software and fix bugs in tools other people rely on.

## What I'm building

**[Bellwerk](https://github.com/DeepReturn/bellwerk)** plans school timetables and finds substitute teachers. It is an open source alternative to programs such as Untis, runs in the browser without an account, and keeps the school's data on your computer. It's an early version, so feedback from schools helps a lot. **[Try it in your browser](https://deepreturn.github.io/bellwerk/)**

[![A class timetable in Bellwerk](https://raw.githubusercontent.com/DeepReturn/bellwerk/main/docs/timetable.png)](https://deepreturn.github.io/bellwerk/)

| Project | What it does |
| --- | --- |
| [Rotawerk](https://github.com/DeepReturn/rotawerk) | Plans staff rosters and checks them against Swiss working hours rules. Early version, [try it in your browser](https://deepreturn.github.io/rotawerk/) |
| [Claude Sessions](https://github.com/DeepReturn/claude-sessions) | Shows in the Mac menu bar which Claude Code sessions need you, which are working and which just finished |
| [bexio-export](https://github.com/DeepReturn/bexio-export) | Saves your bexio accounting data, PDFs and files to your own computer in open formats |
| [Mundart Diktat](https://github.com/LucaKern/mundart-diktat) | Speak Swiss German, get High German text. Runs offline on the Mac, early version |

## Security research

I reported a crash in [cbor2](https://github.com/agronholm/cbor2), a Python library for reading and writing CBOR data. The maintainer published it as [GHSA-ffh5-vwcq-7ccw](https://github.com/agronholm/cbor2/security/advisories/GHSA-ffh5-vwcq-7ccw) and credited me. The details are in my [write-up](https://github.com/LucaKern/security-research).

## Fixes I've proposed to other projects

- **Command line tools in Rust:** `diff -n` for [uutils/diffutils](https://github.com/uutils/diffutils/pull/482), `xargs --process-slot-var` for [uutils/findutils](https://github.com/uutils/findutils/pull/1187) and the order of `split --filter` in [uutils/coreutils](https://github.com/uutils/coreutils/pull/18123)
- **Python:** a missed warning in [pylint](https://github.com/pylint-dev/pylint/pull/12323) and valid VAT numbers in [Faker](https://github.com/joke2k/faker/pull/2700)
- **JavaScript and TypeScript:** numbers in mixed fonts in [KaTeX](https://github.com/KaTeX/KaTeX/pull/4416) and `xargs` support in [Knip](https://github.com/webpro-nl/knip/pull/2846)
- **Swiss projects:** material lists in the camp planner [eCamp](https://github.com/ecamp/ecamp3/pull/11781)

[See where each one stands](https://github.com/search?q=author%3ALucaKern+type%3Apr+is%3Apublic+-org%3ADeepReturn+-user%3ALucaKern&type=pullrequests)

---

I work with Claude Code on most of this. Questions, bug reports and ideas are welcome as an issue in any of the projects, in German or English.
