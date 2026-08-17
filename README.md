# The Traitors (Hidden-Role Multi-Agent Learning and Game Theory)

A partially observable, multi-agent social-deduction simulation inspired by hidden-role games such as *The Traitors*, *Mafia*, and *Werewolf*.

The project studies how **information quality**, **confidence calibration**, **communication**, **belief updating**, and **learning strategies** affect a group's ability to identify hidden adversarial agents.

> **Project note:** This is an independent academic simulation. It is not affiliated with or endorsed by the creators, producers, broadcasters, or streaming platforms associated with *The Traitors*.

---

## Table of Contents

- [1. Project Overview](#1-project-overview)
- [2. Research Questions](#2-research-questions)
- [3. Game-Theoretic Formulation](#3-game-theoretic-formulation)
- [4. Roles and Objectives](#4-roles-and-objectives)
- [5. Game Loop](#5-game-loop)
- [6. Agent Design](#6-agent-design)
- [7. Information and Evidence](#7-information-and-evidence)
- [8. Communication Model](#8-communication-model)
- [9. Baseline and Learning Agents](#9-baseline-and-learning-agents)
- [10. State, Observation, and Action Spaces](#10-state-observation-and-action-spaces)
- [11. Shared Strategies and Parameter Sharing](#11-shared-strategies-and-parameter-sharing)
- [12. Reward Design](#12-reward-design)
- [13. Experimental Design](#13-experimental-design)
- [14. Evaluation Metrics](#14-evaluation-metrics)
- [15. Statistical Analysis](#15-statistical-analysis)
- [16. Recommended Technical Architecture](#16-recommended-technical-architecture)
- [17. Execution Roadmap](#17-execution-roadmap)
- [18. Minimum Viable Experiment](#18-minimum-viable-experiment)
- [19. Risks and Implementation Pitfalls](#19-risks-and-implementation-pitfalls)
- [20. Testing Strategy](#20-testing-strategy)
- [21. Reproducibility](#21-reproducibility)
- [22. Suggested Deliverables](#22-suggested-deliverables)
- [23. Future Extensions](#23-future-extensions)
- [24. References](#24-references)

---

## 1. Project Overview

This project models a social-deduction game with two hidden roles:

- **Innocents** attempt to identify and eliminate all Traitors.
- **Traitors** attempt to eliminate Innocents while avoiding detection.

Innocents do not know the identities of the Traitors. Traitors know their own team, but they cannot explicitly reveal their role or directly disclose the identities of other Traitors to Innocents.

All agents belonging to the same role can share the same underlying strategy or policy. Individual behavior can still differ because agents possess different:

- private information;
- information quality;
- confidence levels;
- memories;
- observations;
- risk preferences;
- influence levels; and
- belief states.

The main goal is to investigate whether agents can learn from private clues, voting histories, accusations, defenses, and elimination outcomes to make increasingly effective decisions.

The environment is best understood as a **partially observable stochastic game** with hidden roles, asymmetric information, team objectives, and both cooperative and adversarial behavior.

---

## 2. Research Questions

### Primary research question

> How do information quality, confidence calibration, communication, and learning strategy affect the ability of Innocent agents to identify hidden Traitors in a partially observable social-deduction game?

### Supporting questions

1. Does giving Innocents more information always improve their probability of winning?
2. How accurate must private information be before it becomes useful?
3. Can an overconfident but poorly informed Innocent mislead the group?
4. Do calibrated agents make better collective decisions than overconfident agents?
5. Can Traitors learn deceptive voting and communication patterns without explicitly revealing their identities?
6. Which performs better: heuristic reasoning, Bayesian reasoning, reinforcement learning, or a hybrid method?
7. How does communication change the speed and quality of group belief convergence?
8. How does the Traitor-to-Innocent ratio affect the balance of the game?
9. Which public behaviors are most informative about an agent's hidden role?
10. Can learning agents discover strategies such as strategic silence, coalition formation, misdirection, or sacrificing a teammate?

### Example hypothesis

> Calibrated confidence improves collective identification of Traitors, while overconfident agents increase incorrect banishments even when the average amount and quality of information remain unchanged.

---

## 3. Game-Theoretic Formulation

Let:

- `N` be the total number of agents;
- `T` be the number of Traitors;
- `I = N - T` be the number of Innocents;
- `r_i` be the hidden role of agent `i`;
- `h_t` be the complete game history up to round `t`;
- `o_i^t` be the observation received by agent `i` in round `t`;
- `a_i^t` be the action selected by agent `i` in round `t`; and
- `b_i^t(j)` be agent `i`'s belief that agent `j` is a Traitor.

The role of an agent is:

```text
r_i in {INNOCENT, TRAITOR}
```

An agent selects actions using only the information available to it:

```text
a_i^t ~ pi_i(a | o_i^(1:t), b_i^t)
```

The agent does not directly observe the complete environment state or the roles of all other agents.

### Innocent victory condition

The Innocents win when all Traitors have been eliminated:

```text
number of living Traitors = 0
```

### Traitor victory condition

A simple initial rule is that the Traitors win when they reach parity with the living Innocents:

```text
living Traitors >= living Innocents
```

A show-style endgame can be added later, but parity is easier to implement, analyze, and test in an initial version.

---

## 4. Roles and Objectives

### Innocent objective

An Innocent should:

- infer which living agents are most likely to be Traitors;
- share useful suspicions without misleading the group;
- vote to banish likely Traitors;
- update beliefs when new evidence appears; and
- survive long enough to help the Innocent team win.

### Traitor objective

A Traitor should:

- eliminate strategically valuable Innocents;
- avoid attracting suspicion;
- manipulate public beliefs and votes;
- protect other Traitors when doing so is safe;
- distance itself from another Traitor when necessary; and
- survive until the Traitors reach the victory condition.

### Constraints on Traitors

Traitors must not:

- explicitly announce that they are Traitors to Innocents;
- explicitly identify another Traitor as a teammate to Innocents;
- leak hidden-role information through an unintended observation field; or
- use an unauthorized communication channel.

The game may still allow a Traitor to accuse or vote for another Traitor. This permits strategically meaningful behaviors such as distancing or sacrificing a teammate.

---

## 5. Game Loop

A round can contain five phases.

### Phase 1: Private evidence

Each surviving agent receives zero or more clues about other agents.

Examples include:

- Agent 4 voted for an Innocent in the previous round.
- Agent 7 contradicted an earlier public statement.
- Agent 2 was associated with the player eliminated during the night.
- Agent 5 defended a player who was later revealed as a Traitor.
- Agent 6's voting behavior resembles a known suspicious pattern.

Evidence may be accurate or noisy. Its reliability should be controlled by an experimental parameter.

### Phase 2: Public discussion or signalling

Agents may publish a structured message such as:

```text
ACCUSE(agent_3, confidence=0.72)
DEFEND(agent_5, confidence=0.60)
SUSPICIOUS(agent_7, confidence=0.48)
ABSTAIN
```

The first version should use structured communication rather than unrestricted natural language. Structured messages are easier to validate, reproduce, encode as actions, and analyze statistically.

### Phase 3: Circle vote

Every living agent votes for one eligible living agent. The agent with the required number of votes is banished.

The environment must specify:

- whether an agent may vote for itself;
- whether abstention is allowed;
- how ties are resolved;
- whether a revote occurs; and
- whether the eliminated player's role is revealed.

Role revelation should be configurable because it greatly changes the amount of public information available to the agents.

### Phase 4: Traitor elimination

Surviving Traitors select an eligible Innocent to eliminate.

Possible selection rules include:

- majority vote among Traitors;
- highest-priority target;
- a deterministic joint strategy;
- a learned joint policy; or
- random selection from the proposed targets.

### Phase 5: Belief update

Agents update their beliefs using available information such as:

- private clues;
- public accusations;
- public defenses;
- reported confidence;
- voting history;
- eliminated players;
- revealed roles;
- contradictions; and
- patterns of support between agents.

The environment checks terminal conditions after every banishment and night elimination.

---

## 6. Agent Design

Role and personality should be represented separately.

Each agent may have a parameter vector such as:

```text
theta_i = (
    information_access,
    information_accuracy,
    confidence_bias,
    risk_tolerance,
    memory_length,
    reasoning_ability,
    social_influence,
    susceptibility_to_influence
)
```

### Information access

This controls the number of private observations received per round.

```text
Low:     1 clue per round
Medium:  2 clues per round
High:    4 clues per round
```

### Information accuracy

This controls the probability that a clue is correct.

```text
Low reliability:     0.55
Medium reliability:  0.70
High reliability:    0.90
```

### Confidence calibration

An agent's stated confidence should not automatically equal its actual accuracy.

A simple model is:

```text
reported_confidence = clip(estimated_probability + confidence_bias, 0, 1)
```

Where:

- a positive bias produces overconfidence;
- a zero bias produces calibrated reporting; and
- a negative bias produces underconfidence.

Confidence should have one precise definition. A recommended definition is:

> The reported probability that the accused target is a Traitor.

Do not use the same confidence variable to represent information reliability, action certainty, persuasiveness, and target probability simultaneously.

### Memory

Agents can be assigned different memory capacities:

- previous round only;
- last three rounds; or
- complete game history.

### Social influence

Some agents may give additional weight to statements made by highly confident or historically reliable players.

A simple update rule is:

```text
new_belief = (1 - alpha) * private_belief + alpha * group_suspicion
```

Here, `alpha` represents susceptibility to social influence.

---

## 7. Information and Evidence

The evidence generator is a central part of the experiment.

### Evidence requirements

Every generated clue should include:

```python
{
    "observer": 2,
    "target": 5,
    "clue_type": "suspicious_vote",
    "direction": "against_target",
    "reliability": 0.70,
    "round": 3
}
```

### Evidence categories

Possible clue types include:

- voting behavior;
- accusation consistency;
- defense relationships;
- association with eliminated agents;
- contradictions;
- unusual changes in confidence;
- coalition behavior;
- historical behavioral similarity; and
- random investigative clues.

### Evidence quality

If `q` is the reliability of a clue, then:

```text
P(clue is correct) = q
```

Evidence generation should be conditionally related to the true hidden role. Otherwise, clues may contain no learnable signal.

### Avoiding accidental leakage

A clue must not encode the answer through:

- field ordering;
- target IDs;
- message lengths;
- deterministic timing;
- confidence precision;
- random-number seeds; or
- metadata visible only for one role.

---

## 8. Communication Model

### Recommended initial message space

```text
ACCUSE(target, confidence)
DEFEND(target, confidence)
SUSPICIOUS(target, confidence)
NEUTRAL(target, confidence)
ABSTAIN
```

Confidence may be discretized to reduce the action space:

```text
{0.25, 0.50, 0.75, 1.00}
```

### Communication experiments

Compare the following conditions:

1. no communication;
2. accusations only;
3. accusations with confidence;
4. accusations and defenses;
5. accusations, defenses, and confidence; and
6. unrestricted structured communication.

### Preventing covert channels

Agents may learn to communicate hidden information through irrelevant properties. To reduce this risk:

- use a fixed message schema;
- limit confidence precision;
- prevent arbitrary text in the initial version;
- randomize non-semantic ordering where appropriate;
- validate all messages before broadcasting them; and
- ensure that action timing does not reveal private state.

---

## 9. Baseline and Learning Agents

Begin with interpretable baselines before introducing deep reinforcement learning.

### 9.1 Random agents

- Innocents vote randomly.
- Traitors select night targets randomly.
- Public messages are random or omitted.

This provides a minimum-performance baseline and helps validate the simulator.

### 9.2 Heuristic agents

An Innocent can calculate a suspicion score:

```text
S_i(j) =
    w1 * private_evidence_i(j)
  + w2 * suspicious_voting(j)
  + w3 * suspicious_defenses(j)
  + w4 * contradictions(j)
```

The Innocent votes for the living agent with the highest score.

A Traitor can score possible targets using:

```text
U_i(j) =
    lambda1 * threat_level(j)
  + lambda2 * social_influence(j)
  + lambda3 * information_quality(j)
  - lambda4 * suspicion_risk(i, j)
```

This encourages Traitors to remove well-informed or influential Innocents while avoiding actions that would make them appear suspicious.

### 9.3 Bayesian agents

Each Innocent maintains a belief:

```text
b_i^t(j) = P(agent j is a Traitor | information observed by agent i)
```

After receiving evidence `e`, the belief can be updated using Bayes' rule:

```text
P(T_j | e) =
    P(e | T_j) * P(T_j)
    ---------------------------------------------
    P(e | T_j) * P(T_j) + P(e | I_j) * P(I_j)
```

Bayesian agents are valuable because their beliefs are inspectable and their calibration can be measured directly.

### 9.4 Reinforcement-learning agents

After the simulator and baselines are validated, possible learning approaches include:

- tabular Q-learning for a small state representation;
- independent Q-learning;
- policy-gradient methods;
- actor-critic methods;
- recurrent policies for history-dependent reasoning;
- centralized training with decentralized execution; and
- self-play using historical policy checkpoints.

### 9.5 Hybrid agents

A hybrid agent can use Bayesian inference to construct a belief vector and reinforcement learning to select actions from that vector.

```text
observations -> Bayesian belief update -> learned action policy
```

This approach retains interpretable beliefs while allowing strategic behavior to be learned.

---

## 10. State, Observation, and Action Spaces

### True environment state

The complete state may contain:

```python
state = {
    "roles": [],
    "alive_agents": [],
    "round_number": 0,
    "phase": "discussion",
    "vote_history": [],
    "message_history": [],
    "private_clues": {},
    "revealed_roles": {},
    "beliefs": {}
}
```

Only the environment and, if required during centralized training, the training critic may access the full state.

### Innocent observation

```python
observation = {
    "self_id": 2,
    "alive_agents": [0, 2, 3, 5, 6],
    "public_vote_history": [],
    "public_messages": [],
    "private_clues": [],
    "revealed_roles": {},
    "current_round": 4,
    "current_phase": "vote"
}
```

### Traitor observation

A Traitor may receive the same public information plus internally known teammates:

```python
observation["known_traitors"] = [1, 5]
```

This field must never appear in an Innocent observation or an unauthorized public message.

### Initial action space

Keep the first version discrete and constrained:

```text
ACCUSATION: accuse one living agent
DEFENCE:    defend one living agent
VOTE:       vote for one living agent
NIGHT:      select one living Innocent
SILENCE:    make no public statement
```

Composite actions can later be represented as:

```text
(message_type, target, confidence_bucket)
```

### Action masks

Use action masks to block invalid choices, including:

- targeting a dead agent;
- targeting oneself when self-targeting is forbidden;
- taking a night action as an Innocent;
- selecting a known Traitor as a night target;
- voting outside the voting phase; and
- sending multiple messages when only one is permitted.

---

## 11. Shared Strategies and Parameter Sharing

If all members of a role must use the same strategy, use **parameter sharing**.

All Innocents share one policy:

```text
a_i ~ pi_innocent(observation_i, confidence_i, memory_i)
```

All Traitors share another policy:

```text
a_i ~ pi_traitor(observation_i, confidence_i, memory_i)
```

The policy parameters are identical within a role, but the actions can differ because individual observations and internal states differ.

Benefits include:

- compliance with the shared-strategy requirement;
- fewer parameters;
- improved sample efficiency;
- easier comparison between roles; and
- support for different numbers of agents.

Agent identity should not be used as an input unless identity-dependent strategies are intentionally part of the experiment.

---

## 12. Reward Design

Reward design determines whether agents learn meaningful strategies or exploit loopholes.

### Example Innocent reward

```text
R_innocent =
    +10 if Innocents win
    -10 if Traitors win
    + 2 for correctly voting for a Traitor
    - 1 for voting for an Innocent
```

### Example Traitor reward

```text
R_traitor =
    +10 if Traitors win
    -10 if Innocents win
    + 1 for surviving a round
    + 2 when an Innocent is banished
```

### Sparse versus shaped rewards

Evaluate both:

#### Sparse reward

Agents receive meaningful reward only when the game ends.

Advantages:

- directly aligns with winning;
- reduces hand-coded strategic assumptions.

Disadvantages:

- harder to learn;
- delayed credit assignment.

#### Shaped reward

Agents receive intermediate rewards for useful actions.

Advantages:

- faster learning;
- easier early experimentation.

Disadvantages:

- may bias agents toward the researcher's assumptions;
- can create reward-hacking opportunities.

Intermediate rewards should remain smaller than the terminal team reward. Otherwise, an agent may optimize local behavior while reducing its team's probability of winning.

---

## 13. Experimental Design

Change one major factor at a time whenever possible.

### Experiment A: Information quantity

Hold information accuracy and confidence constant.

```text
Condition A1: 1 clue per round
Condition A2: 2 clues per round
Condition A3: 4 clues per round
```

### Experiment B: Information accuracy

```text
Condition B1: accuracy = 0.55
Condition B2: accuracy = 0.70
Condition B3: accuracy = 0.85
Condition B4: accuracy = 0.95
```

### Experiment C: Confidence calibration

```text
Underconfident: confidence = belief - 0.20
Calibrated:     confidence = belief
Overconfident:  confidence = belief + 0.20
```

### Experiment D: Heterogeneous groups

Compare:

- equal information among all Innocents;
- one highly informed Innocent;
- one highly confident but inaccurate Innocent;
- mixed information and confidence;
- mixed memory capacity; and
- different information levels among Traitors.

### Experiment E: Communication

Compare:

- no communication;
- accusations only;
- accusations with confidence;
- accusations and defenses; and
- full structured communication.

### Experiment F: Decision strategy

Compare:

- random agents;
- fixed heuristic agents;
- Bayesian agents;
- reinforcement-learning agents; and
- Bayesian plus reinforcement-learning agents.

### Experiment G: Group composition

```text
8 agents:   2 Traitors, 6 Innocents
10 agents:  2 Traitors, 8 Innocents
10 agents:  3 Traitors, 7 Innocents
15 agents:  3 Traitors, 12 Innocents
```

### Experiment H: Role revelation

Compare:

- eliminated roles are revealed;
- eliminated roles remain hidden; and
- role revelation is noisy or delayed.

### Experiment I: Memory

Compare:

- one-round memory;
- three-round memory; and
- full-history memory.

### Ablation studies

Remove one component at a time:

- no private clues;
- no confidence;
- no communication;
- no memory;
- no voting history;
- no role revelation;
- no social influence; and
- no intermediate rewards.

Ablation studies identify which features actually produce the observed performance.

---

## 14. Evaluation Metrics

Win rate alone is not sufficient.

### Game-level metrics

- Innocent win rate;
- Traitor win rate;
- average number of rounds;
- average number of incorrect banishments;
- number of Innocents eliminated;
- first-Traitor detection round;
- survival time by role;
- probability of reaching the endgame; and
- reward per episode.

### Belief-quality metrics

#### Brier score

For estimated probability `p` and true label `y`:

```text
Brier score = mean((p - y)^2)
```

Lower values are better.

#### Log loss

```text
Log loss = -mean(y * log(p) + (1 - y) * log(1 - p))
```

#### Calibration error

When an agent assigns approximately 70% suspicion to a group of targets, approximately 70% of those targets should actually be Traitors if the agent is well calibrated.

### Social metrics

- influence of each agent on later votes;
- frequency and stability of voting blocs;
- rate of belief convergence;
- persuasion success;
- propagation of false accusations;
- relationship between confidence and influence;
- relationship between historical accuracy and influence; and
- degree of Traitor coordination.

### Strategic metrics

- frequency of a Traitor voting against another Traitor;
- frequency of a Traitor defending another Traitor;
- frequency of sacrificing a teammate;
- night-target selection by target information quality;
- night-target selection by target influence;
- vote entropy;
- communication entropy; and
- policy diversity across game states.

---

## 15. Statistical Analysis

For every experimental condition:

- run a large number of independent games;
- use multiple random seeds;
- report means and uncertainty intervals;
- report effect sizes in addition to significance tests; and
- retain episode-level data for later analysis.

### Suggested analyses

- confidence intervals for win proportions;
- two-proportion tests for win-rate differences;
- logistic regression for predicting team victory;
- mixed-effects models when seeds, maps, or agent groups form repeated measurements;
- ANOVA or non-parametric alternatives for multi-condition outcomes;
- survival analysis for agent elimination time;
- calibration curves for suspicion probabilities; and
- correlation or regression analysis for confidence and social influence.

### Example logistic model

```text
P(Innocent win) = f(
    clue_accuracy,
    clue_quantity,
    confidence_bias,
    communication_type,
    traitor_ratio,
    memory_length
)
```

A practical starting target is at least 1,000 games per condition. The exact number should be supported by a power analysis or by showing that confidence intervals have become sufficiently narrow.

---

## 16. Recommended Technical Architecture

### Suggested repository structure

```text
hidden-role-marl/
├── README.md
├── pyproject.toml
├── requirements.txt
├── environment/
│   ├── __init__.py
│   ├── game_env.py
│   ├── phases.py
│   ├── evidence_generator.py
│   ├── observations.py
│   ├── action_masks.py
│   └── rules.py
├── agents/
│   ├── __init__.py
│   ├── base_agent.py
│   ├── random_agent.py
│   ├── heuristic_agent.py
│   ├── bayesian_agent.py
│   └── learning_agent.py
├── policies/
│   ├── __init__.py
│   ├── innocent_policy.py
│   └── traitor_policy.py
├── training/
│   ├── trainer.py
│   ├── self_play.py
│   ├── opponent_pool.py
│   └── replay_buffer.py
├── experiments/
│   ├── information_quantity.py
│   ├── information_accuracy.py
│   ├── confidence_calibration.py
│   ├── communication_ablation.py
│   └── group_composition.py
├── evaluation/
│   ├── metrics.py
│   ├── statistics.py
│   ├── calibration.py
│   └── plots.py
├── configs/
│   ├── base.yaml
│   └── experiments/
├── tests/
│   ├── test_roles.py
│   ├── test_voting.py
│   ├── test_end_conditions.py
│   ├── test_action_masks.py
│   ├── test_information_leakage.py
│   └── test_reproducibility.py
├── results/
└── run_experiment.py
```

### Suggested technology stack

- Python;
- NumPy;
- Pandas;
- PettingZoo;
- Gymnasium-compatible spaces;
- PyTorch;
- RLlib or a lightweight custom trainer;
- Matplotlib or Seaborn;
- YAML configuration files;
- pytest; and
- MLflow, TensorBoard, or structured CSV logging.

PettingZoo's Agent Environment Cycle API is a particularly good match because this game consists of sequential phases such as discussion, voting, banishment, and night elimination.

---

## 17. Execution Roadmap

### Stage 1: Deterministic simulator

Implement:

- seeded role assignment;
- phase transitions;
- voting;
- tie resolution;
- banishment;
- Traitor night elimination;
- victory conditions; and
- complete event logs.

Use random agents only.

**Exit criterion:** thousands of random games run without invalid states or rule violations.

### Stage 2: Evidence and beliefs

Add:

- private clues;
- configurable evidence reliability;
- suspicion scores;
- confidence values; and
- Bayesian belief updates.

**Exit criterion:** belief updates are verified manually and through unit tests on small examples.

### Stage 3: Structured communication

Add:

- accusations;
- defenses;
- confidence reports;
- silence; and
- social-influence updates.

**Exit criterion:** all public messages follow the schema and reveal no unauthorized information.

### Stage 4: Baseline comparison

Evaluate:

- random agents;
- heuristic agents; and
- Bayesian agents.

**Exit criterion:** results are reproducible and meaningfully different from random performance where expected.

### Stage 5: Reinforcement learning

Add:

- shared role policies;
- self-play;
- recurrent memory if needed;
- opponent pools; and
- checkpoint evaluation.

**Exit criterion:** learned policies outperform appropriate baselines on held-out seeds or opponent sets.

### Stage 6: Ablation study

Remove individual components to measure their contribution.

**Exit criterion:** every claimed performance improvement is linked to evidence from an ablation or controlled comparison.

### Stage 7: Statistical analysis

Produce:

- win-rate intervals;
- calibration plots;
- learning curves;
- effect-size estimates;
- hypothesis tests where appropriate; and
- representative game traces.

---

## 18. Minimum Viable Experiment

A good first version is:

```text
Total agents:                 8
Traitors:                     2
Innocents:                    6
Maximum rounds:               8
Private clues:                1 per Innocent per round
Clue accuracy:                0.70
Communication:                structured accusations
Confidence:                   reported probability
Voting history:               public
Role after banishment:        revealed
Natural-language dialogue:    disabled
Innocent strategy:            Bayesian
Traitor strategy:             heuristic
Policy sharing:               enabled within each role
Simulation count:             5,000 games
```

### Initial study

Compare three Innocent-group conditions:

```text
Condition 1: calibrated confidence
Condition 2: confidence biased downward by 0.20
Condition 3: confidence biased upward by 0.20
```

Keep the clue count, clue accuracy, group composition, Traitor strategy, and game rules fixed.

### Primary outcomes

- Innocent win rate;
- incorrect-banishment rate;
- first-Traitor detection round;
- Brier score;
- group belief convergence; and
- influence of inaccurate accusations.

This experiment is focused, testable, computationally manageable, and suitable for a first report.

---

## 19. Risks and Implementation Pitfalls

### Information leakage

Never let an Innocent indirectly access:

- hidden roles;
- Traitor-only observations;
- global state during decentralized execution;
- unmasked neural-network inputs;
- unauthorized debug logs; or
- replay-buffer fields containing hidden information.

### Non-stationarity

When every agent learns simultaneously, the effective environment changes continuously because opponent and teammate policies are changing.

Possible mitigations include:

- training against frozen opponents;
- alternating which role is trained;
- maintaining an opponent pool;
- training against historical checkpoints;
- centralized training with decentralized execution; and
- evaluating against fixed baseline policies.

### Reward hacking

Agents may maximize reward without playing the intended game.

Examples include:

- accusing every player;
- deliberately ending games early;
- exploiting tie-breaking rules;
- encoding identities through confidence precision;
- using action timing as a covert channel; or
- maximizing survival while reducing team victory.

Inspect representative game traces instead of relying only on aggregate reward.

### Tie handling

Specify one rule clearly:

- revote among tied targets;
- random selection among tied targets;
- no banishment; or
- accumulated-suspicion tie-break.

Random tie-breaking is simple but increases outcome variance.

### Dead-agent behavior

Normally, eliminated agents should:

- stop acting;
- stop sending messages;
- remain in historical logs;
- optionally continue receiving the final team outcome for training; and
- never re-enter the game unless revival is an explicit rule.

### Imbalanced game design

The game may strongly favor one role because of:

- too many Traitors;
- highly accurate clues;
- excessive role revelation;
- overpowered communication;
- poor night-target restrictions; or
- reward asymmetry.

Use random and heuristic baselines to estimate the balance before training learning agents.

### Overfitting

An agent may overfit to:

- fixed agent counts;
- fixed player IDs;
- one opponent policy;
- one evidence generator;
- one tie rule; or
- a small collection of seeds.

Use held-out seeds, opponent pools, and multiple environment configurations.

---

## 20. Testing Strategy

### Rule tests

Verify that:

- roles are assigned in the requested proportions;
- only living agents act;
- dead agents cannot be targeted where prohibited;
- victory conditions trigger correctly;
- valid votes are counted correctly;
- tie rules are deterministic under a fixed seed; and
- the maximum-round rule behaves correctly.

### Information tests

Verify that:

- Innocents never receive `known_traitors`;
- private clues are visible only to their intended observer;
- public messages contain only permitted fields;
- hidden roles are revealed only when configured; and
- global state is not passed to decentralized policies.

### Statistical tests for the simulator

Across many samples, verify that:

- roles are assigned uniformly when intended;
- clue accuracy approximates the configured value;
- random targets are approximately uniform;
- seeded simulations are reproducible; and
- confidence transformations match their configured biases.

### Learning tests

Verify that:

- parameters update after a training step;
- shared policies truly share parameters;
- invalid actions are masked;
- checkpoints can be saved and restored; and
- evaluation mode disables exploration where intended.

---

## 21. Reproducibility

Every experimental run should record:

```yaml
experiment_name: calibrated_confidence
seed: 42
num_agents: 8
num_traitors: 2
max_rounds: 8
clues_per_round: 1
clue_accuracy: 0.70
confidence_bias: 0.00
role_reveal: true
communication: accusation_with_confidence
innocent_policy: bayesian
traitor_policy: heuristic
num_games: 5000
```

Also record:

- source-code version or Git commit;
- dependency versions;
- operating-system information;
- model hyperparameters;
- reward configuration;
- evidence-generation configuration;
- random seeds;
- checkpoint identifiers; and
- evaluation opponent versions.

Do not overwrite raw episode logs. Store summarized results separately from raw data.

---

## 22. Suggested Deliverables

1. Formal game specification.
2. Multi-agent simulation environment.
3. Random, heuristic, and Bayesian baselines.
4. Shared learning policies for Innocents and Traitors.
5. Configurable evidence and confidence systems.
6. Structured communication protocol.
7. Experiment configuration files.
8. Unit and integration tests.
9. Win-rate and calibration analysis.
10. Ablation study.
11. Statistical report with uncertainty intervals and effect sizes.
12. Representative game traces showing emergent behavior.
13. Reproducible source code with fixed seeds.
14. Final report discussing deception, coordination, and collective reasoning.

---

## 23. Future Extensions

After the structured simulation works reliably, possible extensions include:

- natural-language discussion using language-model agents;
- deception detection from message histories;
- learned trust networks;
- graph neural networks for modeling relationships;
- recurrent policies for long-term memory;
- theory-of-mind agents that model other agents' beliefs;
- coalitions and reputation systems;
- variable numbers of Traitors;
- recruitment of new Traitors;
- shields or immunity mechanics;
- hidden role revelation;
- multi-objective rewards;
- human-versus-agent experiments;
- human-in-the-loop voting;
- explainable-agent decisions; and
- transfer to other hidden-role games.

Natural-language agents should be treated as a later extension because unconstrained dialogue introduces additional variability, evaluation difficulty, prompt sensitivity, and covert-channel risks.

---

## 24. References

- Farama Foundation. **PettingZoo Documentation: An API Standard for Multi-Agent Reinforcement Learning.** https://pettingzoo.farama.org/
- Terry, J. K., et al. **PettingZoo: Gym for Multi-Agent Reinforcement Learning.** NeurIPS 2021. https://arxiv.org/abs/2009.14471

---

## Final Recommendation

Build and validate the environment using random, heuristic, and Bayesian agents before introducing reinforcement learning. This creates interpretable baselines and makes it easier to distinguish genuine learned strategy from reward exploitation, information leakage, or simulator bugs.

The strongest initial study is not necessarily the most complex one. A carefully controlled experiment on **information quality and confidence calibration** can already make a meaningful game-theory and multi-agent-learning contribution.
