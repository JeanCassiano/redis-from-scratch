# Redis From Scratch

A personal project to build a Redis server from the ground up, following the
[Build Your Own Redis](https://build-your-own.org/redis/01_intro_redis) guide.

## Why I'm doing this

> "What I cannot create, I do not understand." — Richard Feynman

I use Redis all the time, but using a tool and understanding how it actually
works under the hood are two very different things. I wanted to close that
gap by building one myself, piece by piece, instead of just reading about how
it's implemented.

The main reasons I picked this project:

- **Network programming.** Redis is, at its core, a TCP server. Building it
  from scratch forces me to deal with sockets, event loops, and the protocol
  parsing that every client/server system relies on — skills that transfer
  directly to building servers, databases, and distributed systems.
- **Data structures, for real this time.** Hash tables, linked lists, sorted
  sets... I've implemented these for algorithm exercises before, but building
  them to back an actual key-value store with real commands is a completely
  different (and much more useful) exercise.
- **Low-level control.** The guide is written in C/C++, which doesn't give you
  much for free. That's the point — without high-level abstractions to hide
  behind, I have to actually understand what's happening at each step.
- **A scoped, achievable goal.** The final project is roughly 1,200 lines of
  code. It's not meant to be Redis-compatible or production-ready — it's
  meant to teach the fundamentals through small, incremental steps, each with
  working code at the end.
- **Just for fun.** This is a side project for learning, not for shipping. The
  goal is understanding, not a finished product.

## Status

Early stages — following the guide chapter by chapter, building up the server
incrementally.
