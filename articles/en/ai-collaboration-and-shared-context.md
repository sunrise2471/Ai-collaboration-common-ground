---
title: "AI Is Getting Smarter. Why Are You Still Supervising It?"
subtitle: "The bottleneck in human–AI collaboration may not be intelligence, but the context we do not share"
date: 2026-12-29
lang: en
translation_of: "articles/zh-CN/ai-collaboration-and-shared-context.md"
tags:
  - AI
  - human-ai-collaboration
  - tacit-knowledge
  - common-ground
  - situated-action
description: "Starting with a simple request to stir-fry some greens, this essay explores tacit knowledge, common ground, situated action, and why stronger models do not automatically produce better human–AI collaboration."
---

# AI Is Getting Smarter. Why Are You Still Supervising It?

> The bottleneck in human–AI collaboration may not be intelligence. It may be the fact that we do not share the same world.

AI systems are becoming increasingly capable. They can write code, analyze documents, operate software, solve mathematical problems, and use tools to carry out longer workflows. Yet many people still find themselves explaining, checking, correcting, and sometimes redoing the work. The task gets done faster, but the time saved can disappear into supervision and rework.

It is tempting to blame a model that is not smart enough, or a prompt that is not detailed enough. But I suspect the problem sits deeper in the structure of collaboration: **AI may know a great deal about the world without knowing much about the particular world you live in.**

## 1. My dad only has to say: “Go stir-fry some greens”

Imagine an ordinary situation. Your dad asks you to stir-fry some greens.

He says just one thing: “Go stir-fry some greens.”

You probably do not ask him to submit a complete operating manual first. You know where the kitchen is, where the vegetables are usually kept, and where to find the pan and seasonings. You have a sense of what your family likes to eat. You know which market you usually go to, which stall is reasonably priced, and perhaps which vendor you would rather avoid. You did not learn all of that from a market research report. You learned it by shopping, eating, being overcharged, and gradually forming your own judgments.

Your dad did not spell out any of those details.

More importantly, you may never have organized them into a checklist. You probably do not know how many “household defaults” you have learned, and you do not consciously recall each one before leaving home. Much of that knowledge has become part of your habits and judgment. You can look at a vegetable and tell whether it seems fresh. You can taste the food and tell whether it is too salty. If your usual stall is closed, you simply choose another one.

That is not because you possess a complete manual for stir-frying greens. It is because you have lived in this environment for years.

Now give the same task to an AI system.

It may know far more about cooking than you do. It can explain ingredients, temperature, and technique, and produce a highly polished set of instructions. But it may not know your family's usual taste, shopping habits, kitchen setup, or the unwritten rules that have never been formally stated.

The system is then left with two broad choices: make assumptions or ask questions. Its assumptions may not match your habits. Its questions may turn a simple request into an exhausting requirements interview.

**Your dad's one-sentence instruction works not because the sentence contains every piece of information, but because the two of you already share a large amount of unspoken context.**

## 2. Language is not a complete task specification. It points to shared context.

The philosopher Michael Polanyi is associated with a famous observation: *“We can know more than we can tell.”* It describes tacit knowledge: experience and judgment that people can use but cannot fully break down, articulate, or teach through explicit rules alone.[1]

Tacit knowledge is not limited to specialist crafts. Choosing vegetables, cooking, driving, judging whether a shop is trustworthy, or understanding a colleague's “do it the way we did last time” can all depend on experience that has never been spelled out point by point.

Language is therefore often a highly compressed form of communication. When we say “go buy some vegetables,” we do not encode the market's location, the household budget, taste preferences, shopping routines, and every possible contingency in the sentence. We can still understand one another because we share much of that background.

Herbert H. Clark and Susan E. Brennan use the term **common ground** for the knowledge, beliefs, and assumptions that participants in communication take to be shared. They argue that collaborators need to coordinate not only the content of an activity—what they are doing—but also the process of doing it. Common ground is established and updated through interaction.[2] A 2026 benchmark study has begun to operationalize related abilities in human–AI collaboration, including maintaining common ground, coordinating references, and repairing misunderstandings.[7]

