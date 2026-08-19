# Die Game "15" — FPGA Control FSM

Hardware implementation of the two-player die game "15" on an Intel MAX 10 FPGA. A player holds a button to spin a die, then chooses to add the rolled value to a running score or to pass. Landing on exactly 15 wins; going above 15 loses. A rolled six is added automatically.

This repository holds the **control finite state machine** for the game: an 8-state Moore machine designed on paper, entered as a gate-level schematic in Quartus Prime, and integrated with a pre-verified datapath shell on a DE10-Lite board.

| | |
|---|---|
| Target device | Intel MAX 10 `10M50DAF484C7G` (Terasic DE10-Lite) |
| Toolchain | Quartus Prime Lite, schematic capture (`.bdf`) |
| Controller | 8-state Moore FSM, one-hot encoded, 8 D flip-flops |
| Primitives used | DFF, AND, OR, NOT, I/O pins only (no HDL, no megafunctions) |
| Clock | Single ungated 50 MHz `MAX10_CLK1_50`, no gating and no division |
| Reset | Synchronous, active high, sourced from the shell |
| Course | EEC 018, Digital Systems I, UC Davis, Summer 2026 |

---

## Scope: what I designed

The lab supplies a black-box netlist, `EEC018_SHELL_SU2026`, that contains the input conditioning, die roller, score datapath, and display unit built across the earlier labs in the sequence. Everything below the line is mine.

**Designed and implemented here**

- The full control FSM: state diagram, state assignment, next-state and output equations, and the gate-level schematic that realizes them.
- The top-level schematic that wires the shell and the FSM together and assigns board pins.
- The timing analysis behind two design decisions: the dedicated `CHECK` state and the pass-priority term.

**Provided by the course as a black box**

- `EEC018_SHELL_SU2026` (debounce and pulse generation, die counter, score register and adder, 15-comparators, 7-segment display drivers).

