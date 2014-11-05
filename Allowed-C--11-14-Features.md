This is a table of [C++11](https://en.wikipedia.org/wiki/C%2B%2B11)/[14](https://en.wikipedia.org/wiki/C%2B%2B14) features and whether we can use them or not.  In general, only features which are supported by all of our minimum supported compilers are allowed:


Compilers:

  * **VS** - Visual Studio 2013 + Nov 2013 CTP
  * **GCC** - GCC 4.8
  * **Clang** - Clang 3.3

:white_check_mark: Supported |
:warning: Supported, but buggy |
:x: Unsupported |
:grey_question: Unknown

Feature | Can use? | &nbsp; | VS | GCC | Clang | Comments
------- | -------- | --- | --- | --- | ----- | ---
Test | :white_check_mark: | | :x: | :grey_question: | :white_check_mark:

