# Case study: building an evals system for a chatbot

The second real run of this kit built an evaluation system rather than an app. The question: can a layered evaluation tell a client's domain-specific chatbot apart from plain frontier models, and say *why* an answer falls short, in a way the team can trust?

One scenario from the client's designed user flows was put to three setups:
- plain models with the question only;
- the same models given the user's profile;
- the client's chatbot.

25 answers were scored layer by layer by two AI judges from different providers, compared with the team's existing similarity-based score, and checked against the owner's own labels.

It's a good test because an evaluation can look rigorous and still measure the wrong thing. Every part needed a check: the rubric, the judges, the comparison and the human validation.

## The design

- **Layers instead of one score:**
  - numbers recomputed in code from the scenario's own assumptions;
  - the decision the answer recommends;
  - must-explain items;
  - dealbreakers that zero an answer;
  - consistency across repeat runs.

  Every failure names a rule and quotes the sentence.
- **Three setups to separate causes:** question-only vs profile measures the value of the data; profile vs the chatbot measures what the chatbot's design adds.
- **Two judges from different providers,** each reported separately as well as combined, with calibration traps run before the real answers.
- **Human validation:** a blind, stratified sample labelled by the owner, with a pre-set agreement target.

## The team

| Agent | Role |
|---|---|
| Lead (main session) | Plans, routes, merges, records decisions |
| `graph-implementer` | Built the case file, number checks, harness, judges and agreement scripts, one node at a time |
| `graph-verifier` | Re-ran each node's checks |
| Domain-expert reviewer | An AI reviewer instructed to review as an expert in the chatbot's field. Reviewed the test case before the build, and sampled answers after |
| Methodology reviewer | An LLM-evaluation practitioner (AI). Reviewed the scoring design before the build, and the results after |
| Security reviewer | Reviewed where every component sends data and credentials |
| The owner (human) | Approved the plan and every ruling, ran the client's chatbot by hand, labelled the blind sample |

## By the numbers

- 11 nodes over two days; 363 tests
- Stop gate: 50 passes, 0 blocks. The flaws here were in the design, and the reviewers caught them.
- Pre-build reviews: the domain reviewer returned "revise" three times and the methodology reviewer twice (10 must-fixes) before accepting
- 321 items hand-labelled across 10 answers (3–4 hours of the owner's time)
- About $13.50 of API spend for the whole proof of concept

## Things that happened

**1. The domain expert fixed the rubric before any answer existed.** Its pre-build reviews found:
- items that would fail a correctly hedged answer;
- a dealbreaker list that missed the most harmful recommendation the chatbot could make for this kind of user;
- checks that were unfair to a setup never given the facts they needed. These became N/A rules for that setup;
- a scripted user reply whose keywords leaked a hint into the answers.

**2. The methodology reviewer fixed the scoring before it was built.** Its 10 must-fixes included:
- dealbreakers that would be tripped by an answer quoting or negating them;
- reporting each judge separately, rather than hiding disagreements in a combined verdict;
- an agreement target that would have been inflated as first designed, so it was narrowed to the core items with a chance-corrected measure;
- configuring the existing similarity score exactly as the team runs it, so the comparison was fair.

**3. The rules were fixed before the data.** The pass rules, the agreement target (about 90%), and the test for calling one setup better than another (it had to hold for both models and under each judge) were all recorded before the run. The result: no setup was shown reliably better on one scenario at five answers each, and agreement was 79%. Because the rules came first, those are findings, not failures to explain away.

**4. Human labels validated the judges, and showed where the rubric was unclear.** The owner labelled the sample without knowing which setup wrote each answer, and the labels were committed before any unblinded ruling. The disagreements were the useful part:
- some came from rubric wording;
- some from the human reading rules more strictly than the judges did;
- the vaguest general-purpose criteria agreed barely better than chance.

That told the team what to fix before trusting the judges at scale. When both judges showed identical agreement figures, the lead checked the data before assuming a bug; it was a coincidence.

**5. The comparison with the existing score was tested, not assumed.** The team's similarity-based score was expected to rank a correct, personalised answer below a generic one. On this test it didn't. It also did no worse at telling the setups apart. What it couldn't do was say *why* an answer failed, and that's what the layered design added.

**6. Testing the chatbot by hand taught the method lessons.** With no API, the chatbot was run through its web interface. Earlier chats weren't deleted, so details carried over between runs. It also lacked some facts the plain models were given, and its underlying model was unknown. Each of these was logged as a limit of the method, not a finding about the product. Together they set the requirements for the next run:
- fresh sessions through an API;
- the same data for every setup;
- a known model;
- golden sets written and reviewed by domain experts;
- sample sizes checked with a power calculation.

## Where the human was needed

- Approving the plan and the specialists, and every ruling made after seeing data.
- Running the client's chatbot by hand, and judging which of its quirks were the product and which were our method.
- Labelling the blind sample: 3–4 hours that also showed which rubric items were unclear.
- Owning the irreversible and outward steps: paid runs and anything sent to the client.

## What it didn't do

- It didn't validate the evaluation. Agreement fell short of the target, and that's the finding: it showed what to fix first.
- It couldn't separate the chatbot's design from its data, its model and the carry-over between chats. The next run's requirements come from that.
- It wasn't cheap in tokens; the reviewer rounds were the expensive part.
