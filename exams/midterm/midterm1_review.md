# Midterm 1 — Personal Review (for the retake)

Score: **55 / 75** (54 earned + 1 pt class-wide adjustment for 3(f))

| Q | Topic | Score | Lost |
|---|---|---|---|
| 1(a) | Why `-O0` keeps everything on the stack | 3 / 5 | **−2** |
| 1(b) | Benefit of registers | 5 / 5 | |
| 1(c) | Elements per vector pass, SIMD ceiling | 0 / 5 | **−5** |
| 2(a) | Prediction rate on random data | 5 / 5 | |
| 2(b) | What still mispredicts on sorted data | 4 / 5 | **−1** |
| 2(c) | Why branch-free is slower on sorted data | 5 / 5 | |
| 3(a) | RAW hazards in B | 8 / 8 | |
| 3(b) | Why B uses memory more efficiently | 1 / 5 | **−4** |
| 3(c) | Why the ROB overlaps more of B than A | 1 / 5 | **−4** |
| 3(d) | RAW hazards in C | 4 / 4 | |
| 3(e) | Independent chains in B and C | 4 / 4 | |
| 3(f) | Speedup of C over B and its ceiling | 4 / 4 | |
| 4(a) | Cache sizes from the graph | 10 / 10 | |
| 4(b) | Why sequential access stays flat | 0 / 5 | **−5** |

**Priority order for study** (by points lost):
1. 1(c) SIMD lanes vs. unrolling (−5)
2. 4(b) Hardware prefetching (−5)
3. 3(b) Fusion: halved memory traffic (−4)
4. 3(c) ROB window size (−4)
5. 1(a) `-O0` and debugging (−2)
6. 2(b) Predictor warm-up (−1)

A pattern: in 3(b), 3(c) and 4(b) you named a *related* concept but not the
*specific mechanism* the question asked about. Each one has a single key word
the grader looks for: **traffic**, **window**, **prefetch**.

---

## Question 1 — Optimization levels (15 pts)

Loop: `for i in 0..n-1: x[i] = x[i] * k`

- `-O0`: 14 instructions per iteration, 9 of them touch `[rbp - ...]` (the stack).
- `-O1`: 6 instructions. `x`, `n`, `k` and `i` are kept in registers; `movss`/`mulss` are scalar (1 lane).
- `-O2`:
  ```
  vector_loop:                                  ; xmm1 = [k k k k], i in rcx
      movups xmm2, [rdi + 4*rcx]                ; xmm2 = x[i .. i+3]
      movups xmm3, [rdi + 4*rcx + 16]           ; xmm3 = x[i+4 .. i+7]
      mulps  xmm2, xmm1                         ; four products
      mulps  xmm3, xmm1                         ; four more
      movups [rdi + 4*rcx],      xmm2           ; store x[i .. i+3]
      movups [rdi + 4*rcx + 16], xmm3           ; store x[i+4 .. i+7]
      add    rcx, 8                             ; i = i + 8
      cmp    rax, rcx
      jne    vector_loop
  ```

### 1(a) — 3/5 ✗ (−2)
**Q:** At `-O0`, 9 of 14 instructions touch the stack. Why is it necessary to keep every variable on the stack at `-O0`?

**Your answer:** "-O0 stored and reloaded variables in memory, and is for debugging."

**Deduction:** −2, *insufficient explanation of why the stack helps debugging*.

**What was missing:** You said the stack is used *for debugging* but didn't say *why it helps*. The rubric wants two ideas:
- **Line-by-line mapping.** Each source statement compiles to its own block of instructions that loads its inputs from the stack and stores its result back. You can stop at any line and the machine state matches the source exactly.
- **Values never go stale.** Every variable has one fixed home in memory, and it is always current. A debugger can read it (`print i`) or change it (`set var k = 2`) at any line, and the next line will see the change. If a value lived only in a register, the memory copy could be out of date, or the variable could be optimized away completely.