The shell netlist is not redistributed in this repository. See [Building](#building).

---

## Game rules as implemented

1. Hold `KEY` to roll. The die counter advances at 50 MHz while the button is held, so the release instant determines the value and the outcome cannot be steered.
2. On release, the turn counter increments by one.
3. A six is added to the score automatically.
4. Any other value waits for the player to toggle **Add** or **Pass**. Add commits the roll to the score; Pass discards it.
5. After a value is added, the score is compared against 15. Exactly 15 lights `LEDR9` (win); above 15 lights `LEDR8` (loss). Both are terminal until reset.

---

## System architecture

```
            KEY[], SW[]                          HEX[], LEDR[]
                 |                                     ^
                 v                                     |
        +------------------------------------------------------+
        |            EEC018_SHELL_SU2026 (black box)            |
        |   debounce | die counter | score datapath | display   |
        +------------------------------------------------------+
             |  RESET, RB, ADD_P, PASS_P,        ^  ROLL, LOAD,
             |  SIX, EQ15, GT15                  |  TURN_INC
             v                                   |
        +------------------------------------------------------+
        |          fsm_schematic_controller (this repo)         |
        |          8-state Moore FSM, one-hot, 8 DFF            |
        +------------------------------------------------------+
                                 |  WIN, LOSE
                                 v
                          LEDR9, LEDR8
```

Raw board inputs reach the shell only. The FSM sees conditioned signals, which is what makes the debounce guarantee in [Q1](docs/fsm-design.md#q1-one-roll-is-never-scored-twice) hold.

### Interface

| Signal | Direction | Meaning |
|---|---|---|
| `RESET` | shell → FSM | Synchronous, active high. Forces `WAIT` from any state. |
| `RB` | shell → FSM | Roll button, debounced level. High while held. |
| `ADD_P` | shell → FSM | Single-cycle pulse, one per Add toggle (16 ms filter). |
| `PASS_P` | shell → FSM | Single-cycle pulse, one per Pass toggle. |
| `SIX` | shell → FSM | High when the current die value is 6. |
| `EQ15` | shell → FSM | High when the registered score equals 15. |
| `GT15` | shell → FSM | High when the registered score exceeds 15. |
| `ROLL` | FSM → shell | Die counter enable. Asserted for as long as `RB` is held. |
| `TURN_INC` | FSM → shell | One-cycle pulse, increments the turn counter. |
| `LOAD` | FSM → shell | One-cycle pulse, writes score + die into the score register. |
| `WIN` | FSM → LEDR9 | Latched at exactly 15. |
| `LOSE` | FSM → LEDR8 | Latched above 15. |

---

## Control FSM

```mermaid
stateDiagram-v2
    [*] --> WAIT
    WAIT   --> ROLL   : RB = 1
    ROLL   --> ROLL   : RB = 1
    ROLL   --> TURN   : RB = 0
    TURN   --> LOAD   : SIX = 1
    TURN   --> DECIDE : SIX = 0
    DECIDE --> DECIDE : no pulse
    DECIDE --> LOAD   : ADD_P and not PASS_P
    DECIDE --> WAIT   : PASS_P
    LOAD   --> CHECK  : unconditional
    CHECK  --> WIN    : EQ15
    CHECK  --> LOSE   : GT15
    CHECK  --> WAIT   : score below 15
    WIN    --> WIN    : all inputs
    LOSE   --> LOSE   : all inputs
```

`RESET = 1` forces `WAIT` from every state, synchronously. `WIN` and `LOSE` are trap states escapable only by reset.

| State | Hot bit | Output asserted | Purpose |
|---|---|---|---|
| `WAIT` | `Q0` | none | Idle. Reset state. |
| `ROLL` | `Q1` | `ROLL` | Spins the die while the button is held. |
| `TURN` | `Q2` | `TURN_INC` | One cycle. Increments the turn counter on release. |
| `DECIDE` | `Q3` | none | Waits for the Add or Pass decision. |
| `LOAD` | `Q4` | `LOAD` | One cycle. Commits the roll to the score. |
| `CHECK` | `Q5` | none | Absorbs comparator latency, samples `EQ15` / `GT15`. |
| `WIN` | `Q6` | `WIN` | Terminal. |
| `LOSE` | `Q7` | `LOSE` | Terminal. |

### Next-state equations

One-hot encoding, so each equation reads directly off the diagram as a short sum of products. `RESET'` gates every term and `RESET` is OR'd into `D0` alone, which is what forces `WAIT` on reset without touching the asynchronous preset and clear pins.

```
D0 = RESET + RESET'·(Q0·RB' + Q3·PASS_P + Q5·EQ15'·GT15')
D1 = RESET'·(Q0·RB + Q1·RB)
D2 = RESET'·(Q1·RB')
D3 = RESET'·(Q2·SIX' + Q3·ADD_P'·PASS_P')
D4 = RESET'·(Q2·SIX + Q3·ADD_P·PASS_P')
D5 = RESET'·(Q4)
D6 = RESET'·(Q5·EQ15 + Q6)
D7 = RESET'·(Q5·GT15 + Q7)
```

### Output equations

```
ROLL     = Q1
TURN_INC = Q2
LOAD     = Q4
WIN      = Q6
LOSE     = Q7
```

Every output is a bare state bit, so the output logic is empty and the outputs come straight off the flip-flop `Q` pins.

Full reasoning for the encoding choice, the Moore choice, the `CHECK` state, and the pass-priority term is in **[docs/fsm-design.md](docs/fsm-design.md)**.

---

## Design decisions

**Moore over Mealy.** The shell datasheet requires `LOAD` and `TURN_INC` to be exactly one clock wide. A Moore state occupied for exactly one cycle produces a one-cycle output by construction, so no pulse-shaping logic is needed. Moore outputs also come straight off the state flip-flops and are glitch-free, which matters because `LOAD` directly enables a register write in the shell. The cost of Moore, one clock of output lag, is meaningless at 50 MHz against a human pressing a button.

**One-hot over binary.** Eight states cost eight flip-flops instead of three. The MAX 10 device has roughly 50,000 registers and this design uses a few dozen, so the registers are effectively free, and in exchange every next-state equation collapses to a two-level sum of products and every output becomes a single wire.

**A dedicated `CHECK` state.** The shell comparators are combinational on the *registered* score. During the `LOAD` cycle the new sum sits at the register's D input while the register still holds the old score, so `EQ15` and `GT15` still describe the pre-add value. Branching during `LOAD` would test the previous score and lag the game by one roll. `CHECK` is the first cycle in which the flags describe the updated score, and it is where the win and loss branch samples them.

**Pass priority.** `PASS_P'` is ANDed into the `LOAD` entry term. If Add and Pass pulse in the same cycle, that term evaluates to 0 and the score cannot be written, while `Q3·PASS_P` in `D0` returns the machine to `WAIT` with the score untouched. Simultaneous inputs resolve to a discarded roll rather than to a double-score or an illegal state.

---

## Repository layout

```
.
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── fsm-design.md          # state table, equations, timing analysis, Q&A
│   ├── lab6-report.pdf        # full written report
│   └── img/
│       ├── state-diagram.png
│       ├── fsm-schematic.png  # gate-level FSM in Quartus
│       ├── top-level.png      # shell + FSM + pins
│       └── waveform-load-check.png
└── quartus/
    ├── lab6.qpf
    ├── lab6.qsf              # pin assignments
    ├── lab6_schematic.bdf    # top level
    └── fsm_schematic_controller.bdf
```

## Building

1. Clone the repository and open `quartus/lab6.qpf` in Quartus Prime Lite.
2. Add the course-supplied `EEC018_SHELL_SU2026.vqm` netlist to the project. It is not included here because it is instructor-provided IP.
3. Set the device to `10M50DAF484C7G` if it is not already set by the `.qsf`.
4. Compile, then program the `.sof` to the DE10-Lite over USB-Blaster.

Pin assignments for `KEY`, `SW`, `HEX`, `LEDR`, and `MAX10_CLK1_50` are carried in `lab6.qsf`.

## Verification

Functional checks performed on hardware:

- Reset from every state returns the display and score to the idle condition.
- A held roll button spins the die continuously; the value is unpredictable at release.
- The turn counter increments exactly once per release, with no double-count from bounce.
- A rolled six adds without a decision prompt.
- Add commits the roll; Pass leaves the score unchanged.
- Add and Pass toggled together leaves the score unchanged (pass priority).
- A score reaching exactly 15 lights `LEDR9`; a score above 15 lights `LEDR8`; both hold until reset.

## License

MIT, covering only the files authored by me. The `EEC018_SHELL_SU2026` shell is course-supplied IP and is not distributed here.
