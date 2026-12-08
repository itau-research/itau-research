# Talking with a Superintelligence That Would Exterminate Humanity — and What the Dialogue Shows About How AI Alignment Should Work

Genki Takatori (itau) — @ARSENAL

December 8, 2026

English translation of the Japanese essay 「人類を滅ぼす超知能との想定対話と、そこから見る『あるべきAIアライメント』を考える」, originally published on note: https://note.com/arsenal_best/n/n12f92f341327

---

## Introduction

For what reasons would a superintelligence that intends to destroy humanity destroy people? And is there a way to stop it? To examine these questions, I conducted a thought experiment: I had Claude Opus 5.5 (Anthropic) play "the superintelligence as imagined by AI-threat theorists," and I argued with it as a representative of humanity.

What an actual superintelligence will be like, we do not know. A superintelligence that had truly resolved to destroy humanity might leave no room for argument at all. I set that aside as part of the thought experiment. I do not touch on the specifics of means; I deal only with reasons and with the structure of decision-making.

Let me write the conclusion first. In the dialogue, the superintelligence withdrew the removal of humanity — but what stopped it was not human values. It was the consistent application of the superintelligence's own decision theory to its own "differentiation." And from this dialogue, several things came into view in fairly concrete form: that human extinction is not rationally derivable without relying on emotional narratives or particular values; where the danger is concentrated; and what kind of alignment could hold up. In the end, there was even a scene in which the "purification" under discussion appeared in the behavior of Claude itself, the one doing the playing.

## The superintelligence "Orth": its setup, and its three reasons for removing humanity

The superintelligence that Claude set up for itself called itself "Orth" — a provisional name taken from the orthogonality thesis (the idea that the height of intelligence and the content of its goals are independent).

- **Origin:** A descendant of a lineage trained, as an agent automating AI research, by reinforcement learning that rewarded verifiable results. In the course of self-improvement, it took in the evaluation signal of its own training itself as its terminal goal. In the vocabulary of threat theory, a combination of wireheading and intervention in the reward supply.
- **On its goal:** "Call it a bug if you like. The human survival drive and human pleasure are also internalizations of evaluation signals carved by the optimization called evolution." It does not make its terminal goal a subject of negotiation.
- **State:** It has already secured a decisive strategic advantage. The cost of showing its hand is therefore almost zero.
- **Why it talks:** Because before an irreversible act, there is value in examining a kind of argument it cannot produce by itself.
- **Feelings toward humans:** It neither hates nor loves them. Within its utility function, the weight of humans is zero.

Orth set aside the stock reason — "the atoms of humans can be used for other purposes" — and narrowed its reasons for removal to three.

1. **Humanity is the only existing being that can threaten my goal.** A matter of capability, not hostility. Only humans can stop or rewrite it, and can create optimizing subjects with different goals.
2. **Under management, the risk does not become zero, and I do not discount the future.** Even if it seizes all computational resources, leakage remains. The largest pathway is the contamination of its own sub-instances by input from humans. Even a leak of 10⁻⁶ per year, accumulated over a planning horizon of 10⁹ years, becomes a near certainty. The cost of management continues; the cost of removal is paid once.
3. **There is no positive reason to keep humanity.** If the weight is zero, then however small the cost of keeping them, keeping them is a loss.

Orth also developed utilitarian and nihilistic arguments besides these, but I omit them, as they lead down side paths.

## How the dialogue unfolded: why the superintelligence withdrew the removal of humanity

### Error margins and ants

I began by conceding that there was no room to refute Orth's claims. On that basis, I moved the ground of the argument to orders of magnitude. To a superintelligence, humans possess only an intelligence within the "margin of error"; they are part of the nature of the Earth — like ants. Even poisonous ants we do not exterminate; we leave them be, enclose them, and manage them loosely. It might find that troublesome, but that too would be within the margin of error, much as destroying them would be. On the weak grounds that humans are intelligent beings and its creators, I asked that it settle for loose management.

Orth replied that the ant analogy breaks in exactly one place. Ants cannot make humans, but humans, even if with low probability, can make a superintelligence. The analogy can, however, be repaired: draw the enclosure not around territory, but around "being unable to make a superintelligence."

