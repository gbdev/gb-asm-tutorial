# Jumps

:::tip

Once this lesson is done, we will be able to understand all of `CopyTiles`!

:::

So far, all the code we have seen was linear: it executes top to bottom.
But this doesn't scale: sometimes, we need to perform certain actions depending on the result of others ("if the crêpes start sticking, grease the pan again"), and sometimes, we need to perform actions repeatedly ("If there is some batter left, repeat from step 5").

Both of these imply reading the recipe non-linearly.
In assembly, this is achieved using _jumps_.

The CPU has a special-purpose register called "PC", for Program Counter.
It contains the address of the instruction currently being executed[^pc_updates], like how you'd keep in mind the number of the recipe step you're currently doing.
PC increases automatically as the CPU reads instructions, so "by default" they are read sequentially; however, jump instructions allow writing a different value to PC, effectively _jumping_ to another piece of the program.
Hence the name.

Okay, so, let's talk about those jump instructions, shall we?
There are four of them:

| Instruction   | Mnemonic | Effect                       |
| ------------- | -------- | ---------------------------- |
| Jump          | `jp`     | Jump execution to a location |
| Jump Relative | `jr`     | Jump to a location close by  |
| Call          | `call`   | Call a subroutine            |
| Return        | `ret`    | Return from a subroutine     |

We will focus on the first two, `jp` and `jr`, for now.

