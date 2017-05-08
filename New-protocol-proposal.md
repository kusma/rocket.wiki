# New network-protocol proposal

I think we're getting to the point where it's changing the network-protocol (and probably player-model, see more below) is necessary.

## Features
### Must-have:
- Extensibility: The player and editor should be able to negotiate some optional capabilities, 
- Backwards compatibility: some form of emulation of new mandatory features on top of the old protocol.

### Nice-to-have:
- Some form of backwards compatibility

## Proposal
The client can do a very special set-row dance to tell the editor that it supports a new and improved protocol.

### Current handshake:

```
C: "hello, synctracker!"
E: "hello, demo!"
E: <0x04, 0x01> # pause
E: <0x03, 0xRR, 0xRR, 0xRR, 0xRR> # set current row
```

### Proposed new handshake:

```
C: "hello, synctracker!"
E: "hello, demo!"
E: <0x04, 0x01> # pause
E: <0x03, 0xFF, 0x00, 0xFF, 0x00> # set row ("Do you support v2?")
E: <0x04, 0x00> # un-pause
C: <0x03, 0x00, 0xFF, 0x00, 0xFF> # set row ("Yep, I'm capable")
E: <0x04, 0x01> # pause
E: <0x03, 0xRR, 0xRR, 0xRR, 0xRR> # set real row
```

The reason for this sequence, is that un-pausing is the only way we *know* that the demo will respond with something. And if the response-row is not around where we expect it to (because we set a totally bogus row)

#### Problems:

* A very short demo *might* be inclined to exit if it's far beyond the end of the data. None of the examples does this, though, so perhaps it's not a real problem. But perhaps a sequence of short row-jumps are more reasonable? For instance, the editor should never repeats the same row. Perhaps the client can use a repeated row 0 jump to detect an upgrade-attempt?
* There's still no capability-negotiation or change of data-model here. But I think we should "just" replace the whole protocol at this point, to emit lists of quadratic polynomial segments. See commit [e814fd1](https://github.com/kusma/rocket/commit/e814fd1a0e8ec7c53409a17b101c9ce386e25a31) for some code for computing this.
