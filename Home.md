# fping.py
### Looking Back
A lot has happened since I first forked 
[fping](https://github.com/schweikert/fping) and subsequently created fping.py.
I created the projects for specific job related work at the time, and I was
just getting my feet wet in learning Python. Anyone who has been developing in
Python for a while could probably tell that by looking at the code.

### Today - July 4, 2017
Since then I have learned a lot about developing in Python, I have changed
jobs, the upstream fping project has merged IP v4 and v6 functionality into a
single executable, added a number of other enhancements and is now at version
4.0.  These days I have almost no free time to spare on these projects, and my
current company has some... "restrictive" (not prohibitive) policies about
contributing code to the open source community.

### Thinking about the future of fping.py
I never really liked the concept of depending on a forked version of fping for
what amounts to a Python script wrapper for a compiled executable written in
C. For me, personally, this is not a sustainable path to try to maintain both
projects, especially keeping fping updated with the upstream code.

So, what does this mean for fping.py? I still think it has value. However,
how to move forward? Most likely, fping.py should be re-written from scratch
to be compatible with Python 2 and the latest Python 3, and based on the
current fping master branch (not on my custom, forked version).

### Challenges in moving forward
* Parsing fping output
    * Output is intended for humans with no options for output formats that can
    be readily consumed by programs (e.g. json, xml, csv, etc.)
    * Some output is to stderr, e.g. when passed a host name that cannot be
    resolved to an IP, and causes fping to exit with a non-zero status.
        * This requires python exception handling.
        * stderr output is not consistent across platforms, as the text output
        depends on the C header files supplied with that operating system. E.g.
        the name resolution error output is different between MacOS, Linux,
        etc., and some times even differs between different versions / flavors
        of those OS's.
        * Exit code status (e.g. when a host name cannot be resolved to an IP
        exit status is set to 2) in my opinion, should NOT be how certain
        results are handled, especially when multiple hosts are possible on the
        command line. IMHO, a separate status (e.g. unresolvable) should be
        added to to the stdout results list. The fact that I am not a C
        developer also prevents me from developing a solution that would be
        acceptable enough to create a PR for this.
    * Issues have already been submitted to the fping project, requesting
    program readable output, and even pull requests submitted (e.g. for json),
    but has not garnered even a response, let alone accepting and merging the
    the PR.
* Time - As I mentioned, just don't have enough personal time these days.

### Roadmap Items to Consider
* Break down components into more re-usable classes to permit greater
flexibility in handling the various fping options.
* Base on current fping output, or, use existing Python libraries to invoke
similar functionality.
* Open an issue for the upstream fping project, requesting that host name to
IP resolution failure be output with status to stdout instead of stderr. (I'm
not very hopeful, given history, that this will be taken up.)
* Create CLI executable companion to the existing Python class.