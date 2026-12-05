---
title: "CS6102: implementation security in cryptography"
date: 2026-04-10T08:37:23+05:30
description: "Notes on the PRESENT cipher, AES correlation power analysis, and statistical fault analysis."
tags: [hardware-security, side-channel-analysis, fault-injection]
math: true
---

My assignment notes for CS6102, *Implementation Security in Cryptography*, at IIT Bombay.

[Assignment 1A](#assignment-1a) · [Assignment 1B](#assignment-1b) · [Assignment 2](#assignment-2) · [Assignment 3](#assignment-3)

---

## Assignment 1A

- Implemented `sbox.v` using an always block, by creating a sensitivity list for all the boolean equations.
- TestBench implemented using the truth table given in the assignment.
- Timing diagram attached below.


![alt text](gtk-1a.png)

---

## Assignment 1B

### Understand PRESENT Cipher

To solve the assignment, we first need to understand how the cipher functions.

Each Cryptosystem needs to have 3 key layers, AddKey or AddRoundKey, ConfusionLayer(to hide the relation between the ct and key) and a DiffusionLayer(to hide the relation between ct and pt).

Since in the last assignment, i implemented the sbox(ConfusionLayer) using continuous assignment in verilog, i now need to implement the

- KeySchedule -> responsible for round keys
- PermutationLayer -> responsible for the DiffusionLayer

### Overview of PRESENT

![alt text](PRESENT-Algorithm-Description-1.png)

#### KeySchedule

Here, we can see that the first operation that happens in the cipher, is with the plaintext and the round key, hence going chronologically, we can first design the keyscheduler, which is responsible for generating 32keys, 1 for each round.

How it works:

- The 80bit(why 80 bit? because the assignment says so, it can also be 128) master key is fed into a 80-bit register, let's say K = k79, k78, ... , k0{kxx represents the bits}.
- Now, for each round, the roundKey would be the top 64 bits of the register, K_round = k79, k78, ... , k16.
- After the current round key is used, it is updated, by 3 operations.
- OP1 -> ROTL by 61 => K = K <<< 61
- OP2 -> The top 4 bits are substituted with its Sbox equivalent, therefore, k79,k78,k77,k76 = S[k79,k78,k77,k76]
- OP3 -> XOR roundCounter, What is the roundCounter? The roundCounter is just counting the rounds from 1 to 31(5 bit binary number).
- OP3 -> XOR roundCounter, [k19,k18,k17,k16 ^= round_counter], where round_counter varies from [00000,11111]

After the keyscheduler, the 64bit state is split into 4 bits each, that is 16 nibbles, and then the Sbox is applied to each nibble parallelly.

#### PLayer

This layer is just a DiffusionLayer, meaning the entire purpose of this layer is to make it harder to reverse the states.

In verilog, since this is just logic rewiring and designing, this takes close to 0 compute.

How it works:

- Let my bit position be i, now to diffuse it, a formula is applied, P(i) = (i×16) mod 63 for i != 63, where P(i) is the diffused output.
- So bit 0 -> 0, bit 1 -> bit 16, bit 4 -> bit 1 and so on.

Below is the timing diagram for the entire cipher.

![alt text](gtk-1b.png)

---

## Assignment 2

### Problem Statement-> Perform Correlation Power Analysis (CPA) attack on AES implementation to recover the secret key

Since I did not have access to the traces, I generated a script from an LLM(claude) to simulate the traces, as per requirement given in the assignment.

#### What is CPA?

Correlational Power Analysis, a type or an advanced form of DPA, Why is it used? Since it builds a better model of the device, and it is more efficient with the number of traces required to recover the key.

Understanding the Power Model:

In a power trace, each point on the trace can be modelled as -> `P_total = P_op + P_data + P_el.noise + P_const`, where all these dividends of P_total are a function of time. Although here, P_const is not of much use, since it is mostly constant with each trace.

P_op -> This is the power consumption that depends on the operation being processed.
P_data -> This is the power consumption that depends on the data being processed.

Since we are working with AES here, which is majorly data dependent(it is also operation dependent(P_op is more or less constant), but more of data).

The entire CPA model is based on the Hamming weight power model, where `0000` would consume less power than `1111`.

To eliminate P_el.noise, we need to first characterize it.

To characterize P_el.noise:

- Record traces of a device which is performing a FIXED operation on FIXED data.
- After repeating this multiple times, the observation is that the noise becomes somewhat like a normal distribution.
- The above phenomenon can also be classified as a result of the Central Limit Theorem.

Now, the only thing left to characterize is the most important function, P_data.

Lets say I have 1000 traces, now for AES, since each input is 8bits, my "Hypothesis Matrix" will be `[1000, 256]`, where 256 corresponds to `2^8`

Now, Lets make a Hypothesis i.e. -> for what my key byte will be (X), where X is my guess byte. I need to guess `HW[Sbox[Pt(i)(byte) ^ X]]`, where i is my index and byte is the byte of the key(0th byte, 1st byte etc) I want.

![hyptothesis matrix](hypo_matrix.jpg)

My correct guess will correspond to the column, not JUST the element, since all elements in the column will be aligned with each other.

#### Why does CPA work, Statistically?

If i have $\infty$ traces -> Correlational Coefficient = 0, but only for the incorrect guess.

Why? -> Law of Large Numbers.

- As a sample tend to $\infty$, spurious correlations between wrong key guesses and actual power traces average out to 0.
- For the correct guess, the correlation tends to a nonzero value (ideally $\pm$ 1 under a perfect power model), since the hypothesis is aligned with the actual leakage.
- Therefore, the more the traces, the easier it is to distinguish the correct guess from the noise floor of wrong guesses.
- Mathematical formula is below.

$\frac{1}{N} \sum_{i=1}^{N} X_i \xrightarrow{N \to \infty} \mathbb{E}[X]$

Now, if i have $\infty$ traces, it will be extremely easy to detect an incorrect guess, since the chances of a spurious correlation is extremely small. Therefore, the more the traces, the better.

Confidence Intervals -> What and Why?

Lets say r = pearson coeff. & `r = 0.08` & we are NOT aware of the "Order of CPA", how would we figure out if its the correct guess or not?

Firstly, we need to set some ground rules, since we cannot directly use r as r $\in$ [-1, 1], where we cannot determine or guarantee the symmetry of the distribution.

To normally distribute Pearson's r, Fisher's Z-Transform is utilized.

$Z' = \frac{1}{2} \left[ \ln(1 + r) - \ln(1 - r) \right]$ or Z' = arctanh(r)

Instead of computing these values, we can also use a table which has pre-computed values.

Now, we can apply standard Confidence Interval formulas.

With Confidence Intervals, we can "confidently" accept or reject a value.

Standard Error = $\frac{1}{\sqrt{N - 3}}$ , where N -> Number of Traces.

Now, in the Z space, Z(Confidence Interval) = $Z \pm 1.96 \cdot \frac{1}{\sqrt{N - 3}}$

Why 1.96, since in the standard normal curve, the value of x-axis is aproximately $\pm $ 1.96 $\mu $ (standard deviation) which covers 95% of the area under the curve.

To get Correlational Value -> r = tanh(Z).

For a key match, Interval > 0, if < 0, model is inverted as H.W. > 0.

#### Assignment Solving Approach

![alt text](raw_traces.png)

By looking at the raw traces, we cannot really figure out much, since the signal is very weak and there is a lot of noise.

So to reduce noise, I plotted a mean plot, since noise is normally distributed and mean traces would reduce the noise.

![alt text](mean_traces.png)

Here, we can see that there is some operation going on in the interval of [2000,3000] sample points, which has to be AES.

I also plotted the variance but the results are same as the mean plot.

Now, since we know the range, we can directly start operating on it.

First step is to compute the Hamming Weight of all the 256 byte values at once, so we do not need to compute it once we are in the Hypothesis Matrix

After that we need to implement the Hypothesis Matrix.

The most important part of the entire attack is the correlation a.k.a Pearson's Correlational Coefficient

$r = \frac{\sum (X - \bar{X})(Y - \bar{Y})}{N \cdot \sigma_X \cdot \sigma_Y}$

The numerator is the formula for Covariance(X,Y), where X -> hypothesis, i.e. predicted leakage and Y -> traces, i.e. actual power.

Centering here means that I am subtracting mean from the original signal, which corresponds to -> $(X - \bar{X}) $

`corr = hypothesis_centered.T @ traces_centered`

This line in the code is just doing a matrix Transpose of hypothesis_centered and then matrix multiplying it with traces_centered.

Why? -> (256, num_traces) @ (num_traces, num_points) => This multiplication give me (256, num_points) as the final matrix, which is exactly what my numerator should be.

After computing that, we can just check for the highest `r` since this is most likely a 1st order attack.

Doing this gives me the key.

---

## Assignment 3

### Problem Statement -> Perform Statistical Fault attack on AES implementation to recover a byte of the last round key

Since I did not have access to the traces, I generated a script from an LLM(claude) to simulate the traces, as per requirement given in the assignment.

#### What are Fault Attacks?

Fault Injection Attacks are a physical security issue, where in an attacker will try to induce faults/errors into the compute device, such that the device starts to act abnormally, causing the device to ultimately malfunction which is beneficial to the attacker. There are mainly 4 types of FIAs:

- Clock based -> For this to work, the target device should have an external clock, if there is a PLL(Phase Locked Loop), then this attack cannot be performed.
- Voltage based -> Mux and Crowbar attacks, Mux attacks switches between 2 voltage sources, Crowbar attack makes the voltage close to the transistor limit, as close to the limit which makes the transistor turn on.
- Laser based -> Highly precise, focussed laser pulses are used to induce faults.
- EM based -> EM pulses used to induce faults, no physical contact.

Understanding the Fault Models:

Since there are multiple ways to fault a device, we need to classify them and build a general model as to what part needs to be faulted and how. That is where fault models come into the picture.

##### Random Localized Faults

This is the most common and general fault model, which makes the basis for Differential Fault Analysis.
Here, once the faults are injected during computation, the faulty outputs are compared against the correct ciphertexts, and the differences can be used to recover the key.

The best place to inject a fault here(AES) would be to inject it in the last rounds(8th, 9th rounds for AES-128), since there is not going to be a MixColumns operation in the next round, drastically reducing the diffusion, as now only 4 bytes of the ciphertext are going to be affected, in predictable diagonal patterns.

All the math here is in GF($2^8$) where the irreducible polynomial is $x^8 + x^4 + x^3 + x + 1$

![alt text](propagation_of_faults.png)

This image above clearly shows us that when a fault is induced in the state matrix in later rounds, we can exactly trace where the byte is going.
Like in the image above, let the faulted byte be f, now:

- Round 8 SubBytes -> After Sbox[f], let the value obtained be some `f'`, which is a non-zero value, since S-box is a bijection (one-to-one mapping), so a non-zero input difference guarantees a non-zero output difference.

- Round 8 ShiftRows -> Pure byte permutation, no change to the difference value. `f'` just moves to a different position in the state.

- Round 8 MixColumns -> This is where the fault spreads. MixColumns operates column by column using the matrix M. Since f' sits in row 0 of its column (from the image), the entire column difference becomes `(2f', f', f', 3f')`, which if observed once, are just the entries of the first row of M, each scaled by f'. The other three columns remain unaffected, difference = 0.

- Round 9 SubBytes -> After Sbox is applied,the differences no longer exists so we denote as new variables now, `F1, F2, F3, F4` in the image.

- Round 9 ShiftRows -> Shifts row i by i positions, which scatters `F1, F2, F3, F4` into 4 different columns

- Round 9 MixColumns -> This operation makes sure that all 4 fault-affected bytes are in different rows, which we can see in the image.

- Round 10 operations -> Carry out just like the other rounds, except MixColumns. The difference propagates through this round and we can see `CT XOR CT'`

Round 10 SubBytes, ShiftRows, AddRoundKey(K10) -> These are applied identically to both correct and faulty runs. The differences propagate through and are what you finally observe as CT ⊕ CT'.

For the above logic, we can get out differential equations for each byte, and then we can compute the solutions for it in finite field. Since there are $2^8$ possible values for 1 byte, and we have 4 faulted bytes, our key hypothesis space is reduced to $2^32$, which can be bruteforced!

We can even reduce our space to $2^8$ by improving fault injection in 8th round.

##### Instruction skip/modify

This is also a similar fault model like the previous one, but here we induce faults in instruction opcodes to either modify them or skip them.

This can be done on an ARMv7 processor or any TDMI marked ARM processor, where Thumb instructions can be utilised.

The model for faulting here is to fault at the Thumb instructions, which are only 16(or 32, depending on what type) bits, where, if the hamming distance is around 1-2, then inducing faults is a very practical model.

Instructions corresponding to Load and Store(`LDR`, `STR`, `LDMIA`, `STMIA`) provide a good attack surface to get started with attacking, since they directly interact with data.

`LDMIA r1!,{r3-r10}`: 11101000101100010000011111111000
`LDMIA r1!,{r3-r10,PC}`: 1110100010110001 $\underline{1}$ 000011111111000

Flipping that one bit can cause major faults.

#### Assignment solving approach

```
[*] AES key        : 2719ed9f47a20579e1d10cce5c3621a3
[*] Number of traces: 200
[*] Last round key : 21c8214f0a0cc4c6a86780303f691f1f
[*] Key byte 0 (answer): 0x21
[*] Written 200 faulty ciphertexts to 'fault_ciphertexts.txt'
[*] Last line of file is the correct key byte: 0x21
```

We need to perform SFA(Statistical Fault Analysis) to recover one byte of the last round.

But first we need to understand how SFA.

The idea is that biased fault injection makes the intermediate state statistically non-uniform, and this non-uniformity is only visible when you decrypt with the correct key guess. Wrong keys scramble the structure away via inv_sbox.

What is the bias here? Since only a single random bit flip is at byte 0, our space is only limited to the 8 possible 1 bit flips of byte0.

CT[0] = Sbox(v XOR $2^i$ ) XOR K10[0], where v is the true unfaulted byte and  $i \in [0,7]$ is the flipped bit.

Also unlike DFA, SFA only requires faulty ciphertexts, so no correct ciphertext needed.

Now, since we have the fault attack set up, all we need is a scoring metric, because we do not have anything else to compare the faulty ciphertexts against.

To quantify this bias for each key guess, we use an SEI metric. I am using a pairwise hamming weight SEI, because the only relation between single-bit neighbors is to XOR them and check for difference.

For each key guess $K_g$, we partially decrypt:
$$
S^{-1}(CT[0] \oplus K_g)
$$

We then measure how structured the resulting 8 intermediate values are.  
For the correct key, this structure is rigid and measurable; for wrong keys, it collapses.  

The key with the highest score is our answer.

For the correct key guess $K_g$, the 8 intermediates are exactly:
$$
\{ v \oplus 2^0, v \oplus 2^1, \ldots, v \oplus 2^7 \}
$$

For any two members $a = v \oplus 2^i$ and $b = v \oplus 2^j$, the $v$ cancels:
$$
a \oplus b = 2^i \oplus 2^j \;\;\implies\;\; \text{popcount}(a \oplus b) = 2
$$

All $\binom{8}{2} = 28$ pairwise XORs must have exactly 2 bits set.  
Wrong keys produce arbitrary intermediates and this property breaks immediately.

So the metric is:
$$
\text{SEI}_{\text{PHW}}(K_g) =
\#\left\{
(a,b)\ \middle|\
a \ne b,\
a,b \in \{ S^{-1}(c \oplus K_g) \},\
\text{popcount}(a \oplus b) = 2
\right\}
$$

The correct key scores $28/28$, while wrong keys score $\leq 9/28$.

The key byte is recovered as $\texttt{0x21}$, which matches the answer in the file.

---

[Source code and lecture material](https://github.com/P-seudonymous/cs6102-aryan_saraf)
