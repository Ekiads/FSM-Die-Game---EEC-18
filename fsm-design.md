# Control FSM design notes

Companion to the [README](../README.md). This document carries the derivation the README summarizes: the state assignment, the full transition table, the equations as they were entered in Quartus, and the four design questions the lab asked.

---

## 1. State assignment

One-hot, eight states to eight flip-flops.

| State | Name in schematic | `Q7 Q6 Q5 Q4 Q3 Q2 Q1 Q0` | Hot bit |
|---|---|---|---|
| WAIT | `IDLE` | `0 0 0 0 0 0 0 1` | `Q0` |
| ROLL | `COUNT` | `0 0 0 0 0 0 1 0` | `Q1` |
| TURN | `TURNP` | `0 0 0 0 0 1 0 0` | `Q2` |
| DECIDE | `DECIDE` | `0 0 0 0 1 0 0 0` | `Q3` |
| LOAD | `LOADP` | `0 0 0 1 0 0 0 0` | `Q4` |
| CHECK | `CHECK` | `0 0 1 0 0 0 0 0` | `Q5` |
| WIN | `WIN` | `0 1 0 0 0 0 0 0` | `Q6` |
| LOSE | `LOSE` | `1 0 0 0 0 0 0 0` | `Q7` |

The reset state is WAIT. On `RESET`, `Q0` sets while the other seven flip-flops clear. This is done inside the D logic rather than through the flip-flop preset and clear pins, because the shell reset is synchronous; the asynchronous pins are tied inactive throughout the design.

**Why the encoding is worth eight flip-flops.** With one-hot, the current-state term of any transition is a single literal, so each next-state equation is a two-level sum of products that can be read straight off the state diagram with no K-map work and no state-decoding logic. Every output reduces to one state bit. The MAX 10 `10M50DAF484C7G` carries roughly 50,000 registers against the few dozen this design uses, so the extra five flip-flops relative to a 3-bit binary encoding cost nothing that matters.

---

## 2. Transition table

| Present state | Condition | Next state | Output asserted |
|---|---|---|---|
| WAIT | `RB = 0` | WAIT | none |
| WAIT | `RB = 1` | ROLL | none |
| ROLL | `RB = 1` | ROLL | `ROLL` |
| ROLL | `RB = 0` | TURN | `ROLL` |
| TURN | `SIX = 1` | LOAD | `TURN_INC` |
| TURN | `SIX = 0` | DECIDE | `TURN_INC` |
| DECIDE | `ADD_P = 0`, `PASS_P = 0` | DECIDE | none |
| DECIDE | `ADD_P = 1`, `PASS_P = 0` | LOAD | none |
| DECIDE | `PASS_P = 1` | WAIT | none |
| LOAD | unconditional | CHECK | `LOAD` |
| CHECK | `EQ15 = 1` | WIN | none |
| CHECK | `GT15 = 1` | LOSE | none |
| CHECK | `EQ15 = 0`, `GT15 = 0` | WAIT | none |
| WIN | all inputs | WIN | `WIN` |
| LOSE | all inputs | LOSE | `LOSE` |

`RESET = 1` overrides every row and forces WAIT on the next clock edge.

`EQ15` and `GT15` are mutually exclusive by construction, so the WIN and LOSE branches can never fire in the same cycle and no arbitration between them is needed.

---

## 3. Equations as entered

A prime denotes complement. `RESET'` gates every term; `RESET` is OR'd into `D0` only.

```
D0 = RESET + RESET'·(Q0·RB' + Q3·PASS_P + Q5·EQ15'·GT15')
D1 = RESET'·(Q0·RB + Q1·RB)
D2 = RESET'·(Q1·RB')
D3 = RESET'·(Q2·SIX' + Q3·ADD_P'·PASS_P')
D4 = RESET'·(Q2·SIX + Q3·ADD_P·PASS_P')
D5 = RESET'·(Q4)
D6 = RESET'·(Q5·EQ15 + Q6)
D7 = RESET'·(Q5·GT15 + Q7)

ROLL = Q1     TURN_INC = Q2     LOAD = Q4     WIN = Q6     LOSE = Q7
```

