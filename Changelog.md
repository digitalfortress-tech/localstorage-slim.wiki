**v2.7.1 (15 avril 2024)**
- 🏷️🩹 fix: typing info for localConfig 
- 💸 Update open-collective funding info 
- 💸 Update funding info

**v2.7.0 (01 Nov 2023)**
- Fix a bug in ls.flush(). Credits: @Res260

**v2.6.0 (13 Sep 2023)**
- Fix exception handling when 3rd-party cookies are disabled

**v2.5.0 (01 Sep 2023)**

- 🔖 minor version bump to v2.5.0. Closes #25 
- 📄 docs: add link to downloads ref 
- 📝 docs: add details about the new storage config option 
- ✨✅ feat: flush items set by ls alone, add unit tests 
- ✨ feat: return raw value for get API when value is set by external libs 
- 🐛 fix: catch parsing error for values written to ls by external libs 
- ♻️ chore: refactor obfus to encryptor 
- ♻️ chore: refactor memoryStore into a helper instead of an IIFE 
- 🚧 chore: temporary fallback to in memory store 
- 🏷️ chore: update localConfig types 
- 🩹 fix: fallback to custom storage correctly 
- ✨🗑️ chore: deprecate in memory store, allow using sessionStorage Fixes #16 
- ✨🔥🗑️ feat: setup inmemory store, add possibility to use sessionStorage, deprecate LSsupport check 
- ✨🚧 feat: add a fallback store 
- 👷 feat: replace travisCI with circleCI


**v2.4.0 (10 Feb 2023)**
- 🗑️ chore: remove unused param in catch block
- ⏪️ chore: revert target to support webpack and older versions of rollup
- 📝 docs: add cdn hits badge
- ⚡️ chore: update target build
- ⬆️ chore: upgrade npm dev deps

**v2.3.0 (June 6th 2022)**
- 🔨 Update issue template, PR template, funding info 
- 📝 docs: fix typos, make more intuitive 
- ⚡️🩹 early check for ttl, improve perf 
- 🔧 npm audit fixes 
- 📝 docs: Add donate via paypal shield 
- 📝 update github issue template 
- Setup code scanning analysis workflow

**v2.2.0 (Nov 8th 2021)**
- 🐛 Fix SupportLS function

**v2.1.1 (Aug 30th 2021)**
- chore: correct the browser field in the `package.json` file

**v2.1.0 (Aug 17th 2021)**
- 📝 docs: add working screenshot
- ⚡️ chore: optimise flush on init, deprecate check-flag

**v2.0.0 (July 18th 2021)**
- 📝 docs: clarify configuration types
- ✅🎨 test: add cipher tests, optimize others
- ✨ feat: add decrypt flag
- 📝 docs: mention support for different ciphers
- ⚡️ test: improve timings
- ✅ ➕ add crypto-js, test with AES encryption
- 📝 docs: add link to localstorage encryption
- ✅ add tests to verify encryption of objects and arrays
- ✅ fix encryption/decryption tests
- 🐛 fix default encryption of objects, arrays 

**v1.9.7 (July 8th 2021)**
- 🏷️ export custom type definitions correctly

**v1.9.5 (July 6th 2021)**
- 🐛 Fix library export
- 🏷️ Fix types of default export
- 📝 update downloads badge
- 🏷️ link types

**v1.9.2 (June 17th 2021)**
- chore: improve verification for LocalStorage support

**v1.9.1 (May 14th 2021)**
- chore: update make recipe
- fix: JSON.parse() in flush() throws an error
- docs: correct the import statement

**v1.9.0 (April 29th 2021)**
- chore: use generics for types
- docs: clarify flush API method
- chore: move repo homepage to organisation
- docs: fix number of args for `set()`

**v1.8.0 (Mar 22nd 2021)**
- docs: update readme
- chore: refactor `enableEncryption` to `encrypt`

**v1.7.0 (Mar 11th 2021)**
- docs: add api method `flush()`
- feat: flush on init internally, deprecate config option `flushOnInit`
- test: fix tests for flush method
- feat: fix flush method and add relevant tests
- test: verify that ttl is not encrypted
- feat: when encryption is enabled, do not encrypt ttl
- feat: Add `flush()` method, `flushOnInit` config option
- chore: optimize obfus fn, update readme

**v1.6.0 (Mar 9th 2021)**
- docs: add docs for newly added API methods
- fix: use correct `enableEncryption` flag
- feat: add `clear()`, `remove()` methods
- docs: fix minor readme mixups

**v1.5.0 (Mar 5th 2021)**
- feat: flatten `config` args, update docs
- Refactor `global_ttl` and `global_encrypt` to `ttl` and `encryption` respectively
- docs: fix readme, add keywords

**v1.4.0 (Mar 4th 2021)**
- docs: update readme with encryption info
- Add tests for encryption
- Add possibility to only encrypt/decrypt data individually
- Optimise obfuscator
- create scaffold for clear API method
- feat: allow setting global encryption/decryption
- feat: add basic obsfucation
- feat: implement basic string encryption

**v1.3.0 (Feb 28th 2021)**
- test: use UTC string
- chore: Use gmt time, lint
- fix: handle cases where keys could overlap
- docs: Fix link  in doc

**v1.2.0 (Feb 27th 2021)**
- Allow setting a `global_ttl` option
- Update docs

**v1.1.0 (Feb 27th 2021)**
- unexpose `flush()`
- Update Readme.md

**v1.0.0 (Feb 27th 2021)**
- Add Premiere version