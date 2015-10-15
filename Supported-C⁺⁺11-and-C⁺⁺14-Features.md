This is a table of [C++11](https://en.wikipedia.org/wiki/C%2B%2B11)/[14](https://en.wikipedia.org/wiki/C%2B%2B14) features and whether we can use them or not.  In general, only features which are supported by all of our minimum supported compilers are allowed.

*If a feature is not listed in this table, it is considered supported.*

Compilers:

* **VS** - Visual Studio 2015
* **GCC** - GCC 4.8.4
* **Clang** - Clang 3.3 (with libstdc++ 4.8.0)

:white_check_mark: Supported |
:warning: Supported, with limitations |
:x: Unsupported |
:grey_question: Unknown

Feature | Can use? | &nbsp; | VS | GCC | Clang | Comments
------- | -------- | --- | --- | --- | ----- | ---
`auto` | :white_check_mark: | | :white_check_mark: | :white_check_mark: | :white_check_mark:
`constexpr` | :warning: | | :warning: | :white_check_mark: | :white_check_mark: | [No extended constexpr](http://blogs.msdn.com/b/vcblog/archive/2015/06/02/constexpr-complete-for-vs-2015-rtm-c-11-compiler-c-17-stl.aspx)
`default` functions | :white_check_mark: | | :white_check_mark: | :white_check_mark: | :white_check_mark:
`delete` functions | :white_check_mark: | | :white_check_mark: | :white_check_mark: | :white_check_mark:
`[[deprecated]]` | :x: | | :white_check_mark: | :x: | :x: | [GCC 4.9](https://gcc.gnu.org/gcc-4.9/changes.html), [Clang 3.4](http://llvm.org/releases/3.4/tools/clang/docs/ReleaseNotes.html)
Lambdas | :white_check_mark: | | :white_check_mark: | :white_check_mark: | :white_check_mark:
`nullptr` | :white_check_mark: | | :white_check_mark: | :white_check_mark: | :white_check_mark:
Range `for` | :white_check_mark: | | :white_check_mark: | :white_check_mark: | :white_check_mark:
**Uniform initialization** | | | | | |
&nbsp;&nbsp;&nbsp;&nbsp;Local vars | :white_check_mark: | | :white_check_mark: | :white_check_mark: | :white_check_mark:
&nbsp;&nbsp;&nbsp;&nbsp;Default params | :white_check_mark: | | :white_check_mark: | :white_check_mark: | :white_check_mark: | [GCC PR c++/60367](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=60367)
&nbsp;&nbsp;&nbsp;&nbsp;Return value | :white_check_mark: | | :white_check_mark: | :white_check_mark: | :white_check_mark:

Standard library:

Feature | Can use? | &nbsp; | VS | libstdc++ | Comments
------- | -------- | --- | --- | --- | ----- | ---
`std::make_unique` | :x: | | :white_check_mark: | :x: | [libstdc++ 4.9](https://gcc.gnu.org/gcc-4.9/changes.html)
`std::optional` | :x: | | :x: | :x: | Use `boost::optional`
`std::put_time` | :x: | | :white_check_mark: | :x: | [libstdc++ PR 54354](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=54354)

References:

* http://blogs.msdn.com/b/vcblog/archive/2013/12/02/c-11-14-core-language-features-in-vs-2013-and-the-nov-2013-ctp.aspx
* http://blogs.msdn.com/b/vcblog/archive/2014/11/17/c-11-14-17-features-in-vs-2015-preview.aspx