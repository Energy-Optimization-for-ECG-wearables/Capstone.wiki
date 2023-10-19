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
* https://www.reddit.com/r/C_Programming/comments/83s7o8/awesome_c_a_curated_list_of_c_good_stuff/
    * https://github.com/inputsh/awesome-c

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
### Categories:

  - general purpose
    - [data structures](#data-structures)
    - [string processing](#strings)
    - [scripting](#scripting)
    - [hashing](#hashing)
  - mathematics
    - [vector math](#vectors)
    - [geometry math](#geometry-math)
    - [general math](#math)
  - parsing
    - [JSON](#json)
    - [YAML](#yaml)
    - [CSV](#csv)
    - [other serialization](#serialization)
    - [argv argument processing](#argv)
    - [other parsing](#parsing)
  - graphics
    - [textmode](#graphics-text)
    - [2D graphics](#graphics-2d)
    - [3D graphics](#graphics-3d)
    - [3D geometry file processing](#geometry-file)
    - [image loading, saving, & processing](#images)
  - audio/video/data compression
    - [compression](#compression)
    - [audio processing & files](#audio)
    - [video](#video)
  - [videogames](#videogames)
  - operating system features
    - [files and filenames](#files--filenames)
    - [multithreading](#multithreading)
    - [networking](#network)
    - [hardware interfacing](#hardware)
  - debugging, profiling, testing
    - [debugging](#debugging)
    - [profiling](#profiling)
    - [unit testing etc.](#unit-testing)
  - other
    - [AI](#ai)
    - [cryptography](#crypto)
    - [user interface](#user-interface)
    - [miscellaneous](#miscellaneous)

## FAQ
* [Do you have any advice on how to create my own single-file library?](https://github.com/nothings/stb#do-you-have-any-advice-on-how-to-create-my-own-single-file-library)
    * Yes. https://github.com/nothings/stb/blob/master/docs/stb_howto.txt
* [JSON Parsing](https://github.com/nothings/single_file_libs#json-parsing)
    * There are a lot of JSON parsers listed here. For some analysis and performance results, check out https://github.com/miloyip/nativejson-benchmark
* There are also these XML libraries, but I am so significantly not a fan of XML that I've consigned these to the basement to make you think twice.

- parsing: [tinyxml2](https://github.com/leethomason/tinyxml2): XML (zlib license)
- parsing: [pugixml](http://pugixml.org/): XML (MIT license)
- parsing: [yxml](https://dev.yorhel.nl/yxml): XML (MIT license)

* Can I link directly to this list?

Yes. [This is the preferred link.](https://github.com/nothings/single_file_libs)

* Why isn't library XXX which is made of 3 or more files on this list?

I draw the line arbitrarily at 2 files at most. (Note that some libraries that appear to
be two files require a separate LICENSE file, which made me leave them out). Some of these
libraries are still easy to drop into your project and build, so you might still be ok with them.
But since people come to stb for single-file public domain libraries, I feel that starts
to get too far from what we do here.

### Why isn't SQLite's amalgamated build on this list?

Come on. HAHAHAHAHAHAHAHAHAAAAAAAAAAAAAAAAAAAAAAAAAAAAA