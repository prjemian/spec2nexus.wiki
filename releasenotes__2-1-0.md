## v2.1.0

It takes a couple steps to upgrade an existing conda installation from version 2017.nnnn to newer version 2.1.0

- add a declaration of `spec2nexus < 2000` in the `conda-meta/pinned` file in the conda environment
- `conda update -c prjemian spec2nexus` (should change to 2.1.0)

It may still be necessary to uninstall and reinstall spec2nexus to effect an update:

	conda uninstall -y spec2nexus
	conda install -c prjemian spec2nexus

**milestone**: [v2.1.0](https://api.github.com/repos/prjemian/spec2nexus/milestones/8)

section | number
-----  |  -----
New Tags |  4
Pull Requests |  1
Issues |  12
Commits |  77

### Tags

* [df5c8e7](https://github.com/prjemian/spec2nexus/commit/df5c8e7533ae2d8b17dc52205acf5f0e406fd589) 2.1.0
* [c85aaf0](https://github.com/prjemian/spec2nexus/commit/c85aaf08f673d8dacd368d589f710167642fd1eb) 2.1.0rc1
* [876563f](https://github.com/prjemian/spec2nexus/commit/876563f342c1f2780ee67eeca349d769c9d1d8ba) 2019.0321.0
* [685b1e6](https://github.com/prjemian/spec2nexus/commit/685b1e6ccdb16785c140e18b80f51dc2b7c4ffcb) 2019.0422.0

### Pull Requests

* [#132](https://github.com/prjemian/spec2nexus/pull/132) (merged) plugin support for #MD control lines (apstools.SpecWriterCallback)

### Issues

* [#116](https://github.com/prjemian/spec2nexus/issues/116) process data from spock
* [#117](https://github.com/prjemian/spec2nexus/issues/117) #E int vs float
* [#118](https://github.com/prjemian/spec2nexus/issues/118) transform README.rst to README.md
* [#119](https://github.com/prjemian/spec2nexus/issues/119) spec2nexus does not read metadata properly for USAXS
* [#120](https://github.com/prjemian/spec2nexus/issues/120) problem building html documentation
* [#125](https://github.com/prjemian/spec2nexus/issues/125) fluorescence spectra in files for RSM3D
* [#128](https://github.com/prjemian/spec2nexus/issues/128) ValueError: invalid literal for int() with base 10: '35.1'
* [#129](https://github.com/prjemian/spec2nexus/issues/129) specplots not updating for USAXS
* [#130](https://github.com/prjemian/spec2nexus/issues/130) update the conda packaging recipe
* [#131](https://github.com/prjemian/spec2nexus/issues/131) plugin support for #MD control lines for USAXS instrument
* [#133](https://github.com/prjemian/spec2nexus/issues/133) support user control line "#U " with plugin
* [#134](https://github.com/prjemian/spec2nexus/issues/134) update copyright date

### Commits

* [4daebb5](https://github.com/prjemian/spec2nexus/commit/4daebb5bdfebb95f972369c4a589a9f7ab7f1756) landscape.io
* [225e20e](https://github.com/prjemian/spec2nexus/commit/225e20e80900d033187af4a374b32aafe5cad067) #116 representative data file
* [05dc06e](https://github.com/prjemian/spec2nexus/commit/05dc06e53fd339646fb855cb41fa82eb6b5affba) python versions badge
* [af52e00](https://github.com/prjemian/spec2nexus/commit/af52e00575fb10dd28816b859b6099cc2ad49f6b) #119 example SPEC file and start test code
* [eda425d](https://github.com/prjemian/spec2nexus/commit/eda425d9a419cbe7282e4e7830ba29b0a0301318) data file is not executable
* [fb02477](https://github.com/prjemian/spec2nexus/commit/fb02477d338665a2f375ead79d191971f47d5be2) #119 test code agrees the problem exists now
* [55a9d37](https://github.com/prjemian/spec2nexus/commit/55a9d378b9a2a36cf8afacbc8cf1260d22478a00) typo
* [d4eb61d](https://github.com/prjemian/spec2nexus/commit/d4eb61d445aac06c311bfb3673ecda171d51ebbd) fixes #119, refs #117
* [d93cecf](https://github.com/prjemian/spec2nexus/commit/d93cecfe44aeb26233073bf446327b113c8ba6ce) #119 `#H` label delimiters
* [0ad8aa6](https://github.com/prjemian/spec2nexus/commit/0ad8aa61644f84e992a8076af4ff627a5d7e9e84) fixes #117
* [2524e56](https://github.com/prjemian/spec2nexus/commit/2524e56570758bc6b0522189c8c097663651702e) handle unicode in Py3
* [8395f50](https://github.com/prjemian/spec2nexus/commit/8395f5089232cae93ef34738bfa454aa95801f49) eclipse
* [527507d](https://github.com/prjemian/spec2nexus/commit/527507d1540c3e006b0997e6a243c2f1049820bc) example file to read: new SCA & UXML plugin case
* [412ea96](https://github.com/prjemian/spec2nexus/commit/412ea962051b68be72ee77cd6e0dc59662e34985) generic code to debug a sphinx-build
* [5278cd7](https://github.com/prjemian/spec2nexus/commit/5278cd779ab26f73a66145c75da649c5b8a6a736) fixes #120
* [a135264](https://github.com/prjemian/spec2nexus/commit/a13526460da5344904d74b36b0e4dfb3f46ad818) ignore sphinx internal product
* [5f0ff94](https://github.com/prjemian/spec2nexus/commit/5f0ff94992dc2c2c216f4b2ff423f679b8a4ff0a) reST syntax
* [7078309](https://github.com/prjemian/spec2nexus/commit/7078309b1a256d7eab55f61c6309fe5ee0e297ed) match current Makefile use
* [c9e42c7](https://github.com/prjemian/spec2nexus/commit/c9e42c7447ad5cacf26fafc006f9a8c468b20e70) history
* [5441f38](https://github.com/prjemian/spec2nexus/commit/5441f3870d338d59cc168c6a1852b1c476429cf0) Zenodo provides a DOI
* [13c7b67](https://github.com/prjemian/spec2nexus/commit/13c7b671e34ad5d0584985e4deee46ad00fa2162) formatted zenodo DOI
* [ac27484](https://github.com/prjemian/spec2nexus/commit/ac2748448dda040e5c8783d9f0b5df8d9222269f) DOC
* [4a33529](https://github.com/prjemian/spec2nexus/commit/4a3352954bd117876b9d1cd8236881a0bbfec862) #118 rename & translate the file
* [8cb9d40](https://github.com/prjemian/spec2nexus/commit/8cb9d40a89020b1c2fd8f05de7f8e06c6377d319) #118 change the references
* [50303e1](https://github.com/prjemian/spec2nexus/commit/50303e1a033e9f039db914bb2ced4987d2798465) BUG
* [72b14cd](https://github.com/prjemian/spec2nexus/commit/72b14cdac046e51cb777e1160e90a8829faf8aea) #118 DOC
* [eda09f3](https://github.com/prjemian/spec2nexus/commit/eda09f3c53a889579dae27ffa3c38bdcab28cfe4) #118 DOC
* [174df9a](https://github.com/prjemian/spec2nexus/commit/174df9a4f13cf3fd2158573b9b11f498e61fdbf8) #118 DOC
* [bbc8d47](https://github.com/prjemian/spec2nexus/commit/bbc8d47c943386f6f16d9bb7b9cd00368e1b56be) fixes #118 DOC
* [af4a32c](https://github.com/prjemian/spec2nexus/commit/af4a32c9743d56224d3ae1e84ffa78f38315c53a) #118 show how to install
* [afa438e](https://github.com/prjemian/spec2nexus/commit/afa438e28afa65eacad85c0893050894d6bf29af) fixes #130
* [876563f](https://github.com/prjemian/spec2nexus/commit/876563f342c1f2780ee67eeca349d769c9d1d8ba) BLD prepare to tag 2019.0321.0
* [422a11d](https://github.com/prjemian/spec2nexus/commit/422a11ddc0f6c6269957bc03f3637ccea3593633) DOC add py37 to list
* [8ae469d](https://github.com/prjemian/spec2nexus/commit/8ae469db31f1a25aa887756d4401be700255130a) DOC - force conda badge update
* [8968d4f](https://github.com/prjemian/spec2nexus/commit/8968d4ffd8b826297d41eb3fdeb549946256c247) badge still not update, break it ...
* [eb0f408](https://github.com/prjemian/spec2nexus/commit/eb0f4087240785584cc7c9cc0cc4c499a21b6484) ... and remake it
* [f03c485](https://github.com/prjemian/spec2nexus/commit/f03c485b6faa3c61005d90aea1e3ba3e90dde872) maybe this...
* [3e9a655](https://github.com/prjemian/spec2nexus/commit/3e9a655d8e0458420a4ff8bb93d1f0c61818c943) #131 example file
* [c033bf6](https://github.com/prjemian/spec2nexus/commit/c033bf665592e989648bd6be7873663cde759fe5) DOC #131
* [c518145](https://github.com/prjemian/spec2nexus/commit/c5181459e49df625cc3816c06111bf8fa8dd9e63) #131 interpret #MD control lines as text
* [5819e74](https://github.com/prjemian/spec2nexus/commit/5819e744009f4fb06236c6eb093cfbae7a6db113) #131 basic unit test for MD
* [01f05c2](https://github.com/prjemian/spec2nexus/commit/01f05c27af4e9a9bf8ed71f8d77108f40a9d454a) #131 integrate MD into unit tests suite
* [db43a66](https://github.com/prjemian/spec2nexus/commit/db43a6635008230bef5f17e268b9c12ed653354f) #131 TODO
* [e6b5264](https://github.com/prjemian/spec2nexus/commit/e6b5264c60ae7652da3f3c555d125d5e59ba553c) #131 a badly-formed #MD control line
* [acac041](https://github.com/prjemian/spec2nexus/commit/acac041f35f8cbd8b60fa2b6375d4d4164e26d2f) #131 support badly-formed #MD control lines
* [49b8cee](https://github.com/prjemian/spec2nexus/commit/49b8ceeb04bca8daa5cf7e6a8765bdceb9d5f48b) #131 write to NeXus/HDF5 file
* [72fa0a8](https://github.com/prjemian/spec2nexus/commit/72fa0a858c84d26535df5f65b48da4f77f907d2d) #131 test the NeXus/HDF5 file
* [62199a6](https://github.com/prjemian/spec2nexus/commit/62199a6317de440272ae5c041aa2e93e3d3a0142) Merge pull request #132 from prjemian/MD-plugin-131
* [685b1e6](https://github.com/prjemian/spec2nexus/commit/685b1e6ccdb16785c140e18b80f51dc2b7c4ffcb) prepare to tag
* [c84761b](https://github.com/prjemian/spec2nexus/commit/c84761b8422175c6dc72c2a0c22ff6db2ac605db) modernize these notes
* [e9dc3f0](https://github.com/prjemian/spec2nexus/commit/e9dc3f0cfedae127366c95547205b7666d3860e9) #133 add to test data
* [aecc607](https://github.com/prjemian/spec2nexus/commit/aecc607ec84b4fa74804c2ebadf4feb99c28a33e) #133 process control line
* [718bf14](https://github.com/prjemian/spec2nexus/commit/718bf14a45fbb7692b9822618aa5500b1c29102a) #133 test for #U in data file
* [624d76c](https://github.com/prjemian/spec2nexus/commit/624d76ce0201a41fcbc2c560cb99a99baf079b33) whitespace removed
* [f868119](https://github.com/prjemian/spec2nexus/commit/f868119a11b602ca51f45c62f0f66c103e4fa21f) #133 test NeXus file
* [dd491b3](https://github.com/prjemian/spec2nexus/commit/dd491b30c0ff0c528c87e5124609584fdc59af74) fixes #133
* [f653eb5](https://github.com/prjemian/spec2nexus/commit/f653eb564ddb6feb1f312544d29ccb2536ad55a3) #133 DOC
* [37c2b25](https://github.com/prjemian/spec2nexus/commit/37c2b253ee12a4676fcb02b7a4bc089f28cba7f1) #121 import is not needed
* [304b0fe](https://github.com/prjemian/spec2nexus/commit/304b0fe821d8824bb941ee2154968929c9ba7aeb) fixes #134
* [ac59c11](https://github.com/prjemian/spec2nexus/commit/ac59c11e59c37c156ab86e858a7d945192258c34) DOC #133
* [6213666](https://github.com/prjemian/spec2nexus/commit/6213666e112e12ea870db20a9330d16f92546d7a) #128 unit test for problem
* [19c3108](https://github.com/prjemian/spec2nexus/commit/19c31084ba94cac492c4a495a23debac68610d49) fixes #128
* [f6e29cd](https://github.com/prjemian/spec2nexus/commit/f6e29cd6432210ca57521f183158bc0cc8dec9a9) #123 create unit test for the problem
* [954d8d8](https://github.com/prjemian/spec2nexus/commit/954d8d81f264c5e8b796bb2c9ce39b338adb45fc) #123 existential problem solved, more code must change
* [fb1283c](https://github.com/prjemian/spec2nexus/commit/fb1283c8120da4d20e9a51323f025edee39ce211) #123 make a file header if none exists
* [8b08b32](https://github.com/prjemian/spec2nexus/commit/8b08b321398ea952be56b8dfe45b18b837a54c22) #123 make file header when none exists
* [d4f831f](https://github.com/prjemian/spec2nexus/commit/d4f831f3c5192518dd679bae19d856bd024faa80) #123 WIP
* [ef0e578](https://github.com/prjemian/spec2nexus/commit/ef0e57805889b7ee02ff205fa6bf6483bc346698) #123 back out d4f831f
* [0d2815d](https://github.com/prjemian/spec2nexus/commit/0d2815d5dca61a35b970c2a2b07b2e7ee32e78cc) #123 back out 8b08b32
* [be73e7a](https://github.com/prjemian/spec2nexus/commit/be73e7a2878c02c93a0a4272984d4fb0d45bbfdd) #123 back out fb1283c
* [6b448b8](https://github.com/prjemian/spec2nexus/commit/6b448b83ba0644428fd4d6cb2f69f4925b3f0b83) #123 back out 954d8d8
* [f586d44](https://github.com/prjemian/spec2nexus/commit/f586d44c4b61f77af12e054b8526281fe6f815d6) #123 back out f6e29cd
* [013dc3e](https://github.com/prjemian/spec2nexus/commit/013dc3e25e7349d97b6cdb2cdef082248b0cec80) fixes #129
* [c85aaf0](https://github.com/prjemian/spec2nexus/commit/c85aaf08f673d8dacd368d589f710167642fd1eb) #135
* [a06a0be](https://github.com/prjemian/spec2nexus/commit/a06a0befe5eb7baf6d6eab103b26a1334d44f2b3) #135
* [b868ae7](https://github.com/prjemian/spec2nexus/commit/b868ae7458318c2baadfbce763d4f4a9db0d34a9) #135
* [df5c8e7](https://github.com/prjemian/spec2nexus/commit/df5c8e7533ae2d8b17dc52205acf5f0e406fd589) #135 restore

