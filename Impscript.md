# Introduction

I've always felt scripting is important in rpg type games. I've also always felt the mudprog language is very, uhm, underwhelming. To that end I started [[adding various extensions|Mudprog extensions]] to the language. But there's a limit to what I can do without rewriting the interpreter completely. And even if I did, the language itself is poorly designed, making it very hard to turn it into a proper programming language.

But then I took a course where we had to write an interpreter for a mini-version of Python. So I figured it might be nice to port this code to C++ and see if I can successfully integrate it into the mud. And that's exactly what I've done. I call the language Imp (Improved MudProgs). It's a subset of Python. You can [read more about it](https://github.com/kaibraaten/swrip-1.5/tree/master/libs/imp) in the Imp library section.

In the following we will discuss the mud-specific extensions to Imp.