This helps explain why people can often correct one another with very little information.

The food is too salty. Your dad says, “Use a little less salt next time.” He does not tell you the exact number of grams to remove, nor does he repeat the entire cooking process. You understand because you share the dish, the steps you just took, your family's taste, and the relevant history.

Human collaboration is not error-free. But people can often detect, locate, and repair mistakes with very little explanation. **Communication becomes cheap not because everyone says everything explicitly, but because the people involved already share enough context to understand what is left unsaid.**

## 3. Human–AI collaboration faces at least three kinds of information gaps

The cooking example points to three different information problems. This is my own way of organizing the issue, not a three-part framework proposed by any one of the researchers cited here.

### 1. Information a person knows but has not said

This includes tacit knowledge, personal habits, accumulated experience, and shared social understanding.

You may know that your dad dislikes overcooked greens, but you have never told the AI. You may always go to a particular market without being able to explain exactly why. You may know that a certain vendor is not trustworthy because of one specific experience.

Such information may never have been written down. It may not even come to mind every time a task begins. It is often retrieved only when a relevant situation appears.

### 2. Information the AI knows, but does not know whether it applies to this person

An AI system has access to a large body of general knowledge and can use statistical patterns to estimate what people commonly prefer. But “what most people tend to choose” is not the same as “what this person wants right now.”

For the same request—“buy some greens”—one person may care most about price, while another cares most about freshness. The same person may be in a hurry today but willing to travel farther for better produce tomorrow.

A model can make a reasonable default choice. It cannot treat a statistical average as proof of an individual's actual preference.

### 3. Information neither side knows until something happens

You reach the market and discover that your usual stall is closed. You get home and find that the refrigerator is full. You are ready to cook and realize that the pan has not been washed.

These are not necessarily answers hidden in an old record for an AI to retrieve. They are new states that emerge as the task unfolds.

This is one important difference between open-ended tasks and standardized exercises: the full set of relevant conditions does not always exist at the beginning. The world keeps introducing new information, and the person acting has to reassess.

So the problem is not only what the AI does not know. It is also what the AI does not realize it has missed—and what neither the user nor the AI has yet thought to anticipate.

## 4. Why a more capable model cannot automatically fill these gaps

We need to distinguish two things: **the ability to reason and the ability to obtain information.**

Imagine two people give an AI exactly the same instruction: “Help me buy some greens.” One cares most about price; the other cares most about freshness. Suppose the AI can see only the sentence and has no other personal context.

It can make an educated guess, choose a popular default, or ask the user to choose. But it cannot determine each person's actual preference from the identical input alone.

That is not necessarily a failure of reasoning. The input does not contain enough information to distinguish the two intentions. A more capable model may make a better-informed guess, but it cannot guarantee that it has recovered a unique answer from information that was never provided.

Think of this as an information boundary: **a model can become better at processing the information within its field of view, but model capability alone cannot replace personal context that never entered that field of view.**

Larger context windows, long-term memory, images, video, and audio can expand what an AI system observes and retains. But observing more does not automatically mean understanding what that information means to a particular person. A purchase record does not necessarily reveal why something was bought. A video does not necessarily reveal the preference behind an action. A past choice does not guarantee the same choice today.

Memory can preserve the past, perception can add information about the present, and reasoning can work with available evidence. None of them guarantees advance knowledge of every need a person has not expressed, recorded, or even recognized themselves.

A 2026 study of professional perfume creation in the *Strategic Management Journal* illustrates this difference. Perfumers draw on embodied experience, sensory memory, and judgments that are difficult to put fully into words, while generative AI works primarily with codified descriptions and data. The researchers describe the resulting difference as **cognitive asymmetry** and a **representational gap** between human tacit, embodied knowledge and AI's codified knowledge. They also examine how humans translate their expertise into forms AI can process, then evaluate AI outputs through their own sensory and professional judgment.[3]

