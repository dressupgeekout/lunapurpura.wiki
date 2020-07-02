# Introduction 

The Luna Purpura project implements several C libraries which allow for
reading and/or writing the various file formats used in Purple Moon's games.
The project also provides Lua 5.1 bindings to these libraries, which allows
one to access Luna Purpura's functionality in Lua scripts.

The primary motivation for maintaining Lua bindings in the first place is to
facilitate a reimplementation of the games themselves with the help of the
[LÖVE](https://love2d.org) game engine. Specifically, LÖVE accepts scripting
with [LuaJIT](https://luajit.org/), which implements a just-in-time compiler
for the Lua 5.1 language. (Lua 5.2, 5.3, etc., are totally different).
Therefore, Luna Purpura's Lua bindings are based on Lua 5.1 (OR LuaJIT) and
not any other version.
