# e-prop presentation — speaker script (plain English)

Paper: Bellec et al., *A solution to the learning dilemma for recurrent networks of spiking neurons*, Nature Communications 11, 3625 (2020).
Course: BCS.50041 · Target: ~6.5 min speaking (7-min slot, 10-min hard cutoff with Q&A).

Pace estimate: ~1085 spoken words ≈ 7:13 (150 wpm) to 8:41 (125 wpm); ~8:01 at a normal 135 wpm. This is now slightly over the 7-minute slot even at a fast pace—with the added synapse/neuron basics (Slide 2) and the role table (Slide 3), the easiest further trims are the Slide 2 or Slide 3 prose, keeping the verified numbers and comparisons. Finish Slide 4 by the 2:30–3:00 mark.

---

## Slide 1: Title (~15 sec)

"Hi everyone. Today I'm presenting a 2020 Nature Communications paper by Bellec and colleagues: 'A solution to the learning dilemma for recurrent networks of spiking neurons,' which introduces a learning method called e-prop."

## Slide 2: Background — why this work? (~45 sec)

"Quick basics first. A synapse is the connection between two neurons, and its weight sets how strongly one affects the other. Each neuron adds up its weighted inputs and fires a spike when its voltage reaches a threshold—so it's a small local unit, not a central decision-maker.

So the question is: how can the brain, and brain-like chips, learn inside recurrent spiking networks? Normally we use Backpropagation Through Time, or BPTT: run forward, save every step, then send errors backward through time.

But the brain can't do that, and it's too costly on neuromorphic chips like Loihi or SpiNNaker. So the goal is an online, local rule that still gets close to BPTT."

## Slide 3: Related works & challenge (~50 sec)

"The authors borrow two ideas from neuroscience—this table shows who does what. A synapse only knows its own input and its neuron's state, so it records its own influence as a local trace, e. A neuron sees the feedback from the output error, so it makes a learning signal, L, shared by its input synapses. The trace builds up on its own; the learning signal later multiplies it. In reinforcement learning there's also a global reward signal, δ—that's in Methods 3.

Before this paper, every method missed a piece. BPTT isn't biological. FORCE needs each synapse to know every other synapse. Exact RTRL uses far too much memory. Feedback Alignment was only for feedforward nets. Nobody had combined online, local, brain-like learning with BPTT-level accuracy—and reinforcement learning too."

## Slide 4: Methods 1 — re-factorizing the gradient (~60 sec)

"Here is the main trick behind e-prop. Equation 1 takes the exact BPTT gradient and rewrites it as a **sum over time**—at each step, a product of two factors.

The second factor, in **blue**, is the eligibility trace e_ji^t. Think of it as each synapse's own receipt of its past work: a local record of how it has been influencing the neuron. Because it only looks at the past, each neuron builds it up forward in time, locally—this part is exact, no backward pass.

The first factor, in **green**, is the learning signal L_j^t: neuron-specific feedback on how neuron j's activity relates to the error. Ideally that's the full effect of a spike on the total error—but that includes future, indirect effects, which BPTT only gets by going backward in time (Figure 1c, top). Because e-prop updates online, in real time, it can't wait to see the future—so it approximates: it broadcasts the error available right now back to each neuron through feedback weights (Figure 1d, bottom). So it uses the error we have now and leaves out the spike's later effects through other neurons.

Putting it together: multiplying the learning signal by the trace tells each synapse how to change. The next slide shows the concrete broadcast mechanism."

> *Presenter note (not spoken): spikes are non-differentiable, so the trace uses a smooth pseudo-derivative as a stand-in for the spike's slope. Mention only if asked.*

## Slide 5: Methods 2 — trace & learning signal (~55 sec)

"Now the concrete mechanism—how we build both pieces.

First, the eligibility trace depends on the neuron type. For a standard LIF neuron, it fades within tens of milliseconds. The ψ in that formula is just a smooth stand-in for the spike's slope, since a spike itself isn't differentiable. But for an ALIF neuron—with an adaptive firing threshold—the trace gains a slow component lasting hundreds of milliseconds to seconds. That slow trace works like an LSTM's memory cell, and it's the main reason e-prop handles long time gaps.