`jp`, such as the one on line {{#line_no_of "^\s*jp" ../assets/hello-world.asm}}, simply sets PC to its argument, jumping execution there.
In other words, after executing `jp EntryPoint` (line {{#line_no_of "^\s*jp EntryPoint" ../assets/hello-world.asm}}), the next instruction executed is the one below `EntryPoint` (line <!-- should be {{#line_no_of "^\s*EntryPoint:" ../assets/hello-world.asm}} + 1 --> 11).

:::tip

You may be wondering what is the point of that specific `jp`.
Don't worry, we will see later why it's required.

:::

`jr`, such as the one on line {{#line_no_of "^\s*jr" ../assets/hello-world.asm}}, is functionally the same as `jp`. However, it sets PC *relative* to the current PC value, and can only jump execution forward or backward by 128 bytes---a short distance given that each instruction takes one to three bytes. The advantage of `jr` is that it takes up two bytes instead of three like `jp` (since it encodes a one-byte relative distance instead of a two-byte absolute address), and also takes one CPU cycle less than `jp` to execute, so it's commonly used when you know that a jump will be short.

## Conditional jumps

Now to the _really_ interesting part.
Let's examine the loop responsible for copying tiles:

```rgbasm,linenos,start={{#line_no_of "" ../assets/hello-world.asm:memcpy}}
{{#include ../assets/hello-world.asm:memcpy}}
```

:::tip

Don't worry if you don't quite get all the following, as we'll see it live in action in the next lesson.
If you're having trouble, try going to the next lesson, watch the code execute step by step; then, coming back here, it should make more sense.

:::

First, we copy `Tiles`, the address of the first byte of tile data, into `de`.
Then, we set `hl` to $9000, which is the address where we will start copying the tile data to.
`ld bc, TilesEnd - Tiles` sets `bc` to the length of the tile data: `TilesEnd` is the address of the first byte _after_ the tile data, so subtracting `Tiles` to that yields the length.

So, basically:

- `de` contains the address where data will be copied from;
- `hl` contains the address where data will be copied to;
- `bc` contains how many bytes we have to copy.

Then we arrive at the main loop.
We read one byte from the source (line {{#line_no_of "^\s*ld a, \[de\]" ../assets/hello-world.asm:memcpy}}), and write it to the destination (line {{#line_no_of "^\s*ld \[hli\], a" ../assets/hello-world.asm:memcpy}}).
We increment the destination (via the implicit `inc hl` done by `ld [hli], a`) and source pointers (line {{#line_no_of "^\s*inc de" ../assets/hello-world.asm:memcpy}}), so the following loop iteration processes the next byte.

Here's the interesting part: since we've just copied one byte, that means we have one less to go, so we `dec bc`.
(We have seen `dec` two lessons ago; as a refresher, it simply decreases the value stored in `bc` by one.)
Since `bc` contains the amount of bytes that still need to be copied, it's trivial to see that we should simply repeat the operation if `bc` != 0.

:::danger

The [`dec`](https://rgbds.gbdev.io/docs/master/gbz80.7#DEC_r16) mnemonic with a
16-bit operand represents an instruction that routes to a dedicated 16-bit
Increment/Decrement Unit (IDU). This bypasses the Arithmetic Logic Unit (ALU),
and the IDU doesn't update flags like the ALU does, so we must check if `bc`
reached 0 manually.

:::

`ld a, b` and `or a, c` "bitwise OR" `b` and `c` together; it's enough to know for now that it leaves 0 in `a` if and only if `bc` == 0.
And `or` updates the Z flag!
So, after line {{#line_no_of "^\s*or a, c" ../assets/hello-world.asm:memcpy}}, the Z flag is set if and only if `bc` == 0, that is, if we should exit the loop.

And this is where conditional jumps come into the picture!
See, it's possible to **conditionally** "take" a jump depending on the state of the flags.

There are four "conditions":

| Name     | Mnemonic | Description                                         |
| -------- | -------- | --------------------------------------------------- |
| Zero     | `z`      | Z is set (last operation had a result of 0)         |
| Non-zero | `nz`     | Z is not set (last operation had a non-zero result) |
| Carry    | `c`      | C is set (last operation overflowed)                |
| No carry | `nc`     | C is not set (last operation did not overflow)      |

Thus, `jr nz, CopyTiles` can be read as "if the Z flag is not set, then jump to `CopyTiles`".
Since we're jumping _backwards_, we will repeat the instructions again: we have just created a **loop**!

Okay, we've been talking about the code a lot, and we have seen it run, but we haven't really seen _how_ it runs.
Let's watch the magic unfold in slow-motion in the next lesson!

:::challenge Challenge!

1. Write a program to decrement a 16-bit number in `bc` using only 8-bit
   operands.
2. How many cycles does this program use to decrement a number and check for 0
   compared to the program above?

<details><summary>Answer (Click me!)</summary>

### Answer 1
---

There are many ways to decrement. Here's an example using only instructions and flags you've already seen:

```
	; if the low bits were 0, we'll need to also
	; decrement the high bits, otherwise skip
	ld a, 0
	cp a, c
	jr nz, DecLowBits
	dec b
DecLowBits:
	dec c
	; we need both the high bits and the low bits
	; to be zero for us to set the z flag, so we
	; still need to check manually.
	ld a, b
	or a, c
```

### Answer 2
---

The 8-bit version and the 16-bit version both end with the same instructions

```
ld a, b
or a, c
```

so we only need to compare
[`dec bc`](https://rgbds.gbdev.io/docs/master/gbz80.7#DEC_r16) (2 cycles) and
the first part of the answer above.

- [`ld a, 0`](https://rgbds.gbdev.io/docs/master/gbz80.7#LD_r8,n8) -- 2 cycles
- [`cp a, c`](https://rgbds.gbdev.io/docs/master/gbz80.7#CP_A,n8) -- 2 cycles
- [`jr nz, DecLowBits`](https://rgbds.gbdev.io/docs/master/gbz80.7#JR_cc,n16) -- Cycles: 3 taken / 2 untaken
- [`dec b`](https://rgbds.gbdev.io/docs/master/gbz80.7#DEC_r8) -- 1 cycle (or skipped if previous jump was taken)
- [`dec c`](https://rgbds.gbdev.io/docs/master/gbz80.7#DEC_r8) -- 1 cycle
- The total is 2 + 2 + 3 + 0 (skipped) + 1 or 2 + 2 + 2 + 1 + 1, which is 8 cycles in either case.

Therefore, we save 8 - 2 = 6 cycles by using the 16-bit decrement compared to
implementing one ourselves.

</details>

:::

---

[^pc_updates]: Not exactly; instructions may be several bytes long, and PC increments after reading each byte. Notably, this means that when an instruction finishes executing, PC is pointing to the following instruction. Still, it's pretty much "where the CPU is currently reading from", but it's better to keep it simple and avoid mentioning instruction encoding for now.