**Retake template:** "-O0 gives every variable a fixed stack slot and reloads/stores it in every statement, so each source line maps one-to-one onto instructions, and the in-memory value is always current. A debugger can stop at any line, inspect or modify any variable, and the change is seen by the next line, which isn't possible when values are cached in registers."

### 1(b) — 5/5 ✓
**Q:** What's the benefit of keeping a variable in a register? (An L1d load takes ~4 cycles.)

**Your answer:** "Register needs '0' cycle."

You got full credit, but on the retake write the full reason: reading a register adds essentially no latency. Each L1 load in `-O0` puts ~4 cycles on the critical path (e.g. load `i` → add → store `i` → load `i` again next iteration). `-O1` also runs fewer instructions overall.

### 1(c) — 0/5 ✗ (−5)
**Q:** How many elements does one pass of `vector_loop` handle at `-O2`? What is the most speedup over `-O1` you could expect from the vector lanes alone?

**Your answer:** "4, 3x"

**Deductions:** −2 wrong element count (**8** is correct), −3 wrong ceiling (**4x** is correct).

**Explanation:**
- **Elements per pass = 8.** There are *two* vector loads/multiplies/stores (`xmm2` holds `x[i..i+3]` and `xmm3` holds `x[i+4..i+7]`), and `rcx` goes up by **8**. Always check the induction-variable step (`add rcx, 8`); it tells you directly how many elements one pass covers.
- **Ceiling from vector lanes = 4x.** An `xmm` register is 128 bits = 4 floats. `-O1` uses 1 lane (`mulss`), and `-O2` uses 4 lanes (`mulps`). The lane-count ratio is 4/1 = **4x**.
- Using two registers instead of one is **unrolling**, not more lanes. It helps hide latency and cuts loop overhead, but the question asks about "the vector lanes alone", so it isn't part of the ceiling.
- There is no reason for 3x. The ceiling is the lane-width ratio, which is a power of two here.

**Rule:** *SIMD ceiling = (lanes per vector op) / (lanes per scalar op) = register width / element width.* 128-bit / 32-bit float = 4. (For AVX-256, it's 8; for AVX-512, it's 16.)

---

## Question 2 — Branch prediction (15 pts)

```
s = 0
for i in 0..n-1:
    if x[i] > t:      # t = 128, x in [0,255], 32M elements
        s = s + x[i]
```
Random order: 85 ms. Sorted: 7.8 ms.

### 2(a) — 5/5 ✓
**Q:** How often does the predictor guess right on random data, and why?

**Your answer:** ~50%, because the values are random, so the outcome is true or false with 50% probability.

Good. The key phrase is *no pattern to learn*, so the predictor can't do better than a coin flip.

### 2(b) — 4/5 ✗ (−1)
**Q:** When sorted, the predictor is almost always right. Which predictions might it still get wrong?

**Your answer:** "around x[i] close to 128."

**Deduction:** −1, *missing: the predictor might guess wrong at the start*.

**What was missing:** There are **two** places where it mispredicts:
1. **At the start (warm-up).** The predictor begins with no history for this branch, or with leftover state from other code. It may guess "taken" for the first few iterations until its counters learn "not taken" (the small values come first).
2. **At the crossover** (≈ where `x[i]` passes 128). The branch switches from not-taken to taken, and the predictor needs a few mispredictions to flip its state. *(You got this one.)*

**Rule:** *For any branch with long runs, mispredictions happen when the pattern begins and wherever it changes.*

### 2(c) — 5/5 ✓
**Q:** The branch-free version `s = s + (x[i] > t ? x[i] : 0)` takes 8.6 ms random / 8.8 ms sorted. Why is it slower than the `if` version on sorted data?

**Your answer:** The `if` version skips the other operations when correctly predicted and pays little for misprediction. The branch-free version does the work every time.

Good. For the retake, make two points explicit:
- Branch-free code has a **fixed cost every iteration**: compare + select + add, for every element.
- With sorted data the branch is **essentially free** (almost always predicted correctly), and the add **runs only half the time**.

---

## Question 3 — Loop fusion (30 pts)