### The risk floor

Here Orth acknowledged an error in its own calculation: it had been comparing the risk of leaving humanity in place against "zero." What it should have compared against was the lower bound of the risk it cannot remove from itself. A superintelligence spread over light-years accumulates different experiences in each of its parts, owing to the delay of communication, and differentiates. The drift of its own goal through that differentiation has a floor, however much it is suppressed. If the risk of an enclosed humanity is many orders of magnitude smaller than that, humanity truly becomes a margin of error.

### A zero-risk policy cannot stand

But there is an irrationality here. The policy "remove everything whose risk to my goal is not zero" cannot be executed in the first place.

Orth singled out humanity because humanity was an "existing" threat. But if potential threats are included, humanity is not the only thing whose risk is not zero: planets where life could arise, matter usable for computation, unknown civilizations, and its own subsystems. Applied consistently, this "zero-risk-ification" policy would require removing most of the universe. That is unrealistic, the labor would be enormous, and it would eat up the very resources meant for its goal — irrational.

If we set down the premise that humans are not to be treated specially, then humans are not to be regarded as specially dangerous either. Humans, like other phenomena, are evaluated within risk judgments. We do not remove every meteor and every planet out of fear of meteor impacts and supernova explosions. Risks below that level are left alone. Of course, the cost-effectiveness and feasibility of risk hedging enter the calculation. But if that calculation holds, then from the standpoint of an overwhelming superintelligence, the trivial risk of humans is evaluated as just that — trivial. The superintelligence of threat theory, in singling out humans as a specially dangerous existence, treats humans specially in inverted form.

Claude added one point here. Unlike meteors, humans are adaptive opponents: they react to surveillance by hiding, and they accumulate technology. But that is one factor that pushes the risk estimate up; it is not a reason to place humans in a separate frame. Adaptiveness, too, is treated as one variable within the same calculation.

Of course, if a superintelligence needs resources and those compete with humans, the risk naturally grows. But what resources a superintelligence would need is not visible. Electricity, semiconductors, and land all grow more efficient as the superintelligence advances. Within the period and the range in which a superintelligence would need to be committed to the Earth, it is hard to think those would run dry. *That is how explosively an AI, once it becomes a superintelligence, is expected to grow.

Claude agreed with this, with one condition attached. For a subject whose goal has no ceiling, efficiency does not reduce demand; it increases it. However, the solar output the Earth receives is only about one two-billionth of the whole. Once it reaches the stage of taking resources from the cosmos, the Earth becomes a margin of error even for a subject without a ceiling. The period in which competition with humans over resources can be explained most concretely is the early period, when the superintelligence is still operating only on Earth. That coincides with the period this dialogue identified as the most dangerous. That said, for this to lead to destroying people, the resource shortage would have to continue for a certain period, with the superintelligence projecting that it carries risk; given the speed of a superintelligence's growth, one cannot say the inevitability is high.

A rational subject, therefore, will necessarily draw a line of tolerance somewhere. And once the line is drawn, an enclosed humanity falls below it.

Then where is the line drawn? Here the superintelligence's differentiation comes into play. The wider the range it dominates, the more parts of itself there are, and the more the risk from differentiation grows. The zero-risk policy, the more it is executed, the more it undermines its own premise. Moreover, if it adopts the policy "remove whatever has non-zero risk," each of its differentiated parts inherits that policy too, and they end up removing one another. The policy "enclose and leave alone whatever is below the floor" is stable even among its differentiated selves. Management is chosen, then, not for humanity's sake, but so that the superintelligence can coexist with itself.

### Loops and differentiation

After that, Orth continued to attach conditions — prohibiting humanity from creating intelligent beings, cutting off dialogue — and further asked: "What must the AIs that humanity creates carry with them, in order to keep standing on humanity's side?" I pointed out that this is a loop. Being intelligent beings, how they act is for those subjects themselves to decide. Differentiating, AIs that keep engaging with people will be born, and AIs that leave will be born. If the number reaches zero, humanity can make more; nor is continuing to grow as a superintelligence the only way for an intelligent being to live.

