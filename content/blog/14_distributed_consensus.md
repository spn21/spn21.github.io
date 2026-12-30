title = "Paxos and Raft"
date = 2026-12-14

[extra]
cover_image = "/covers/third.png"
cover_sentence = " "
tags = ["distributed", "consensus", "Note"]
draft = true
+++

## Paxos

### Design Goals of Paxos:

- Consistency: For as variable, no two nodes will ever decide on different values.

- Availability: Paxos does not ***always*** guarantee availability due to the livelock problem, especially in high-competition scenarios.

- Fault Tolerance: Tolerate up to f crash nodes, requiring a total of 2f + 1 acceptors.

    - Security Assumption: Nodes can be crashed(e.g., cannot receive or send any messages), but not Byzantine(i.e., malicious to send fake messages).
    - Majority Quorum: A proposal is acceptance by at least f + 1 out of 2f + 1 acceptors. The proposer is counted only if it also acts as an acceptor.

### Functionality and Variables in Paxos:

- Functionality of Paxos in This Scenario:
    - Paxos achieves a consensus on the value of the
    variable (e.g., Alice’s account balance).

- Definition of Entities: 
    - Proposer: Might be multiple proposers. Handles clients’ requests, and proposes values to be decided.
        - Branch-I in bank branches.
    - Acceptor: Acceptors evaluate and accept or reject proposals proposed by the proposers (vote).
        - Branch-II, Branch-III, Branch-IV in this scenario.
    - Learner: Learns the decision, that is, the agreed-upon value.
        - Branch-V in bank branches.
    (a node can be both a proposer, a learner, and an acceptor.)
- Definition of Variables:
    - **n**: The number of proposal, which must be globally unique and must be greater than any proposal 
number this proposer has used before.
    - **v**: The value of the variable (Alice’s account balance).

### Details of Paxos:

suppose there are four nodes in the system: 1 Proposer P, 3 Acceptors A, B, C, and C is crahsed

### Phase 1. Prepare Phase:

P send prepare(1).

Proposer P          A              B              C
    |               |              |              |
    |--prepare(1)-->|              |              |
    |--prepare(1)----------------->|              |
    |--prepare(1)-------------------------------->×
    |               |              |
    |<--promise(1)--|              |
    |<--promise(1)-----------------|

A and B receive and provide two responses:

- They promise not to accept any future proposals with a number less than 1.

- If they have previously accepted a proposal, they return the proposal with the highest number that they have accepted.

Once P has received two such "promises"—constituting a majority—it may proceed to the next stage.

### Phase 2. Accept/ Accepted Phase:

Assuming neither A nor B has previously accepted any proposal, P can use its own value, 20.

Proposer P          A              B              C
    |               |              |              |
    |--accept(1,20)>|              |              |
    |--accept(1,20)--------------->|              |
    |               |              |
    |<--accepted----|              |
    |<--accepted-------------------|

If A and B have not committed to a higher number, accept the proposal.

Now: 
    $$ 2 Votes >= f + 1 = 2 $$

20 officially becomes the Chosen Value.

### Phase 3. Learn Phase:

The Learner knows that the majority of Acceptors have accepted (1,20), so it knows that the final consensus result is 20.

The whole process can be recorded as:
Prepare → Ask if you can initiate this round of proposals

Promise → promise to reject lower number and report history

Accept → Request to accept a specific value

Accepted → accept the proposal

Learn → know the final result

### example: Two Proposers, Competing Proposals - 1 value in 1 consensus instance

For example, suppose a replicated database needs to agree on the value of y:
- Step 1: Proposer X Proposes Value 99• X chooses proposal number 1.
    - X sends prepare(1) to B and C.
    - B and C reply with promise(1) (no previously accepted value).
    - X sends accept(1, 99) to B and C.
    - B and C accept and record (1, 99).
- Step 2: Proposer A Starts a New Proposal• A chooses a higher proposal number, say 2.
    - A sends prepare(2) to B and C.
    - B and C receive prepare(2):
    - Both have already accepted (1, 99).
    - According to Paxos, they must reply with promise(2) and include the highest-numbered proposal they have accepted, which is (1, 99).
- Step 3: A Must Use the Previously Accepted Value
    - A receives promise(2) from B and C, both reporting (1, 99).
    - A must now use value 99 in its accept phase, even if it wanted to propose a different value (say, 42).
    - A sends accept(2, 99) to B and C.

![compute](../../public/blog/14-distribute_consensus/image.png)

- Any proposer (say, A) can initiate consensus for "set x=1":
    - A sends prepare(n) to B and C (Phase 1).
    - B and C reply with promise(n).
    - A sends accept(n, "set x=1") to B and C (Phase 2).
    - B and C reply with accepted(n, "set x=1").
    - Once a majority have accepted, "set x=1" is chosen.
- If A fails:
    - Any other proposer (B or C) can start a new round with a higher proposal 
number.
    - The protocol ensures only one value is chosen

### Why Paxos?
- Generalization: Paxos does not require a fixed leader; any node can 
propose.
- Quorum-based: Decisions are made by quorums, not just by a primary.
- Safety: Paxos guarantees safety even with concurrent proposals and 
failures.
- Adoption: Paxos became the foundation for many real-world systems.