Second, the learning signal L_j^t is that broadcast: send the current output error back to each neuron through feedback weights B_jk. Three ways to set B_jk: Symmetric reuses the output weights; Random keeps fixed random weights; Adaptive updates them locally. The main difference is biological plausibility—Symmetric needs weight sharing, while Random and Adaptive avoid it."

> *Presenter note (not spoken) — Only if asked, what are LIF and ALIF?*
> *LIF (Leaky Integrate-and-Fire): adds incoming signals to a voltage that slowly leaks away. When the voltage crosses a fixed threshold, the neuron fires a spike and its voltage drops by a reset amount.*
> *ALIF (Adaptive LIF): a LIF neuron whose threshold adapts. Each spike raises the threshold, which then slowly decays back—so recent firing makes the neuron harder to fire for a while, giving it a slow memory of its own activity.*

## Slide 6: Methods 3 — reward-based e-prop (deep RL) (~45 sec)

"So far, we built the learning signal from the gap between an output and its target. But rewards don't give us a correct output to compare against. Reward-based e-prop handles that case.

The authors pair e-prop with an actor-critic setup, so one spiking network learns both the value and the actions at once. That gives the three-factor rule in Equation 5: multiply each synapse's local trace by its neuron's learning signal, smooth it, then let a single global reward-error signal δ^t—acting like dopamine—gate the update. δ compares the reward just received plus the estimated value of the next state against the earlier prediction. Combining the learning signal with the trace *first*, and only then multiplying by δ^t, cuts gradient noise. Together with a schedule where episodes gradually get longer while the learning rate decreases, one agent learns stably—no replay buffer, no parallel agents. Short episodes give varied, uncorrelated practice early on; longer ones later let the agent refine those skills."

## Slide 7: Summary of key results (~55 sec)

"Three tasks. e-prop runs fully online, yet stays close to the stronger offline methods.

First, speech recognition. The authors use TIMIT, a dataset of recorded English sentences labeled with their speech sounds. Compared with a global-feedback baseline at 52% framewise error, symmetric e-prop cuts it to 34.6%—close to BPTT's 32.9%—and reaches 26.4% versus 24.7% on sequence recognition (random and adaptive e-prop do about as well here).

Second, a cue-accumulation memory task: cues arrive during the first second, and the network only gets its teaching feedback just after two seconds from the start. Networks with adaptive (ALIF) neurons solve it; the all-LIF version fails even with BPTT.

Third, Atari—Pong and Fishing Derby: a single online e-prop agent reaches the same score as a standard A3C-LSTM network."

## Slide 8: Limitations and future works (~55 sec)

"Finally, four limitations—and what I'd try for each.

The online feedback misses later effects that go through other neurons; I'd test a learned predictor for it.

The spike's sensitivity uses a hand-picked stand-in; I'd let the network learn it and compare.

More connections mean more trace memory; I'd measure the memory and energy cost on spiking chips like Loihi.

And how long a neuron remembers depends on its settings; I'd compare short- and long-memory neurons across different delays.

Thank you—I'm happy to take questions."

> **Presenter notes (not spoken) — Only if asked:**
>
> - **"Later effects through other neurons" (route ii):** when neuron j spikes, it changes other neurons' later activity, which changes later error. The online learning signal skips this indirect future feedback; the eligibility trace still keeps each neuron's own past, so delayed learning still works.
>   - *Concrete example:* adding extra hidden layers made symmetric e-prop fail while BPTT still worked.
> - **Memory cost (O(n²)):** n = number of neurons; a dense network has ~n² connections, each needing its own trace. More generally it scales with the connection count S, so sparse networks cost less (O(S)).
> - **Hand-chosen stand-in = surrogate (pseudo-derivative):** a smooth slope used in place of the spike's true, non-differentiable slope.
> - **Learned predictor of missing feedback = synthetic gradients.** The paper already discusses combining e-prop traces with synthetic gradients (prior work), so this proposal evaluates and extends that—it isn't a new invention or an exact recovery of the future gradient.
> - **Biological prediction:** the paper predicts a neuron's firing-history length is *correlated* with how long its synapse's trace lasts, and calls it experimentally testable—not yet validated. Just setting different model timescales would not test this.


---

### Submission reminder
- Email to: y.efleury@kaist.ac.kr, at least 12 hours before the session.
- Subject format: `[BCS.50041] 20253974 – Presentation Slides`
