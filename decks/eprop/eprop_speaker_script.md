# e-prop presentation — speaker script (plain English)

Paper: Bellec et al., *A solution to the learning dilemma for recurrent networks of spiking neurons*, Nature Communications 11, 3625 (2020).
Course: BCS.50041 · Target: ~6.5 min speaking (7-min slot, 10-min hard cutoff with Q&A).

Pace estimate: ~815 words ≈ 5:25 (150 wpm) to 6:31 (125 wpm). Aim to finish Slide 4 by the 2:30–3:00 mark.

---

## Slide 1: Title (~15 sec)

"Hi everyone. Today I'm presenting a 2020 Nature Communications paper by Bellec and colleagues: 'A solution to the learning dilemma for recurrent networks of spiking neurons,' which introduces a learning method called e-prop."

## Slide 2: Background — why this work? (~45 sec)

"The big question in this paper is: how can the brain—and brain-like chips—learn inside recurrent spiking neural networks?

Normally, we train recurrent networks using Backpropagation Through Time, or BPTT. You run the network forward, save every single step, and then send error signals backward through time.

The problem is that the brain cannot do this. It can't store every past state or send signals backward in time, and doing this on neuromorphic chips like Loihi or SpiNNaker is too expensive.

So the authors' goal is to find an online, local learning rule that still gets close to BPTT's performance."

## Slide 3: Related works & challenge (~50 sec)

"To solve this, the authors borrow two ideas from neuroscience.

First, eligibility traces: when a neuron fires, it leaves a temporary molecular memory at the synapse—like calcium—that lasts up to a few seconds until a later signal triggers learning.

Second, top-down learning signals: chemicals like dopamine send different error messages to different groups of neurons.

Before this paper, every method missed at least one piece. BPTT isn't biological. FORCE needs each synapse to know every other synapse's value. Exact RTRL uses way too much memory. And Feedback Alignment was only built for feedforward networks. Nobody had combined online, local, brain-like learning with BPTT-level accuracy and reinforcement learning all at once."

## Slide 4: Methods 1 — re-factorizing the gradient (~60 sec)

"Here is the main trick behind e-prop. Equation 1 takes the exact BPTT gradient and rewrites it as a **sum over time** — and at each time step, it's a product of two factors.

The second factor, in **blue**, is the eligibility trace e_ji^t. It measures how this synapse affects the neuron's own spike output right now. Because it only looks at the past, each neuron builds it up forward in time, locally — this part is exact, no backward pass. The one caveat is that spikes aren't differentiable, so it uses a smooth stand-in for the spike's slope.

The first factor, in **green**, is the learning signal L_j^t — ideally, how a spike affects the total error. BPTT computes this by going backward through time (Figure 1c, top). e-prop can't do that online, so it approximates: it takes the output error available right now and broadcasts it back through fixed feedback weights (Figure 1d, bottom). That keeps the current error but drops the future, indirect effects — and that's exactly the one approximation in e-prop. The next slide shows the concrete formula for how that broadcast is done.

(Color note: this slide follows the paper's Fig. 1 convention — blue = eligibility trace, green = learning signal.)"

## Slide 5: Methods 2 — trace & learning signal (~55 sec)

"Next, how do we build both pieces?

First, the eligibility trace depends on the neuron type. For a standard LIF neuron, the trace is basically the recent presynaptic spikes, smoothed, times how sensitive the neuron's spike is right now. That memory fades within tens of milliseconds. But for an ALIF neuron—which has an adaptive firing threshold—the trace gains a slow component that lasts hundreds of milliseconds to seconds. That slow trace works like an LSTM's memory cell, and it's the main reason e-prop can handle long time gaps.

Second, we approximate the learning signal L_j^t by sending the current output error straight back to each neuron through feedback weights B_jk. There are three ways to set B_jk: Symmetric copies the output weights—it works best, but copying weights isn't brain-plausible; Random uses fixed random weights, which is the most brain-plausible; and Adaptive lets the feedback weights learn on their own with a local rule."

## Slide 6: Methods 3 — reward-based e-prop (deep RL) (~45 sec)

"What if we don't have exact target labels, like in reinforcement learning where we only get rewards?

The authors combine e-prop with an actor-critic setup so one spiking network learns both the value and the actions at the same time.

This gives a three-factor learning rule in Equation 5. For each synapse, e-prop first multiplies its local trace by that neuron's learning signal, and smooths the result over time. Then a single global reward-error signal δ^t—acting like dopamine—gates the final weight update. The key point: by combining the learning signal with the trace *first*, and only then multiplying by δ^t, the rule cuts down gradient noise—so a single agent can learn stably, with no replay buffer."

## Slide 7: Summary of key results (~55 sec)

"The authors test e-prop on three tasks. It runs completely online, yet comes close to BPTT on all of them.

First, on TIMIT speech recognition, e-prop cuts framewise error from 52% with a global signal down to 34.6%—close to BPTT's 32.9%—and gets 26.4% versus BPTT's 24.7% on sequence recognition, while neurons fire sparsely, below 12 Hz.

Second, on a rodent delayed-cue memory task where cues appear early and the reward comes over two seconds later, only ALIF neurons with slow traces can solve it. Standard LIF neurons fail even with BPTT.

Third, on Atari games like Pong and Fishing Derby, a single online e-prop agent reaches the same score as a standard A3C-LSTM network."

## Slide 8: Critics / my own suggestions (~60 sec)

"To wrap up, here are a few honest limitations from the authors and my own ideas.

First, e-prop is still an approximation: it ignores how a spike indirectly affects future errors through other recurrent neurons. Because of this, it falls behind BPTT when the error only shows up at the very end of a long recurrent chain. Also, symmetric e-prop still needs weight transport—copying the output weights backward—storing one trace per synapse costs O(n^2) memory, and the paper's biological prediction about trace timescales hasn't been tested experimentally yet.

For future work, I suggest four things: systematically testing synthetic gradients to recover those dropped indirect recurrent paths; replacing the simple triangular spike derivative with a learnable one; running real energy benchmarks on Loihi or SpiNNaker chips; and giving different neuron groups different memory timescales to handle both short and long delays.

Thank you—I'm happy to answer any questions!"

---

### Submission reminder
- Email to: y.efleury@kaist.ac.kr, at least 12 hours before the session.
- Subject format: `[BCS.50041] 20253974 – Presentation Slides`
