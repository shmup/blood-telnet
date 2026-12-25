# Telnet

A telnet library for [Blood](https://blood-lang.org), written mainly for MUDs.
It parses what you read from a socket and builds the replies to send back. It
doesn't open or manage the connection itself.

It supports:

- Option negotiation (RFC 1143). Options you haven't allowed are refused.
- Window size, terminal type (including MTTS) and charset
- Prompt detection with GA or EOR
- GMCP. The JSON is not parsed.
- MCCP2 decompression

## Install

```sh
blood pkg add github:shmup/blood-telnet@v0.1.1 --name=telnet
```

Tested on Blood 0.0.22. Blood is pre-alpha, so other versions may not work.

## Usage

Create a session and allow the options you want:

```blood
priv fn new_session() -> telnet.Session {
    let session = telnet.Session.new()
    session.allow(.Local, telnet.OPTION_WINDOW_SIZE)
    session.set_window_size(80, 24)
    session.allow(.Remote, telnet.OPTION_GMCP)
    session.allow(.Remote, telnet.OPTION_MCCP2)
    session
}
```

Then pass it the data from each socket read:

```blood
/// The server's compressed stream was corrupt, so nothing more can be read from it.
priv struct CorruptStream {}

/// Handles one read from the socket and returns the bytes to send back.
priv fn receive(mut session: telnet.Session, input: [u8]) -> Vec<u8> needs { std.sys.Stdio } fails { std.sys.IoError, CorruptStream } {
    let at: u64 = 0
    while session.next(input, mut at) is .Some(event) {
        match event {
            .Text(bytes) => std.sys.Stdio.write_out(bytes)?,
            .Gmcp { package, json } => std.sys.Stdio.eprintln("$package ${std.text.from_utf8_lossy(json)}"),
            .CompressionFailed => fail CorruptStream {},
            _ => {},
        }
    }
    session.take_output()
}
```

If `receive` fails, close the connection. After a corrupt stream the session
drops everything else it is given.

`send_text`, `send_gmcp` and the other `send_` functions only queue data. Call
`take_output` afterwards and write the result to the socket.

To see what a server really sends, call `start_capture`. From then on
`take_captured` returns a copy of everything the session has read, decompressed
and with the telnet commands still in it.

The events are defined in `session.blood` and the option codes in
`options.blood`. `Parser` and `Negotiation` can also be used without `Session`.

## Limitations

- Window size and terminal type only work on the client side.
- MCCP2 can be decompressed but not compressed. MCCP3 is not supported.
- Text is raw bytes in both directions. Line endings, charsets and ANSI are not
  handled.
- There is no TLS support.

## Tests

```sh
blood test
```

## License

MIT
