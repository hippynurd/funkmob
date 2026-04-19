# FunkMob

Cheap computers. Real proofs. No pretending.

## What FunkMob Is
FunkMob is the recycled-node compute pool behind the experiments that made PRISM credible.

It is not a polished appliance cluster and it is not trying to impersonate one. It is a working lab built from donated and rescued hardware, thrift-store RAM, stubborn documentation, and repeated distributed inference attempts until something either worked or failed clearly enough to stop wasting time.

FunkMob exists to answer real questions:
- Can recycled x86 hardware do meaningful local AI work?
- Can distributed inference be proven on commodity nodes instead of imagined in a slide deck?
- Can a pile of old machines become the foundation for something productizable?

The answer, so far, is yes, but only if the work stays honest.

## Hardware Story
FunkMob was built out of hardware most people would overlook:
- donated Dell OptiPlex systems
- cheap secondhand DDR3
- rebuilt storage
- shared storage from Mothership
- a willingness to use what was available instead of waiting for perfect hardware

That is part of the point.

FunkMob is proof that useful local infrastructure does not need to start with expensive new gear. It can start with machines that were one trip away from a landfill.

## Node Layout
The exact node roles have shifted as experiments changed, but the broad shape is stable:

### FM01
- always-on AI node
- keeps required local models for live workflows
- should not be treated as a disposable experiment box

### FM02
- additional Ollama-capable node
- heavy model storage already vault-backed
- useful for larger or more experimental model work

### FM03-FM07
- cleanest compute nodes
- main distributed inference proof pool
- used for EXO and later `distributed-llama` / `llama.cpp` paths
- best candidates for future non-Ollama experiments

### FM09
- current strongest live proof node for local 70B service
- running a verified `llama.cpp` endpoint
- important because it proves the local AI direction is real, not aspirational

## How It Was Built
FunkMob was not built by buying a ready-made cluster.

It was assembled by:
- reclaiming donated office machines
- upgrading them with cheap RAM
- rebuilding storage where needed
- documenting what changed
- testing what actually held up under load

That matters because the build process is part of the argument. The project is not just saying recycled hardware can be useful. It is showing the steps, the proofs, the dead ends, and the recovered paths.

## Distributed Inference Experiments
The cluster has been used to test more than one path because the first answer was not the final answer.

### EXO
EXO proved valuable as an experiment even though it was not adopted as the final path.

What worked:
- distributed canary inference was proven on the live proof pool
- topology and runner behavior became visible enough to debug
- targeted patches improved election stability and distributed flow

What failed:
- 70B inference was not proven
- larger-model placement and staging worked, but the run never became the reliable path the lab needed

What was learned:
- the cluster could run serious distributed experiments on live recycled hardware
- patching and instrumentation mattered
- a path can be technically interesting and still not be the one worth keeping

### `llama.cpp`
`llama.cpp` became the clearer x86 path.

What worked:
- build and single-node serving succeeded
- live inference returned real responses
- the runtime was easier to inspect than EXO in this environment

What failed:
- the original distributed 70B path through `llama.cpp` RPC did not fully prove out in the first pass

What was learned:
- single-node local AI on these machines was absolutely real
- the project needed a cleaner distributed path than the original RPC attempt

### `distributed-llama`
This is the path that finally produced the clearest distributed 70B proof on recycled hardware.

What worked:
- multi-node model staging
- worker startup
- successful distributed 70B response
- documented timing from download through response

What did not:
- supporting workload playbooks around it were not all healthy
- the environment still needed cleanup outside the narrow proof path

What was learned:
- distributed inference on recycled x86 hardware is not just a theory here
- the right path was the one that produced a real answer, not the one with the prettiest architecture story

## What Worked, What Did Not, and Why
### What Worked
- recycled nodes can run meaningful local AI workloads
- single-node inference works
- distributed inference can be proven
- shared storage plus careful node roles can turn a pile of desktops into a usable lab

### What Did Not
- not every distributed stack justified the operational overhead
- EXO did not become the adopted direction
- some workload assumptions broke in the live environment
- the lab repeatedly had to choose between “interesting” and “actually useful”

### Why
Because old hardware is not magic.

Recycled machines work when software respects the hardware reality, when the topology is understandable, and when the operators stop pretending every experiment deserves to become production.

That is the real value of FunkMob. It turns vague claims into engineering judgment.

## Current State
- FunkMob is still the active experimental compute pool
- FM09 is the clearest live 70B proof point
- EXO is documented and paused
- `llama.cpp` and related local inference paths are the stronger live direction
- the cluster remains central to future PRISM experimentation, especially around local AI and hardware honesty

## Connection To PRISM
PRISM exists because FunkMob proved the underlying ideas on real hardware.

FunkMob answered the questions PRISM needed answered:
- what works on recycled machines
- what fails on recycled machines
- how honest the hardware story needs to be
- which local AI paths are worth productizing

Without FunkMob, PRISM would be speculation.
With FunkMob, PRISM has evidence behind it.

## Why FunkMob Matters
FunkMob is not impressive because it is clean.
It is impressive because it is real.

It is the part of the project where donated computers, cheap RAM, distributed inference, and stubborn documentation all met the same test:

Does it actually work?

Sometimes the answer was no.
That is why the yes answers matter.

## Author
Built by [hippynurd](https://github.com/hippynurd).

FunkMob is the proof pool behind the larger product vision:
- recycled hardware
- honest infrastructure
- local AI
- real ownership
- no black boxes