The `+Q6` and `+Q7` self-terms are the trap latches. No transition out of `Q6` or `Q7` exists on `RB`, `ADD_P`, or `PASS_P`, so once the game ends every input except reset is structurally ignored rather than ignored by convention.

Gate inventory in the FSM schematic: 8 DFF, 7 NOT (the inverter bank for `RESET`, `RB`, `SIX`, `ADD_P`, `PASS_P`, `EQ15`, `GT15`), and the AND/OR networks realizing the eight D equations. No megafunctions and no HDL, per the lab requirement to build from primitives.

---

## 4. Design questions

### Q1: one roll is never scored twice

The guarantee rests on one shell property and one FSM property.

The shell property: `ADD_P` is a single-cycle, internally debounced pulse. One physical toggle of the Add switch produces exactly one clock-wide pulse behind a 16 ms filter, whatever the contacts do mechanically.

The FSM property: `ADD_P` appears only in the DECIDE-exit terms, `Q3·ADD_P·PASS_P'` in `D4` and, by its absence, the DECIDE hold term in `D3`. The moment a pulse is honored the machine leaves DECIDE for LOAD, then CHECK, and then either returns to WAIT or enters a trap. DECIDE is the only state that responds to `ADD_P`, so once the machine has left it, further pulses have no state to act on. Returning to DECIDE requires a new roll, and a new roll is only possible after the current decision completes. A single roll is therefore scored at most once, and the property holds structurally rather than depending on how fast the player toggles the switch.

### Q2: the one-cycle latency between LOAD and valid flags

The shell comparators are combinational functions of the *registered* score.

In the cycle where the FSM asserts `LOAD`, the sum `SCORE + die` is only presented at the score register's D input. The register still holds the old score for that entire cycle, so `GT15` and `EQ15` still describe the score before the add. The new score is captured at the rising edge that ends the LOAD cycle, and only then do the comparators re-evaluate. The flags become valid one cycle after `LOAD`.

The CHECK state (`Q5`) accounts for that cycle. `LOAD` is asserted in LOAD (`Q4`), and `D5 = RESET'·Q4` moves the machine unconditionally into CHECK on the next edge, the same edge that captures the new score. CHECK is the first cycle in which the flags describe the updated score, and it is exactly where the win and loss branch samples them, through `Q5·EQ15` in `D6` and `Q5·GT15` in `D7`.

Without CHECK, the branch would test the previous score every time. A score of 12 plus a roll of 3 is a win, but during the LOAD cycle `EQ15` still reads 0, so the win would be missed and every decision would lag one roll behind the display.

### Q3: Add and Pass in the same cycle

Pass wins and the score does not change.

The priority is enforced by the `PASS_P'` literal in the LOAD entry condition. The DECIDE-exit term in `D4` is `Q3·ADD_P·PASS_P'`, so the AND gate requires `PASS_P` low for LOAD to be entered. With both pulses high, that term is 0 and the machine cannot reach LOAD. In the same cycle, the `Q3·PASS_P` term in `D0` evaluates to 1 and returns the machine to WAIT with the score untouched. The single AND gate carrying the inverted `PASS_P` input is the whole mechanism.

The alternative, giving Add priority, would let a player who mashes both controls bank a roll they meant to discard. Resolving to the safer outcome also keeps the two exit terms mutually exclusive, so no state can be entered twice in one cycle.

### Q4: implementing one shell function, the die roller

Block level, the die roller is a counter specialized to a 1-through-6 sequence.

- A 3-bit count register holds values 1 through 6.
- Combinational next-value logic maps `1→2→3→4→5→6→1`. The 3-bit space has two unused codes (0 and 7), which should be steered back to 1 so the counter is self-correcting on power-up.
- An enable input, `ROLL` from the FSM, gates advancement. With `ROLL = 1` the register advances one step per clock; with `ROLL = 0` it holds.
- A synchronous reset forces the count to 1, matching the datasheet reset-to-1 and power-up-in-range behavior.
- A comparator asserts `SIX` when the value is 6.
- The count drives the display unit for `HEX0`.

Because the register advances at 50 MHz while the button is held, the displayed digit is a blur and the player cannot time a release to a target. Fairness comes from the release instant being unpredictable at that rate, not from a pseudorandom sequence.
