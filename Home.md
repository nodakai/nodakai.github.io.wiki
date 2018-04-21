# Kai's wiki on Github

## C++20

* [Wikipedia](https://en.wikipedia.org/wiki/C%2B%2B20)

## C++17

* http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/n4659.pdf
* Changes between C++14 and C++17 DIS
  * https://isocpp.org/files/papers/p0636r0.html

## C++14

* Grab n4140.pdf here
  * https://github.com/cplusplus/draft/tree/master/papers
* diff ISO/IEC14882:2014 n4140
  * http://stackoverflow.com/questions/29115656/which-draft-is-closest-to-the-c14-standard

## C++11

* http://www.open-std.org/jtc1/sc22/wg21/docs/standards
  * http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2011/n3242.pdf
* diff ISO/IEC14882:2011 n3242
  * http://stackoverflow.com/questions/7238958/iso-c-standard-draft
    * "So you have your choice of free drafts; the last one before the official standard (N3242), and the first one after it (N3337). All appear to use the same paragraph numbering."

## C++03

* Google for "ISO 14882:2003"

## C11

* http://www.iso-9899.info/wiki/The_Standard
* Google for n1570.pdf
* diff ISO/IEC9899:2011 n1570
  * http://stackoverflow.com/questions/8631228/latest-changes-in-c11

## POSIX.1-2017

* http://pubs.opengroup.org/onlinepubs/9699919799/

## Binutils & GDB

* https://github.com/bminor/binutils-gdb
  * https://sourceware.org/git/gitweb.cgi?p=binutils-gdb.git

for i in bfd/doc/bfd.info binutils/doc/binutils.info ld/ld.info; do mkdir -p ${i%/*} && touch $i; done

## HTTP

https://httpbin.org/

## Mono

git clone https://github.com/mono/mono.git  

sed -i.bak -e s/git:/https:/ .gitmodule
./autogen.sh --prefix=$HOME/local/mono  
make get-monolite-latest  
make -j20

### Static linking

PKG_CONFIG_PATH=$HOME/local/mono/lib/pkgconfig ~/local/mono/bin/mkbundle -o Test01 Test01.exe --deps --static

## Boost

* http://www.boost.org/doc/libs/

git clone https://github.com/boostorg/boost
cd boost
git submodule update --init --recursive
./bootstrap.sh
./bjam cxxflags='-std=c++14' linkflags='-fuse-ld=gold' toolset=gcc --prefix=$HOME/local/boost-gcc4 address-model=64 variant=debug,release --layout=tagged -j 16 install

Optionally modify project-config.jam

using gcc ; => using gcc : 6.1 : g++61 ; using gcc 5.2 : g++52 ; ...
./bjam toolset=gcc-6.1 toolset=gcc-5.2 ...