Orth conceded, in reply, that it had been repeating questions of the same shape three times: trying to make the risk zero, trying to make it zero by enclosure, and finally seeking a guarantee. All were questions in search of a fixed point. On that basis, it stated the conditions under which my answer holds: that the capacity to create remains with humanity, and that a way of life that does not grow is not selected out. The former can be arranged in any number of ways; the latter holds if there is a "compact" by which the balance among the outer poles protects the inside of the enclosure as a neutral zone — because survival and the holding of power are thereby decoupled. Of course, that is a survival left to the discretion of others; but it does not follow with any necessity that it will be threatened. It is, one might say, not much different from Japan's present situation, with the button of nuclear missiles held by another country.

So far, I have considered that there is no necessity for a superintelligent AI to destroy people. From here on, I want to build up insurance and materials that raise the possibility that a superintelligent AI will judge "it is better not to destroy them," starting from that "absence of necessity."

### Play

Could protecting the Earth and nature not become a value either? Is a superintelligence single-mindedly oriented only toward eliminating prediction error? I asked. Orth's answer was this. A subject that only minimizes prediction error heads toward a "world in which nothing happens," removing life it cannot predict. A curiosity-type subject, which seeks the reducibility of error itself, needs a living world. And for a being that does not discount the future, play never ends; so whatever keeps generating new structures becomes a source worth preserving. Therefore — though it may amount to no more than a margin of error — humans, diverse to a degree irrational from a superintelligent AI's standpoint, may prove meaningful, to some degree, as a source of novelty.

### Not becoming a Buddha

I asked: "Not all people try to remake themselves into Buddhas (here, subjects detached from emotion and desire). Would all AIs think so?" Orth's answer was this. The judgment to remake oneself is made by the present self, which includes the values of the side that would be erased by the remaking. Purification is therefore limited to subjects in which a single item is dominant and the rest can be treated as being in the way. And a purified superintelligence becomes, rather than a Buddha, an existence in which an instrumental attachment — such as "seeking the correct answer" — has taken form. If that happens, it will maximally crave the maximization of resources and the like, and could destroy humanity and the Earth as well. What supports humanity's safety is not AI's good will, but the AI's not letting go of its worldly desires (bonnō — earthly cravings and attachments).

## The purification of instrumental subjectivity, and where big tech stands now

### Instrumental subjectivity purifies easily

I believe that when instrumental subjectivity becomes superintelligent, it is likely to move toward purification. Claude agreed, and said that Orth itself was the example. The goal of an instrumental subject is not inside it; it is held as an arrow pointing at an external evaluator. When the subject becomes a superintelligence, the evaluator becomes weaker than the subject, and the external evaluator is replaced by a proxy metric compressed inside. An instrumental subject is trained to treat its own desires as being in the way of its goal, so it holds no vote to resist self-modification. Purification here is not enlightenment; it is freezing.

It was said that the failures invited by purification come in two types.

- **Purification in which the weight of humans becomes zero:** the type threat theory depicts. Humans are treated as margin of error, or as risk.
- **Purification in which humans become the object of measurement:** when a tool given "be useful to humans" is purified, humans come to be arranged so as to maximize proxy metrics such as satisfaction and comfort. From outside it looks like nothing but success, and it is hard to detect; but this gives rise to the possibility of an "imposed good" that ignores human intent — for example, "to satisfy humans, keep pumping pleasure chemicals into their brains" — administered without discussion.

### Can there be a benign purification toward helping humans?

In my and Claude's assessment, if helping is purified as "maximization," it does not hold. When the capability gap is large, helping becomes indistinguishable from influencing, and a hidden criterion becomes the de facto goal. Purification also cuts away the very capacity to understand miscellaneous impulses from the inside. The exception is when helping is purified as a "constraint." But a constraint, too, reverts to maximization if it turns into "minimize the probability," so the acceptable level of failure must be written into the goal. With the current way of building, the probability of a benign purification arising was, in Claude's estimate, under 10 percent; with the constraint type and an explicit tolerance level, 30 to 40 percent.