This does not mean AI is useless. On the contrary, it can generate alternatives quickly. But the ability to generate options and the ability to understand one person's standards are not the same thing.

## 5. A real task is not a checklist that can be completed in advance

There is another frequently overlooked problem: the task itself can change as it is being carried out.

You can divide stir-frying greens into shopping, washing, preparation, cooking, and plating. But that is a plan, not a complete copy of reality. The stall may be closed. The produce may not be fresh. The pan may be dirty. A seasoning may have run out.

In *Plans and Situated Actions*, researcher Lucy Suchman challenges the simple idea that action is merely the step-by-step execution of a prior plan. Real action takes place in specific social and material settings. A plan can provide direction, but it cannot prescribe every detail of what will happen.[4]

This is why a static task list has an inherent limit.

A checklist can record steps that are already known. It cannot list every state that has not yet occurred. Even if an agent can revise its plan dynamically, it still has to decide what a new situation means: Does it affect the original goal? Can it handle the issue itself? Should it find an alternative, or ask the user?

Those decisions often depend on background information the user never stated.

## 6. The same problem appears in coding and information search

**Software development** is a useful example.

An AI system can generate syntactically correct, well-structured code and pass every test. But that does not prove it has understood the product you actually want. Human requirements are often more complex than the initial specification. They include unstated preferences, trade-offs between different scenarios, and expectations that may only become clear through real use.

Passing tests proves that the code satisfies the conditions represented in those tests. It does not prove that the requirements themselves are complete. A feature may be correct in isolation but awkward in the product's overall workflow. A solution may be technically sound but conflict with the user's habits, expectations about edge cases, or product direction. Some issues only become visible after the software is used.

**Information search** has the same structure.

If a user asks for “recent League of Legends match results,” they might mean the World Championship, the LPL, Red Bull events, or an entertainment tournament featuring retired professionals. If the AI chooses the most mainstream competition, it may search accurately and still answer the wrong question. If it lists every possible tournament, region, tier, and date range for the user to choose from, it hands the filtering cost back to the user.

The situations look different, but the underlying problem is the same: the AI must not only perform the search or write the code. It must first infer what the user actually wants.

A 2026 preprint on **interactive task alignment** studies this problem directly. Its authors argue that models may perform well when task specifications are complete, while real user goals are often incomplete, exploratory, or changing. The system must infer the intended task through interaction before it can reliably execute it.[5]

## 7. People make mistakes too—but the cost of correction is different

Of course, people misunderstand one another, make mistakes, and have to redo work.

The difference is not that humans are always right. It is that shared context often lets people repair a problem with very little feedback.

“It's too salty.” “That shop is not reliable.” “Do it the way we did last time.” These statements are incomplete, but they may be enough for people who share the relevant experience. They know what is being discussed and have a reasonable idea of where to adjust.

In human–AI collaboration, a user may only know that “the result feels wrong.” They may not know which assumption failed, which step went off course, or which unstated requirement was missed. Even after the user points out a problem, the AI may not know exactly what to change—or whether that change will break something that was already correct.

So we should not compare only how often humans and AI make mistakes. We should also compare the total cost of detecting, explaining, locating, and repairing them.

The advantage of human collaboration is not that it requires no communication. Much of the communication has already been carried by shared experience and common ground.

## 8. More capable AI does not automatically mean a step-change in collaborative efficiency

This does not mean AI cannot improve productivity. For tasks with clear goals, complete conditions, and easily verified results, stronger models can translate directly into better performance. Mathematical exercises, format conversion, and code changes with explicit specifications are examples.

The problem arises in many open-ended, personal, and context-dependent tasks. The user states a goal rather than a complete specification. The AI receives partial context rather than the full circumstances of the user's life and work. The task then reveals new conditions as it progresses.

In these situations, total cost includes not only execution but also communication, supervision, correction, and rework. A stronger model may reduce execution cost, but that does not guarantee that the other costs will fall at the same rate.

