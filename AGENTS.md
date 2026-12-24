# Telnet

This is a telnet library for Blood, written mainly for MUDs. `README.md` explains
what it supports and how it's used. Sockets, user interfaces, ANSI handling and
features for one particular MUD belong in the programs that use it.

## Writing Blood

Blood is probably newer than your training data, so look up the syntax before you
write any. Start with `blood guide`, `blood guide style` and `blood guide naming`.
`blood guide list` shows the other topics.

Run `blood test` while you work, and `blood check && blood lint` once at the end.
Lint also reports problems in the `verify` package. That's a dependency, so you can
ignore those. Run one `blood` command at a time, because a second one can cancel
the first.

## Code

- `parser.blood` splits the incoming bytes into events.
- `negotiation.blood` keeps track of which options are on, following RFC 1143.
- `session.blood` uses both of them, answers the options it knows about and
  collects the bytes to send back.

When you change these, keep in mind:

- `next` returns one event at a time and moves `at` past the bytes it used. It
  can't read further ahead, because MCCP2 compression can start partway through a
  read.
- A read can end anywhere, even in the middle of a command. Text may be split into
  more events because of that, but nothing else should change.
- Bad input from the peer should be reported as an event. It should never cause a
  panic.
- The peer shouldn't be able to make us use unlimited memory. That's why
  subnegotiations have a size limit and data is decompressed a little at a time.
- `inflate.blood` exists because the zlib in Blood 0.0.22's standard library starts
  over from the first byte on every call.

## Tests

Name the RFC a test is based on. If other implementations disagree with the RFC,
follow the RFC. Use `verify.property` to test random input and different read sizes.

Some test cases come from libtelnet, which is public domain. Don't copy tests from
GPL projects, since this library is MIT licensed.