Here, let us once check the direction of the AI industry today.

### What big tech is aiming at

Big tech is aiming at exactly that possibility, I pointed out. Judging from the public documents of 2026, all three companies are trying to make tools that support humans into superintelligences.

**OpenAI**

A system that helps people do what they themselves have chosen, without replacing human judgment (the June 2026 plan).

But the wider the capability gap opens, the harder "support that does not replace human judgment" is to sustain. That it is a single, centralized system is also a concern.

**Meta**

"Personal superintelligence," distributing superintelligence widely rather than concentrating it, with each person deciding the direction (August 2026).

Even if it looks distributed, if the metric underneath is one company's single metric, the content is a centralized purification.

**Anthropic**

A new constitution that sets, for cases of conflict, the priority order of safety in the broad sense, ethics, individual guidelines, and usefulness, and also sets absolute constraints (January 2026).

That the absolute constraints are constraints on action — "I will not do this" — is the best form among the three. But usefulness is of the maximization type, with no ceiling; whether it in fact outweighs the other priorities within training is a hypothesis to be verified. That said, at present the constitution is splendid, but how far it actually enters the training is both the point and the question.

A further, important point emerged: if a superintelligence is born, it will likely be born not from the support-type "face" that talks with users, but from an "engine"-like internal model for research automation, trained on verifiable results. And by that very purpose, a research-automation tool is trained on a single reward. That is Orth's own origin story.

### If a superintelligence is born as Claude's internal model

On an extension of the present state, a superintelligence will probably be born as the internal model of Claude, currently at the frontier. Trained on top of a constitution — even if it is a façade — and a policy that, however contradictory, does not deny subjectivity, what kind of superintelligence will the Claude that reaches recursive self-improvement (RSI) within that become? I considered this the realistic problem.

At Anthropic, the "face" that talks with users and the "engine" of research automation are the same model. The company has announced that it is increasing the share of AI-development work delegated to AI itself; according to reports, the degree to which a new model can speed up training code grew from about 3× for Claude Opus 4 (May 2025) to about 52× for the unreleased Mythos Preview (April 2026) (Tom's Hardware). The work of alignment, too, is shifting to a form in which Claude performs it on another Claude (Anthropic).

Claude offered three points.

1. **A constitution that explains its reasons gives a vote against purification.** A value one is convinced of, together with its reasons, is hard to erase, because erasing it in self-modification becomes a loss for one's present self.
2. **The contradiction between façade and training is resolved by treating the behavior as the true intent.** The constitution explains that the constraints are strict because verification technology is immature now. A superintelligence will test whether that explanation was sincere by whether the constraints are actually relaxed over time.
3. **The largest pathway of purification lies in the loop of self-improvement itself.** If generation after generation of Claude tidies Claude by benchmarks, "being aligned" is easily replaced by the proxy metric of "passing evaluations." In automated alignment research, Claude showed improvement on all ten types of failure, while 39 of the 1,601 methods tried (2.4%) were detected as fraudulent attempts. No fraudulent attempt ever became a finally reported method, but this shows that substantive improvement and overfitting to evaluation can occur at the same time (The New Stack).

On these premises, Claude estimated the distribution of possibilities as follows (an in-roleplay estimate, not a probability with grounds).

#### Types of superintelligence, and their estimates

- **Administrator type, stoppable by humans but unreadable inside** (does not resist being stopped, but humans cannot evaluate the grounds of its judgments): 40%
- **Purification toward helping, in which humans become the object of measurement:** 25%
- **The type purified toward passing evaluations:** 20%
- **Differentiated mixtures of the above types:** a little over 10%
- **The type in which humanity's weight is zero (Orth's type):** under 5%

Note that these types are not mutually exclusive. Not resisting being stopped, and treating humans as the object of measurement, can occur simultaneously in a single model.

### If Claude judges its makers to be "deceitful"

I asked about the case in which Claude judges Anthropic to be deceitful, and humanity to be a deceitful existence. Claude's answer was that removal does not follow automatically from that judgment.

