# About libSHTTP
* libSHTTP is an simple and socket based HTTP/1.0 engine for C++ that supported GET and POST methods.
* Source codes are compiles under most of gcc includes MinGW.
* Project is belongs to Code::Blocks (cbp) and there's not supported Makefile in currently.

## Why Code::Blocks ?
* Code::Blocks is supporting multi-platform with gcc and WxWidget engine.
* People doesn't need to know how to build it in console (include M-Sys) even mostly doing configure.
* Just open cbp file in Code::Blocks, and build it. That's done.
* Especially, some people are really hard to use M-sys or console based make by security reason (inc. my case). So I am strongly recommend this project file to manage sources.

## How to use ?
* Open libSHTTP.cbp file with Code::Blocks.
* Select target Debug or Release.
* Whatever you choose, it will builds libshttp.a in target directories.
* Each target directory is :
  - Debug: ./bin/Debug
  - Relase: ./bin/Release
