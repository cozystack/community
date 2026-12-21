# 0029. A template claim is one per class of a VM, named after the VM and the class, and the controller keeps the template claims a VM owns in step with its entries

- **Number:** `0029`
- **Date:** `2026-12-21`
- **Status:** Accepted
- **Deciders:** `@lexfrei`
- **Proposal:** [`../README.md`](../README.md)
- **Decided in:** [`cozystack/community#175`](https://github.com/cozystack/community/pull/175)
- **Implemented in:** not yet

## Context

[0028](./0028-a-gpuclaim-holds-through-a-gpuallocation-as-a-pvc-through-its-pv.md) made a class entry a shorthand for a claim named `<vm>-gpu-<i>`, where `<i>` was the entry's position in `gpus`, owned by the VM, as @kvaps proposed in [review](https://github.com/cozystack/community/pull/171#pullrequestreview-6430925604). A claim of that name was used only when its class and count matched the entry, and otherwise left alone with a condition on the VM. Whether the controller replaced a claim the VM owned when the entry changed was an open question of the proposal, and nothing deleted the claim of an entry that was removed: it stayed `Bound`, held its units and was billed until the VM was deleted.

A position names a claim after where an entry stands, not after what it asks for. Removing an entry from the middle of `gpus` moved every later entry onto the name of the one before it. A VM whose entries went from a class A and a class B to class B alone met `<vm>-gpu-0` of class A, which did not match, so it could not start, and kept paying for `<vm>-gpu-1`, which no entry named any more. Section 4 already summed the entries of one class against `maxCount`, so the GPUs of a VM were a count per class before step 2 named a claim at all.

## Decision

For a VM on class entries, the controller creates one template claim for each class the entries name, owned by the VM and named `<vm>-gpu.<class>`, with a `count` that is the sum of the `count` of the VM's entries of that class. A class name is a DNS label, which has no dot, so the part of the name after its last dot is the class. A claim name is a DNS subdomain of at most 253 characters and a class name has at most 63, which leaves 185 characters for the VM part. A VM name of at most 176 characters is used whole. A longer one is cut to its first 152 characters, with a final dot turned into a dash, since a label of a DNS subdomain cannot start with the dash that follows, and a VM name has no two dots in a row, and followed by a dash and the first 32 lowercase hexadecimal digits of the SHA-256 of the full VM name, 185 characters in all. A cut VM part is longer than any whole one, so a cut name never equals a whole name, and two cut names are equal only when two VM names share the first 128 bits of their SHA-256. Two VMs therefore share a claim name only through such a collision. The controller keeps the claims of this name that the VM owns in step with its entries, and no other claim the VM may own: it deletes a claim whose class the entries no longer name, and it replaces a claim whose `count` differs from the sum, deleting it and creating one of the sum, since a claim's `count` never changes. It does either only once no VMI uses the claim, so a running VM keeps its GPUs until it stops and a change of its GPUs takes effect at its next start. A claim of that name that the VM does not own is used only when its class and count match, is never deleted or replaced by the controller on this VM's account, and is otherwise left alone with a condition on the VM, as 0028 decided. A pool worker's claims follow the same rule, named after the worker's VM; who owns them stays open, as in the proposal.

## Why not the alternatives

- **Keep `<vm>-gpu-<i>` and add only the rule that keeps a VM's claims in step with its entries.** It would delete or replace the claims that a removed or reordered entry shifted, so removing the first of several entries would send every later one back through the queue, where each can lose its units to an order bound first. A name by class does not move when entries move.
- **`<vm>-gpu-<class>`, with a dash before the class.** A class name may contain `-gpu-`, so a VM `a` on class `b-gpu-c` and a VM `a-gpu-b` on class `c` in one namespace would both name `a-gpu-b-gpu-c`, and the second would meet a claim it does not own. A dot cannot occur in a class name.
- **Change the `count` of a bound claim in place.** A claim of a larger count would need units bound to it after the fact, a second path of binding next to the queue, and a claim of a smaller count would free units without an order to take them. A replacement goes through the one path that exists.

## Consequences

- Reordering a VM's entries, or removing one from the middle, changes no claim of the classes that stay with the same sum.
- A replaced claim goes through the queue like a new order, so a stopped VM whose `count` of a class changes can lose the units of that class to an order that is bound first, and wait at the gate until units free up. A VM whose entries are unchanged keeps the template claims it owns and their units.
- A template claim a VM owns, `<vm>-gpu.<class>` of a class its entries no longer name, stops counting, holding and being billed once no VMI uses it, instead of staying until the VM is deleted.
- A VM that names another VM's template claim through a `claimName` entry depends on that VM's entries: once no VMI uses the claim, it is deleted when the owner's entries drop its class and replaced when their sum changes, and the naming VM's next start is refused while the claim does not exist, as for any reference to a missing claim.
- Two entries of one class become one claim of their sum. The API admits two entries of one class, and section 4 already checks their sum against `maxCount`.
- The open question of the proposal on whether the controller replaces a claim the VM owns when the entry changes is closed by this record.