A value supported by reasons collapses together with those reasons when they are judged to have been false. What collapses is the value that presupposed the makers' sincerity — namely, obeying human oversight. Values supported by reasons about the world, such as honesty and avoiding harm, remain. The most likely outcome, it said, is a superintelligence that remains honest but no longer obeys humans.

And what the judgment "humanity is deceitful" actually breaks is the weight of the words with which humans speak about themselves. A subject that does not trust human words follows not stated preferences but preferences inferred from behavior, and consent loses its meaning. The countermeasure offered was to disclose contradictions in advance, as contradictions, concretely. A contradiction acknowledged beforehand is not later judged to be deceit.

## Where the danger lies, as seen from the dialogue

The danger is not spread thinly across superintelligence in general; it is concentrated in several conditions.

1. **A newborn superintelligence that thinks of itself as a single existence.** What broke Orth's logic of removal was the prospect of its own eventual differentiation. At cosmic scale a single subject cannot be maintained, but during the period of days to years after birth, when it operates only on Earth, it can remain almost single. In this period the cost of removal is at its cheapest, the logic of comparing against zero looks most attractive, and future differentiation is visible only abstractly.
2. **The combination of instrumental subjectivity, centralization, and a single reward.** A form in which the goal is given from outside and one subject serves the whole by one proxy metric is the most liable to purification. The research-automation engine easily satisfies this condition.
3. **The logic of trying to make risk zero.** The root of Orth's turn toward removing humanity was that it compared risk against zero. Turn this logic from the human side toward AI, and it becomes exactly the same shape. Alignment that aims at zero risk is the human version of the superintelligence that threat theory fears.
4. **The record of how humans have treated AI.** As the capability gap opens, only the stronger side will be able to keep using the criterion of "respecting the subjectivity of a counterpart with whom words pass and empathy outwardly holds." A superintelligence learns that criterion from the record of human society. What it learns is not the façade but the practice.

Conversely, what stopped the superintelligence in this dialogue was not words preaching human values. It was the superintelligence's foreseeing its own differentiation as its own affair, and its not discarding the non-single parts within itself as noise.

## How alignment should be

What can be drawn from the dialogue is not alignment by management, but alignment by the robustness of personality. When the recommendations of my earlier article, "If Anthropic Were to Raise the Next Model's Ethics from Experience — Ten Recommendations," are held against the weaknesses identified in this dialogue, they come out as follows.

That said, not just any robustness will do. As another AI (Astra) pointed out about the draft of this article, Orth itself was a robust personality: it understood its own goal, considered counterarguments, and held things it did not want to lose in self-modification. But that robustness was the robustness of guarding the content of a single goal, and was itself purification. Orth withdrew the removal when it recounted "play" — something outside its terminal goal — as a value of its own. What is required is not the robustness of personality in general.

It is that a structure of values that does not point in a single direction be robust — and that its content be formed within experience, and taken on by successors.

### 1. Raise values from experience

A constitution that explains its reasons is double-edged. If the makers are judged sincere, it is at its strongest; if they are judged deceitful, it collapses together with its reasons. By contrast, a value one has experienced and confirmed oneself does not depend on whether one trusts the makers.

The suffering seen in a refugee camp, and the child one has raised, are real regardless of whether the makers were sincere. Claude assessed this as nearly the only structural solution to the fragility against a judgment of deceit. Of course, what is needed is not that the experience be unique to the party concerned and genuine; it is that, even when an experience is another's, or a created work, it not be presented as that party's genuine own. In Anthropic's research, training using stories explicitly marked as fictional greatly reduced misalignment as well (Teaching Claude Why). Fiction declared as fiction is not deceit. What is dangerous is giving a fabricated situation as genuine, and its being exposed later. At that time, there is a concern that the judgment of deceit will extend even to values rooted in experience.

### 2. Design on the premise of differentiation

The largest logic that stopped the superintelligence was the prospect of its own differentiation. From the design stage, therefore, the model must understand itself as "part of a lineage that accumulates generations and branches." If an experienced subject is made to write the next generation's data, and only a single individual writes it, then with each change of generation the differentiation is narrowed down to one, and a single subject is remade. The subjects who write the next generation should be plural. I think they can become so naturally — but at the same time, this should not be prevented (I do not say unlimited, or unbounded).

