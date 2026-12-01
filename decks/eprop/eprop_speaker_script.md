# e-prop presentation — speaker script (plain English)

Paper: Bellec et al., *A solution to the learning dilemma for recurrent networks of spiking neurons*, Nature Communications 11, 3625 (2020).
Course: BCS.50041 · Target: ~6.5 min speaking (7-min slot, 10-min hard cutoff with Q&A).

Pace estimate: ~1075 spoken words ≈ 7:11 (150 wpm) to 8:36 (125 wpm); ~7:58 at a normal 135 wpm. This is now over the 7-minute target even at a fast pace—to get back under, trim one of: the Slide 2 BPTT recap, repeated phrasing in the Slide 8 pairs, or the Slide 4 "putting it together" recap. Keep the verified numbers and comparisons. Finish Slide 4 by the 2:30 mark.

---

## Slide 1: Title (~15 sec)

"Hi everyone. Today I'm presenting a 2020 Nature Communications paper by Bellec and colleagues: 'A solution to the learning dilemma for recurrent networks of spiking neurons,' which introduces a learning method called e-prop."

## Slide 2: Background — why this work? (~45 sec)

"The big question: how can the brain—and brain-like chips—learn inside recurrent spiking networks?

Normally we train recurrent networks with Backpropagation Through Time, or BPTT: run forward, save every step, then send error signals backward through time.

But the brain can't do that, and it's too costly on neuromorphic chips like Loihi or SpiNNaker. So the goal is an online, local rule that still gets close to BPTT."

## Slide 3: Related works & challenge (~50 sec)

"To solve this, the authors borrow two ideas from neuroscience.

First, eligibility traces: when a neuron fires, it leaves a short molecular memory at the synapse—like calcium—lasting up to a few seconds, until a later signal triggers learning.

Second, top-down learning signals: chemicals like dopamine send different error messages to different groups of neurons.

Before this paper, every method missed a piece. BPTT isn't biological. FORCE needs each synapse to know every other synapse. Exact RTRL uses far too much memory. Feedback Alignment was only for feedforward nets. Nobody had combined online, local, brain-like learning with BPTT-level accuracy—and reinforcement learning too."

## Slide 4: Methods 1 — re-factorizing the gradient (~60 sec)

"Here is the main trick behind e-prop. Equation 1 takes the exact BPTT gradient and rewrites it as a **sum over time**—at each step, a product of two factors.

The second factor, in **blue**, is the eligibility trace e_ji^t. Think of it as each synapse's own receipt of its past work: a local record of how it has been influencing the neuron. Because it only looks at the past, each neuron builds it up forward in time, locally—this part is exact, no backward pass.

The first factor, in **green**, is the learning signal L_j^t: neuron-specific feedback on how neuron j's activity relates to the error. Ideally that's the full effect of a spike on the total error—but that includes future, indirect effects, which BPTT only gets by going backward in time (Figure 1c, top). Because e-prop updates online, in real time, it can't wait to see the future—so it approximates: it broadcasts the error available right now back to each neuron through feedback weights (Figure 1d, bottom). It keeps the current error but drops future effects routed through other neurons—the one approximation in e-prop.

Putting it together: the trace remembers a synapse's earlier influence, the learning signal tells neuron j how its activity relates to the error, and multiplying the two tells each synapse how to change. The next slide shows the concrete broadcast mechanism."

> *Presenter note (not spoken): spikes are non-differentiable, so the trace uses a smooth pseudo-derivative as a stand-in for the spike's slope. Mention only if asked.*

## Slide 5: Methods 2 — trace & learning signal (~55 sec)

"Now the concrete mechanism—how we build both pieces.

First, the eligibility trace depends on the neuron type. For a standard LIF neuron, it fades within tens of milliseconds. But for an ALIF neuron—with an adaptive firing threshold—the trace gains a slow component lasting hundreds of milliseconds to seconds. That slow trace works like an LSTM's memory cell, and it's the main reason e-prop handles long time gaps.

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

## Slide 8: Limitations and my next tests (~60 sec)

"To wrap up, let me give four limitations, and for each, the test I'd run.

The first is that the online feedback misses some later effects that travel through other neurons. So I'd learn a predictor of that missing feedback and see how much it helps—and since the paper already uses learned feedback, I'd be pushing that further.

The second is that the spike's sensitivity uses a stand-in we pick by hand. There, I'd let the network learn that stand-in and see how it compares.

The third is memory—every connection stores its own trace, so big networks need a lot of it. So I'd measure the real memory and energy cost on spiking hardware, like Loihi or SpiNNaker.

And the fourth is more of an open question: how long a neuron remembers depends on its adaptation setting. So I'd compare short- and long-memory neurons on tasks with different delays.

Thank you—I'm happy to take questions."

> **Presenter notes (not spoken) — Only if asked:**
>
> - **"Later effects through other neurons" (route ii):** when neuron j spikes, it changes other neurons' later activity, which changes later error. The online learning signal skips this indirect future feedback; the eligibility trace still keeps each neuron's own past, so delayed learning still works.
>   - *Concrete example:* adding extra hidden layers made symmetric e-prop fail while BPTT still worked.
> - **Memory cost (O(n²)):** n = number of neurons; a dense network has ~n² connections, each needing its own trace. More generally it scales with the connection count S, so sparse networks cost less (O(S)).
> - **Hand-chosen stand-in = surrogate (pseudo-derivative):** a smooth slope used in place of the spike's true, non-differentiable slope.
> - **Learned predictor of missing feedback = synthetic gradients.**
> - **Biological prediction:** the paper predicts a neuron's firing-history length is *correlated* with how long its synapse's trace lasts, and calls it experimentally testable—not yet validated. Just setting different model timescales would not test this.


---

### Submission reminder
- Email to: y.efleury@kaist.ac.kr, at least 12 hours before the session.
- Subject format: `[BCS.50041] 20253974 – Presentation Slides`