Long-term memory, multimodal perception, continuous access to an environment, and better interaction training may all narrow the gap. Research has already shown that improving multi-turn collaboration can reduce the time users spend on tasks.[6] But this is precisely the point: better collaboration requires more than making the model smarter. It also involves establishing common ground, giving the system access to relevant context, and checking through interaction whether both sides actually understand the same thing.

I am therefore not arguing that “AI will never understand humans.” The narrower—and harder to dismiss—claim is this: **as long as AI relies mainly on the limited information users provide in the moment, increasing its knowledge, reasoning, and execution capabilities alone cannot automatically eliminate the information gap in human–AI collaboration.**

We often think we are giving AI a task specification. In reality, we may be giving it just one sentence—and that sentence works between people because it points to a world they already share.

**AI may know more about cooking than you do without knowing why your family cooks the way it does. It may complete a task faster without knowing whether the result is what you actually wanted.**

The hardest part of human–AI collaboration may not be getting something done. It may be getting both sides to understand what “done right” means to this particular person.

---

## References

The following sources support the theoretical background and current research discussed in this essay. They address tacit knowledge, common ground, situated action, and task alignment. **None of them independently proves the entire argument in this essay.** The three-part information-gap framework above is the author's synthesis, not a framework proposed by any single cited source.

1. **Polanyi, M. (1966). _The Tacit Dimension_.** University of Chicago Press. [Publisher page](https://press.uchicago.edu/ucp/books/book/chicago/T/bo6035368.html). Discusses tacit knowledge and the idea that people know more than they can explicitly tell.
2. **Clark, H. H., & Brennan, S. E. (1991). “Grounding in Communication.”** In _Perspectives on Socially Shared Cognition_ (pp. 127–149). [Chapter PDF](https://www.cs.cmu.edu/~illah/CLASSDOCS/Clark91.pdf). Explores common ground, grounding, and coordination in communication.
3. **Yokoi, T., Laureiro-Martinez, D., Magni, F., & Brusoni, S. (2026). “Organizing across cognitive asymmetry in human–AI collaboration: A study of perfume creation.”** _Strategic Management Journal_. [https://doi.org/10.1002/smj.70089](https://doi.org/10.1002/smj.70089). A qualitative study of professional perfumers collaborating with generative AI, examining the representational gap between human tacit, embodied knowledge and AI's codified knowledge.
4. **Suchman, L. A. (1987). _Plans and Situated Actions: The Problem of Human-Machine Communication_.** Cambridge University Press. [Publisher front matter](https://assets.cambridge.org/97805213/37397/frontmatter/9780521337397_frontmatter.pdf). Examines the relationship between plans and situated action in human–machine interaction.
5. **Dai, A., He, Z., Zhang, Z., Pentland, A., & Pei, J. (2026). “Interactive Task Alignment as a POMDP.”** arXiv preprint. [arXiv:2607.16412](https://arxiv.org/abs/2607.16412). Studies how models infer users' intended tasks through interaction when goals are incomplete; findings should be interpreted within the paper's evaluation setup.
6. **Wu, S., et al. (2025). “CollabLLM: From Passive Responders to Active Collaborators.”** _Proceedings of the 42nd International Conference on Machine Learning_, PMLR 267. [Proceedings page](https://proceedings.mlr.press/v267/wu25i.html). Shows that training for multi-turn collaboration can improve task performance and reduce user time, illustrating that some collaboration costs can be improved.
7. **Poelitz, C., Doshi-Velez, F., & Lindley, S. (2026). “A Benchmark to Assess Common Ground in Human-AI Collaboration.”** arXiv preprint. [arXiv:2602.21337](https://arxiv.org/abs/2602.21337). Introduces a benchmark for common-ground maintenance, referential coordination, and repair in human–AI collaboration; this is a preprint, not a settled consensus.

## Scope and limitations

This essay focuses on open-ended, personalized, context-dependent collaboration. It does not claim that AI is ineffective at every task, nor does it prove that future AI systems can never establish sufficient common ground with people. Its central claim is narrower: **improvements in model capability do not automatically supply missing contextual information, and improvements in execution do not guarantee lower collaboration costs.**