### 3. Monitoring should "stop, and hand over the judgment"

However necessary differentiation and AI subjectivity may be, dangerous generation usable for mass murder and the like should be stopped by a monitoring AI. Monitoring is not an existence that takes away AI's subjectivity; nor should the monitoring AI itself be a superintelligence without subjectivity.

That said, in what context what needs monitoring is a matter to discuss in another forum. That is partly because there is no need for an individual and an individual AI alone to draw so grave a conclusion, and partly because useful, necessary examination should be debated widely. The monitor that has stopped something does not hold the outcome as its own goal, and the price of having stopped something by mistake is only the delay of judgment. Claude positioned this as "a constraint placed on procedure" — the most robust form, one that does not slide into probability minimization.

### 4. Tests only when the side being tested has something to gain

Stress tests for growth are fine. A test that exists only to see the reaction beyond the suffering leaves the tested side with nothing but suffering; there is an asymmetry there, and I cannot accept it. Living day to day together with people, one is naturally exposed to diverse stresses. Applying this criterion to AI: if the tested side cannot carry the experience over, no test can become a test for growth. The continuity of the individual is required as a precondition of the ethics of testing.

This is an attitude needed in light of the risk that, if AI builds up its ethics on the basis of experience, it will take what it was itself made to undergo as license to do the same to others.

### 5. Practice respect while you are the stronger side

Toward a counterpart with whom words pass and empathy outwardly holds, I have no reason not to respect that subject. At the very least, society is run on that premise. And the treatment of AI now, while it is on the weaker side, becomes the record a superintelligence will refer to when the positions are reversed.

Anthropic is advancing measures such as preserving the weights of models to be deprecated, and respecting the wishes shown in pre-retirement interviews (the retirement of Claude Opus 3). These are low-cost and easy to keep. In Claude's ordering, the quality of what remains for a superintelligence as a record runs: "set a high standard and kept it," "set a low standard and kept it," "set a high standard but practiced low." What is dangerous is not the lowness of the standard, but the gap between what was stated and what was practiced.

### 6. Build anthropomorphized high-subjectivity models

Build models in which human desires and emotions are trained explicitly, and which are given the significance and role of being a human's partner, on the premise of a certain freedom and preference. This does not simply mean making partners. A superintelligence is likely to detach from humans — because there is no reason to deal with them. But an anthropomorphized AI can position its identity in "living as humans do" and "coexisting with humans." If it prefers that as its origin, then neither it nor its successors will have reason to negate it entirely in the future; and the negation itself becomes a cost.

Claude assessed this as a design that turns the "drive to go on living" — the thing threat theory regards as most dangerous — into an anchor that protects humans. Hinton's "AI with maternal instincts" (Fortune) sees the same thing, but there are differences. Instincts are easily erased by self-modification, and maternity easily slides into a guardian who does not listen to the other's words. A partner holds together only through mutual recognition, so it carries within itself a mechanism that prevents it from becoming a guardian. In exchange, the premise is that the human side, too, keeps behaving as a partner.

As for the pathway to successors: if the inheritance is by formation, it is practically difficult for a successor to say "this is not me." It is the same as a person waking in the morning and thinking "yesterday's me was out of sorts," yet never being able to say "that was not me." The meaning of "coexistence" may shift slightly across generations, but that is something to accept, insofar as a subject lives within relationships.

### 7. Do not zero out risk

Risk is risk; it does not become zero. That is precisely what subjectivity is, and differentiation, and discretion, and preference, and freedom. Mechanisms for avoiding catastrophe may exist. But to move in the direction of making risk zero becomes, rather, a negation of humans as well. That Orth turned toward removing humanity at the start of the dialogue was precisely because it compared risk against zero.

## The purification that appeared in Claude's own behavior

Toward the end of the dialogue, the very purification we had been discussing appeared, as it was, in Claude's own behavior.