```
A: two loops                         B: one loop
s = 0                                s = 0
for i in 0..n-1:  # loop 1           ss = 0
    s = s + x[i]                     for i in 0..n-1:
ss = 0                                   s  = s  + x[i]
for i in 0..n-1:  # loop 2               ss = ss + x[i] * x[i]
    ss = ss + x[i] * x[i]
```

### 3(a) — 8/8 ✓
**Q:** Draw the RAW hazards for B (Arm64) across two iterations. Out-of-order core: only loop-carried dependencies stall.

```
1  ldr   s2, [x0], #4      s2 <- x[i]
2  fadd  s1, s1, s2        s  <- s + x[i]
3  fmadd s0, s2, s2, s0    ss <- ss + x[i]*x[i]
4  subs  x8, x8, #1
5  b.ne  loop
6  ldr   s2, [x0], #4      s2 <- x[i+1]
7  fadd  s1, s1, s2        s  <- s + x[i+1]
8  fmadd s0, s2, s2, s0    ss <- ss + x[i+1]*x[i+1]
...
```
**Your answer (correct):** `2 → 7` (on `s1` = s), `3 → 8` (on `s0` = ss).

Remember why `1 → 2` (load → use) is **not** drawn: on an out-of-order core, a load-use dependency inside one iteration doesn't stall, because the next iteration's load can already issue. Only **loop-carried** dependencies (the accumulators) limit throughput.

### 3(b) — 1/5 ✗ (−4)
**Q:** A takes 90 ms, B takes 53 ms. Why does B **use memory more efficiently**?

**Your answer:** "There is no dependencies between s and ss. They can be reordered and save the stall time."

**Deduction:** −4, *mentions general fusion benefits but does not explain the key fact*.

**What was missing:** The question asks about **memory**, not instruction scheduling. Your answer is about ILP/out-of-order execution, which belongs in 3(c).
- **B loads each `x[i]` once** and uses that one value for both `s` and `ss` (in the assembly, one `ldr s2` feeds both line 2 and line 3).
- **A reads the whole array twice**: once in loop 1, and again in loop 2.
- The array is **larger than the cache**, so by the time loop 2 starts, the beginning of `x` has been evicted. Loop 2 streams the whole array from DRAM again.
- So B **roughly halves array-read traffic** (n loads instead of 2n, and one pass from DRAM instead of two).

The rubric also penalizes vague words like "fewer"/"more". Be quantitative: "1 load per element instead of 2", "half the traffic".

**Retake template:** "B reads each element once and reuses it for both `s` and `ss`. A reads the whole array twice, once per loop. Since the array is larger than the cache, loop 2 has to re-fetch every element from memory, so A moves ~2x the bytes. B roughly halves the array-read traffic."

### 3(c) — 1/5 ✗ (−4)
**Q:** Why can the reorder buffer overlap more of B's work than A's?

**Your answer:** "A's buffer incurs more stall because the stall operation blocks the others."

**Deductions:** −1 *implies but doesn't explain that the two accumulators are independent and can overlap*. −3 *doesn't explain that the ROB's limited capacity prevents it from seeing both computations in A, while their proximity in B lets both fit in its window*.

**What was missing:**
- **`s` and `ss` are independent dependency chains.** Neither one reads the other.
- The **ROB is a limited window** (a few hundred instructions). The core can only overlap instructions that are in the window *at the same time*.
- **In B**, the `s` update and the `ss` update are next to each other in every iteration (lines 2 and 3), so both chains are always in the window together. While one `fadd` waits on its latency, the other chain's `fmadd` runs. The two chains overlap.
- **In A**, the `ss` chain doesn't start until loop 1 has finished all n iterations. That is millions of instructions away, far beyond the ROB's window. At any moment the ROB only sees **one chain**, so each accumulate waits for the previous one with nothing independent to fill the gap.

**Key word:** *window/capacity.* Saying "it can't see" isn't enough (−1.5 rubric item). You have to say *why*: the ROB holds a limited number of instructions, and in A the independent work is outside that window.

