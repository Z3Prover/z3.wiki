
# Information  
* Z3 is an SMT solver and supports the [SMTLIB](http://smtlib.cs.uiowa.edu/) format.
* Try Z3 in your [browser](https://microsoft.github.io/z3guide).
* Browse Z3 Q&A at [Stack Overflow](http://stackoverflow.com/questions/tagged/z3)
* Read our [FAQ](FAQ)
* [Tutorials and Documentation](Documentation)

# On the web
* [Checking Firewalls](https://medium.com/@ahelwer/checking-firewall-equivalence-with-z3-c2efe5051c8f) by Andrew Helwer.
* [Z3 in Dynamics Product Configurator](https://blogs.msdn.microsoft.com/axmfg/2018/07/11/product-configuration-performance-with-z3/) by Dennis Conrad.
* [Quick Introduction to SAT/SMT solvers and symbolic execution](https://yurichev.com/writings/SAT_SMT_draft-EN.pdf) An excellent source of well-worked through and motivating examples of using Z3's python interface.
* [Ransomware and Z3](https://0xec.blogspot.com/2016/04/reversing-petya-ransomware-with.html) by 0xec.
* [IDE](http://www.fdi.ucm.es/profesor/fernan/ACIDE/html/z3.html) for Z3 based on ACIDE
* [Leo de Moura's Blog](http://research.microsoft.com/en-us/um/people/leonardo/blog.html)
* [Python symbolic exploration using Z3](https://github.com/thomasjball/PyExZ3)

# Background
* [Programming Z3, a tutorial](https://z3prover.github.io/papers/programmingz3.html).
* [Z3 internals, a tutorial](https://z3prover.github.io/papers/z3internals.html). 
* [Diagnosing Z3 proof failures](http://fstar-lang.org/tutorial/book/under_the_hood/uth_smt.html#understanding-how-f-uses-z3).
* Browse our [Slides](Slides), read our [Papers](Publications)
* Papers citing Z3 at [Google Scholar](http://scholar.google.com/scholar?cites=4828743947843773221&as_sdt=5,48&sciodt=0,48&hl=en)


# Source Code
* Is here on [github](https://github.com/Z3Prover/z3).

*REMARK:* _master_ is the official branch and all new contributions including bugfixes are added to _master_ directly. _pure_ and _unstable_ are branches that are kept only as backups and should not be used. All other branches should be viewed as "work in progress", they may contain unstable and/or untested code. 


# Platforms
* Supported platforms: Windows, OSX, Linux (Ubuntu, Debian), and FreeBSD
* Download [source & binary releases](https://tracker.iplocation.net/hrtn/) (or [here](https://tracker.iplocation.net/hrtn/))
* Download [automatically compiled nightly binaries](https://github.com/Z3Prover/bin/tree/master/nightly) (may be unstable)
* Z3 source code can be compiled using Visual Studio, g++ and clang++

# External bindings
Contact the creator of the package for any support issues.
* [guile-z3](https://git.lepiller.eu/guile-z3)
* [NuGet](https://www.nuget.org/packages/Microsoft.Z3.x64/)
* [OCaml](https://opam.ocaml.org/packages/z3/)
* [Python/Pip](https://pypi.org/project/z3-solver/)
* [Rust](https://docs.rs/z3/)
* [Vcpkg](https://github.com/Microsoft/vcpkg/tree/master/ports/z3)
* [Ruby](https://github.com/taw/z3)

# Power Tools
* The [Axiom Profiler](https://github.com/viperproject/axiom-profiler-2) currently developed by ETH Zurich

# License
The Z3 downloads on this site are available from [github](https://github.com/Z3Prover/z3) under the [MIT license](https://github.com/Z3Prover/z3/blob/master/LICENSE.txt).

# Contribute
There are many ways to contribute to Z3.

* Engage with other Z3 users and developers on [Stack Overflow](http://stackoverflow.com/questions/tagged/z3).
* Contribute tests and benchmarks to [z3test](https://github.com/Z3Prover/z3test).
* Contribute code. 
* For more information see [contribution guidelines](Contribution-Guidelines).

We initially released the Z3 source code because it  complements our research papers, and may help others to clarify misunderstandings, dispute claims made in our papers, experiment new ideas, reproduce our results, and advance the state-of-the-art.