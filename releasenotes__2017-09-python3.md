## 2017.901.0 release

**milestone**: [2017-09 release](https://api.github.com/repos/prjemian/spec2nexus/milestones/7)

section | number
-----  |  -----
New Tags |  1
Pull Requests |  1
Issues |  5
Commits |  29

### Tags

* [5b3f849](https://github.com/prjemian/spec2nexus/releases/tag/2017.901.4) 2017.901.4: Python 3 now supported

### Pull Requests

* [#111](https://github.com/prjemian/spec2nexus/pull/111) (merged) Change raise statements to use parens around arguments.  Affects issue #62

### Issues

* [#62](https://github.com/prjemian/spec2nexus/issues/62) support Python3
* [#95](https://github.com/prjemian/spec2nexus/issues/95) document final release steps
* [#107](https://github.com/prjemian/spec2nexus/issues/107) Problems accessing SpecDataFileScan.data
* [#112](https://github.com/prjemian/spec2nexus/issues/112) merge py3-62 branch
* [#114](https://github.com/prjemian/spec2nexus/issues/114) travis-ci for python 3.5 & 3.6

### Commits

* [74a6e53](https://github.com/prjemian/spec2nexus/commit/74a6e537bc93e97ff364330e3aaf99674f0d8a60) now: Release Notes
* [cbfe9e5](https://github.com/prjemian/spec2nexus/commit/cbfe9e56ef28881414e6b9fa3cb9b1e64a736c19) Change raise statements to use parens around arguments.
* [fa2f499](https://github.com/prjemian/spec2nexus/commit/fa2f4990dede497aeb0c762451d05ef6b5a74eb6) Fix print lines
* [e55b602](https://github.com/prjemian/spec2nexus/commit/e55b6024a21d2c28ff24fe40b245b8eb9a82aedb) Fix print lines for Python 3
* [04acc22](https://github.com/prjemian/spec2nexus/commit/04acc22db17b8441067de8328bc5fd0c30ad0250) Fix 'except ValueError, _exc' to 'except ValueError as _exc' for Python
* [280dcef](https://github.com/prjemian/spec2nexus/commit/280dcef5fc220e16e7879905b96c72291ce4453e) Fix relative import which will break in Python 3
* [2eb4ba2](https://github.com/prjemian/spec2nexus/commit/2eb4ba2d2839967b787ce81d572c37a7f8b64f3f) Change relative imports to absolute to make Python 3 compatible.
* [ad2e954](https://github.com/prjemian/spec2nexus/commit/ad2e954af83ce8279e9da43f87a412fd9570b9ac) Fix definition for utils import
* [28f80ca](https://github.com/prjemian/spec2nexus/commit/28f80cab6b2902b6c7aa1b0e873861a0e3160283) Changes to sort in getScanNumbers and getScanNumbersChronological.
* [4991cb4](https://github.com/prjemian/spec2nexus/commit/4991cb4594100106b6247f730f2a71cb129bb5db) Merge pull request #111 from JPHammonds/master
* [4bf7098](https://github.com/prjemian/spec2nexus/commit/4bf70988f7babbf003adf36ef9633393037fad0f) WIP refs #62 #112
* [6ef8540](https://github.com/prjemian/spec2nexus/commit/6ef85401e8c2483ff1ff519695ca252ca5c627ef) WIP #62 and #112 unicode strings
* [24babc6](https://github.com/prjemian/spec2nexus/commit/24babc6995043dc097d3a72458caf13d71ed0c87) easier way to make a NeXus link
* [243a35f](https://github.com/prjemian/spec2nexus/commit/243a35f3464d8d8c51cce793ca5149c9157f80c5) easier way to make a NeXus link
* [5be492b](https://github.com/prjemian/spec2nexus/commit/5be492beacfe18246653abc601c12ccf379169a5) not needed now
* [de9feee](https://github.com/prjemian/spec2nexus/commit/de9feeeaf42766259b0b28e78d71d42d47663f32) WIP refs #62 and #112 : from py3-62 branch
* [a33f2b3](https://github.com/prjemian/spec2nexus/commit/a33f2b3c873ab842a89720bb3853d16bd875a74b) EOL fix
* [95bb60f](https://github.com/prjemian/spec2nexus/commit/95bb60f66f57a001f88e9437652da9f7febb16ce) fixes #62 : map() must be wrapped by list()
* [4f1cb8f](https://github.com/prjemian/spec2nexus/commit/4f1cb8f26df398b5c8669c75b5503684a463d9b7) gather more history
* [03c1d16](https://github.com/prjemian/spec2nexus/commit/03c1d16cae85f02c3221be74a37a0c2cd2755581) refs #114 - general for any version
* [ed9b330](https://github.com/prjemian/spec2nexus/commit/ed9b330f8b2fabf843794a82090cb8b5e78e5d51) fixes #114 - add requirements.txt file
* [0ccd3a5](https://github.com/prjemian/spec2nexus/commit/0ccd3a547fc08a1ba98def9d8f31fd636aa35f44) #114 using conda -> no requirements.txt
* [d0b2fe8](https://github.com/prjemian/spec2nexus/commit/d0b2fe833826997cf23ab32b1513b4fcb20747fc) #114 : cleanup
* [e007b1b](https://github.com/prjemian/spec2nexus/commit/e007b1ba0169b50dab6875762109191d5b383da0) #114 a good idea that did nto work
* [dbfc6ad](https://github.com/prjemian/spec2nexus/commit/dbfc6addc84c63a178c52754f70d13865e229147) #95 copied from NeXus definitions
* [1e1a79b](https://github.com/prjemian/spec2nexus/commit/1e1a79bcc1ddea654e8e5c8b5f8c05d6f1c2c483) #95 need PyGitHub package
* [edc764e](https://github.com/prjemian/spec2nexus/commit/edc764eca9b4a3b1267a8d8c73b39f1d14b31e6f) need creds to get info for notes
* [d9b58a0](https://github.com/prjemian/spec2nexus/commit/d9b58a0fdb3c8462ac89da5aa5a059b5751acd37) #95 ignore drafts of release notes
* [bffcbba](https://github.com/prjemian/spec2nexus/commit/bffcbbab01182b5f096921dee69b3dae1cbcea0f) fixes #107: it's all about delimiters