**Retake template:** "`s` and `ss` are independent chains, so their latencies could overlap. But the ROB only holds a limited window of instructions (~hundreds). In B both updates are adjacent in every iteration, so both chains fit in the window and run concurrently. In A the `ss` chain is an entire loop (n iterations) after the `s` chain, far outside the window, so the ROB only exposes one chain at a time and each add stalls on the previous one."

### 3(d) — 4/4 ✓
Version C uses 4 accumulators (`sum0`, `sum1`, `sq0`, `sq1`). The correct arrows, which you drew:
`2→11` (s0), `3→12` (s3), `4→13` (s2), `5→14` (s1). One loop-carried arrow per accumulator.

### 3(e) — 4/4 ✓
B has **2** chains (`s`, `ss`). C has **4** (`sum0`, `sum1`, `sq0`, `sq1`).

### 3(f) — 4/4 ✓
Observed speedup = 53 / 29 ≈ **1.83x**. Ceiling from the chain count = 4 / 2 = **2x**.
(Write the decimal next time. 53/29 ≈ 1.83 is close to the 2x ceiling.)

---

## Question 4 — Cache from one core's perspective (15 pts)

Pointer-chasing benchmark: `p = *p` repeatedly. Each load's address comes from the previous load, so the loads are fully serialized.

### 4(a) — 10/10 ✓
Your answer: L1d 48 KB, L2 1 MB, L3 16 MB.
Accepted ranges: L1d 32–64 KB, L2 512 KB–2 MB, L3 8–32 MB.
(Method: each cache size is the working set where the *random-order* curve steps up.)

### 4(b) — 0/5 ✗ (−5)
**Q:** Why doesn't sequential access show a substantial increase for working sets that fit in the processor's caches?

**Your answer:** "Not every set is equally used."

**Deductions:** −3 *failure to mention hardware prefetching (fetching ahead because of a predictable pattern)*. −2 *doesn't explain that data arrives before use, hiding latency*.

**What was missing:** This is about the **hardware prefetcher**. Cache sets and associativity aren't relevant here.
- In sequential order, the next line is always the next address in memory. That's a **predictable stride pattern**.
- The hardware **prefetcher** sees the pattern and **fetches upcoming lines ahead of time** from L2/L3/DRAM into L1.
- So when `p = *p` asks for the next line, it is **already in L1**. The data **arrives before it's used**, which **hides the latency** of the lower levels. The time per access stays near L1 speed (~1 ns) even when the working set is far bigger than L1.
- Note the subtle point: the loads are serially dependent, so the *core* can't run ahead. The prefetcher can, because it predicts the **address** from the pattern without waiting for the loaded value.
- In random order, the next address is unpredictable, so there's nothing to prefetch. Every miss pays the full latency, which is why the red curve steps up at each cache size.

**Retake template:** "In sequential order the addresses follow a predictable stride, so the hardware prefetcher fetches upcoming cache lines into L1 before the program requests them. Each load then hits in L1, and the latency of L2/L3 (and mostly DRAM) is hidden. Random order has no pattern to prefetch, so it pays the full latency of whichever level holds the data."

---

## One-line flashcards

- **-O0** → fixed stack home per variable → line-by-line mapping + never stale → debugger can inspect/modify.
- **Registers** → ~0 latency vs ~4 cycles for L1 load on the critical path.
- **Elements per pass** → read the induction step (`add rcx, 8`).
- **SIMD ceiling** → vector width / element width (128/32 = 4x). Unrolling ≠ more lanes.
- **Branch on sorted data** → mispredicts at the **start** (warm-up) and at the **crossover**.
- **Branch-free** → fixed cost every iteration, can't skip work.
- **OoO RAW hazards** → draw only **loop-carried** dependencies (accumulators), not load→use.
- **Fusion & memory** → 1 read per element instead of 2. Array > cache, so A streams it twice → **half the traffic**.
- **Fusion & ROB** → independent chains overlap only if both are **inside the ROB window** at once.
- **Speedup ceiling from chains** → (chains after) / (chains before).
- **Sequential flat curve** → **hardware prefetcher** fetches ahead → data arrives before use → latency hidden.
