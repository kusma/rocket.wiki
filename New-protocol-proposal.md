I think we're getting to the point where it's changing the network-protocol (and probably player-model, see more below) is necessary.

# Features
## Must-have:
- Extensibility: The player and editor should be able to negotiate some optional capabilities, 
- Backwards compatibility: some form of emulation of new mandatory features on top of the old protocol.

## Nice-to-have:
- Some form of backwards compatibility

# Proposal
The client can do a very special set-row dance to tell the editor that it supports a new and improved protocol.

## Current handshake:

```
C: "hello, synctracker!"
E: "hello, demo!"
...
E: <0x04, 0x01> # pause
E: <0x03, 0xRR, 0xRR, 0xRR, 0xRR> # set current row
```

## Proposed new handshake:

```
C: "hello, synctracker!"
E: "hello, demo!"
E: <0x04, 0x01> # pause
E: <0x03, 0x00, 0x00, 0x00, 0x00> # set row 0
E: <0x03, 0x00, 0x00, 0x00, 0x00> # re-set row 0 (now the client should know there's something strange going on)
E: <0x04, 0x00> # un-pause
C: <0x03, 0xDE, 0xAD, 0xBE, 0xEF> # set row ("Let's upgrade!")
... <new handshake details>
E: <0x04, 0x01> # pause
E: <0x03, 0xRR, 0xRR, 0xRR, 0xRR> # set real row
```

The reason for this sequence, is that un-pausing is the only way we *know* that the demo will respond with something, so we don't have to define some sort of timeout. And if client responds with a set-row that is not around where we expect it to, we know that the client is speaking with us on a "secret" channel ;)

### Problems:

There's still no capability-negotiation or change of data-model here. But I think we should "just" replace the whole protocol at this point, to emit lists of quadratic polynomial segments. See commit [e814fd1](https://github.com/kusma/rocket/commit/e814fd1a0e8ec7c53409a17b101c9ce386e25a31) for some code for computing this.

Alternatively, we could just have the client report its capabilities to the editor, and vice versa, and just extend the command-set based on those.

I kinda would like new commands, so we can encode the command-length and ignore unrecognized commands. But it would also mean more code-churn (in all clients).