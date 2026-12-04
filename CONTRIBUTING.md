# Contributing to the OpenDMR languages

Thanks for translating. A language is used on radios people use on the air, so every change has to be looked at on a
radio before it is reviewed. The firmware's [CONTRIBUTING.md](https://github.com/va3bpf/OpenDMR/blob/develop/CONTRIBUTING.md)
has the general rules; these are the ones for this repository.

## 1. Issues help most

A wrong word, a text that doesn't fit or a missing translation is best reported in an issue: say the language, the
screen and what it should read. Changes to a language that has a maintainer (README) go through its maintainer.

## 2. Only tested pull requests

- Open a pull request only when the steps of [Adding a language](README.en.md#adding-a-language) are done:
  `check_lang.py` lists nothing, the language was written to a radio with the CPS, and you looked at the screens.
  Say in the description which radio and firmware you used and which screens you checked.
- A pull request that was not looked at on a radio is closed. So is a translation nobody who reads the language
  has checked (a machine translation as it came out).
- One language per pull request, so that each one can be checked by someone who reads it.
- Drafts are not reviewed, and a draft is closed automatically 7 days after it was opened. Open a new pull request
  when it is tested.

## 3. Licence

The translations are under OpenDMR's licence ([LICENSE](LICENSE)). Don't add text or fonts you may not share under it;
name the source of a font.
