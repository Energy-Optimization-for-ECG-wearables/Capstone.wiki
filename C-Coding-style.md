## Guiding questions
* What is C coding style and do we really need one?
* When there are many coding styles, which do we follow?
* What are some of the things which we need to take note, when working with embedded systems?

## C-Coding styles
* https://github.com/MaJerle/c-code-style

## C Utility
* https://github.com/MaJerle/lwutil

## Awesome C libraries and tools
* https://github.com/oz123/awesome-c
* https://github.com/uhub/awesome-c
* https://github.com/nothings/single_file_libs
* https://github.com/nothings/stb

| library [from stb ](https://github.com/nothings/stb)                       | description                                                       |
| -------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| [stb_ds.h](https://github.com/nothings/stb/blob/master/stb_ds.h)           | typesafe dynamic array and hash tables for C, will compile in C++ |
| [stb_sprintf.h](https://github.com/nothings/stb/blob/master/stb_sprintf.h) | fast sprintf, snprintf for C/C++                                  |
| [stb_sprintf.h](https://github.com/nothings/stb/blob/master/stb_sprintf.h) | fast sprintf, snprintf for C/C++                                  |

* https://www.reddit.com/r/C_Programming/comments/32iwtv/what_are_your_picks_for_the_best_c_libraries/
* [Other lists](https://github.com/nothings/single_file_libs#other-lists)
    Also you might be interested in other related, but different lists:
    * [clib](https://github.com/clibs/clib/wiki/Packages): list of (mostly) small single C functions (licenses not listed)
    * [CCAN](https://ccodearchive.net/list.html): package of lots of shareable C functions (mixed licenses)

### What are your picks for the best C libraries

* Standard libraries
```c
#include<stdio.h> // of course
#include <stdlib.h> // also of course
#include <string.h>
#include <ctype.h>
```




* https://www.reddit.com/r/C_Programming/comments/83s7o8/awesome_c_a_curated_list_of_c_good_stuff/
    * https://github.com/inputsh/awesome-c

## FAQ
* [Do you have any advice on how to create my own single-file library?](https://github.com/nothings/stb#do-you-have-any-advice-on-how-to-create-my-own-single-file-library)
    * Yes. https://github.com/nothings/stb/blob/master/docs/stb_howto.txt
* [JSON Parsing](https://github.com/nothings/single_file_libs#json-parsing)
    * There are a lot of JSON parsers listed here. For some analysis and performance results, check out https://github.com/miloyip/nativejson-benchmark