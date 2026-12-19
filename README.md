# Lean proofs of OEIS conjectures

Machine-checked proofs and disproofs of conjectures from the [On-Line Encyclopedia of Integer Sequences](https://oeis.org), each with a short write-up.

**How these are made.** The proofs, the checking and the write-ups are produced by an automated system built on Claude, an AI model by Anthropic. I run the system. I am not a professional mathematician and have not independently reviewed the mathematics, so please read the write-ups with that in mind.

**What is checked.** The Lean statements come from Google DeepMind's [Formal Conjectures](https://github.com/google-deepmind/formal-conjectures) repository. Before anything is added here, the proof is compiled from scratch, its statement is compared with the original, it is confirmed to use only Lean's three standard axioms, and it is replayed through Lean's kernel. Lean can't check that the formal statement says what the author of the conjecture meant, so corrections on that point are especially welcome.

If you spot a mistake or an earlier proof, please open an issue.

## Results

| Sequence | Conjecture | Result | Date |
|---|---|---|---|

## Checking a proof yourself

Each folder has a `Solution.lean`. Clone Formal Conjectures at the commit named in the write-up, run `lake exe cache get`, build the module the file imports, and then run `lake env lean Solution.lean`.
