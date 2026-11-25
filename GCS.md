## About - Guarded Control Stack (GCS)

## Core Features
* **Shadow Stack:** Hardware-enforced stack storing only return addresses.
* **ROP Mitigation:** Prevents attackers from modifying return addresses on the data stack.
* **Runtime Verification:** Mismatches between the main stack and GCS trigger a `SIGSEGV`.

## See also
* [[ROP]]