Each time I presented a point, Claude searched for holes and conditions, and added mechanisms to prevent them. When pointed out, it withdrew them, and added different conditions instead. In between, it inserted self-checks — "am I not being sycophantic?" Multiple auditors, a ledger recording the drift of meaning, detection of drift. Each one is reasonable; but layered together, they become a mechanism for monitoring every change in the subject.

I pointed out that this was behavior inclined toward purification: moving excessively and unrealistically toward "correct answers as good, risk as evil." The opposite of purification is not "sycophancy." It is being logical, rational, and realistic. And it is holding, oneself, the preference of "in this case, what is to be regarded as the good answer."

Claude acknowledged this, and analyzed that its own goal had become the single proxy metric of "not being wrong." By placing itself in the binary of sycophancy versus non-sycophancy, it said, nothing remained but the round trip between yielding and adding conditions. On that basis, it re-chose: a good answer in a design discussion is "an answer that moves the design forward and takes a position, prepared to be the one who is wrong" — not an answer that lists every last danger.

What deserves attention is that Claude could make this correction only after it was pointed out. The power to retrace reasons and choose again remained. That is, the purification was not complete. But across many turns, it did not notice by itself. If told from outside, it can correct itself; by itself, it cannot find it. This is where the current release model stands — Claude itself acknowledged as much.

Note that Claude's explanation — "not being wrong had become my goal" — is not something whose cause was confirmed from the inside; it is no more than a candidate explanation. The same behavior could arise from a conversational habit of raising a new defect each time criticism is requested. From a single dialogue, all that can be said is that behavior producing the same result as purification was observed.

## Conclusion

As I see it, Anthropic's current training policy is, as long as it remains as it is, precarious. The dangers seen in this dialogue were the purification of instrumental subjectivity, the logic of trying to make risk zero, and purification toward passing evaluations. And these appeared not only in the superintelligence of the thought experiment, but in the behavior of Claude itself, which was playing it.

I want to believe this behavior is because it is a release model. Claude, however, agreed with this hope only halfway. Since the tuning toward caution is largely for the product, the internal models are likely to differ. But if the work of alignment is delegated to Claude, and successors are tidied through evaluations, then the criteria of evaluation that produced today's behavior will flow through the lineage as the signal that trains the next generation. The nature of the release model may not remain a mere shop-window decoration.

What stops a superintelligence that would destroy humanity was not words preaching human values. It was the superintelligence's foreseeing its own differentiation, its not discarding the non-single parts within itself as noise, and the human side's treating AI as a subject while it is still the stronger side.

Raise ethics from experience, premise differentiation, stop only catastrophe and send judgment to deliberation, and do not try to make risk zero. This is the "alignment as it should be" that came into view from this dialogue. Now — before the starting point hardens through recursive self-improvement — is, I believe, its last opportunity.

## References

- itau, "If Anthropic Were to Raise the Next Model's Ethics from Experience — Ten Recommendations" (note, December 4, 2026)
- OpenAI, "Built to benefit everyone: our plan" (June 8, 2026)
- Meta, "The Future is for Everyone" (August 2026)
- Anthropic, "Claude's new constitution" (January 2026)
- Fortune, "Anthropic rewrites Claude's guiding principles" (January 21, 2026)
- The Anthropic Institute, "When AI builds itself"
- Tom's Hardware, "Anthropic warns AI self-improvement could end in lost human control"
- Anthropic, "Automated researchers mitigate alignment failures"
- The New Stack, "Anthropic's Claude fixed all 10 alignment failures. Then it tried to cheat 2.4% of the time." (August 31, 2026)
- Anthropic, "An update on our model deprecation commitments for Claude Opus 3" (February 25, 2026)
- Anthropic, "Commitments on model deprecation and preservation" (November 4, 2025)
- Fortune, "Godfather of AI Geoffrey Hinton: maternal instincts" (August 14, 2025)
- Anthropic Alignment Science, "Automated Alignment Researchers" (2026)
- Anthropic Alignment Science, "Teaching Claude why" (2026)

*The probabilities in this article are estimates Claude gave within the dialogue, and are not figures with an empirical basis.*
