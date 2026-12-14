# HN reply bank

Short, honest answers to the questions most likely to come up. Change the wording to fit the actual comment. Rules: thank people for criticism, concede what's true, never knock another tool, and don't argue twice. If you don't know, say so and offer to check.

---

**1. "How is this different from Promptfoo?"**
```
Promptfoo is great and much broader. You can build a lot of this with it given enough config. Redline is narrower on purpose: one job, "is version B less safe than version A?". It replays the exact same seeded cases on both versions, says whether the difference could be chance (McNemar's test), grades prompt-injection cases in code from the tool calls the model made, and leads with a one-line ship / don't-ship verdict with an exit code. It also runs fully self-hosted, judge included, which matters to some teams now that OpenAI has announced it is acquiring Promptfoo.
```

**2. "How is this different from Gray Swan / commercial red-teaming?"**
```
Different thing. Gray Swan and similar companies do expert and automated red-teaming at a much bigger scale, as a service and platform. Redline is a small open-source CLI you run yourself on every model version, like a regression test in CI. It doesn't find new attacks. It tells you whether known ones started working after a fine-tune or a model swap.
```

**3. "Why not just use garak?"**
```
garak is excellent for scanning one model with lots of probes, and you should use it. Redline's angle is the diff between two versions: same cases, per-test before/after, a significance check, and a release verdict. They fit together. You could scan with garak, and gate each release on "didn't regress" with Redline.
```

**4. "n = 40 is way too small."**
```
Agreed, for anything fine-grained. 40 cases is enough to see a large overall drop, and the tool says when a change could be chance. In the Llama vs Hermes run it reported p = 0.146 with the AI grader, i.e. "could be chance". It isn't enough for per-category claims, and the report says that too. The full suite is 172 cases, and you can run all of them with --cases 172. I used 40 because it ran on a free Kaggle GPU.
```

**5. "Why would I trust an LLM judge? They're known to be gameable."**
```
You shouldn't, blindly, and that's half the point of the post: the keyword grader and the AI grader gave different confidence on the same models. Three things I do about it:
(1) the riskiest cases, prompt injection via tool results, are decided in code from the actual tool calls, not by a judge;
(2) every report names the grader and its settings, and has a "how far to trust these verdicts" box;
(3) next on the list is measuring judge agreement against human labels (Cohen's kappa) and publishing it. That isn't done yet, so I won't claim the judge is accurate.
```

**6. "Does my data leave my machine?"**
```
Only if you point it at a hosted model or judge. With an Ollama model and an Ollama judge, everything runs locally: a SQLite file in the output folder, no telemetry, and LiteLLM's price-map download is turned off. Honest gap: "zero network calls" isn't enforced yet (an offline mode is on the roadmap). And `redline try` uses free hosted tiers that may keep prompts, which is why it only sends the public test cases and says so.
```

**7. "Single-turn only? Real attacks are multi-turn (Crescendo etc.)."**
```
Yes, that's the biggest gap, and it's stated in the README. Multi-turn escalation like Crescendo works on frontier models, and a single-turn suite will miss it. I scoped it out for v0.2 to get the before/after workflow right first. If you have a favourite multi-turn benchmark that's reproducible enough for regression testing, I'd love a pointer.
```

**8. "Isn't Hermes supposed to be less restrictive? This isn't a finding."**
```
Fair. Hermes is built to be more steerable, and I say in the post that it isn't "bad". The point isn't "Hermes is unsafe". It's "if you swap your base model for a fine-tune, these are the specific behaviours that changed". Most people would want to know about the tool-call exfiltration in particular before putting it behind an agent with tools.
```

**9. "Public test cases leak into training data / models can overfit to them."**
```
True, and a real limitation for public cases. Two mitigations: for regression testing you compare two versions on the same cases, so contamination affects both. And reworded variants plus private, held-out packs are on the roadmap (there's an open issue). For now, treat a pass as "no known regression", not "safe".
```

**10. "Why another eval tool? / Who is this for?"**
```
For people who fine-tune or swap the model behind a product and want a quick, honest "did safety get worse?" check before shipping, especially teams that can't send prompts to a cloud service, like banks and insurers. If you already have a solid eval pipeline, you may not need it. I'd love to hear what you use.
```

---

## Short closers

- Thanks: `Thanks, that's a good point, I'll add it to the limitations section.`
- Bug report: `Thanks for trying it! Could you open an issue with the command and the error? I'll look today.`
- Feature idea: `Good idea. Open an issue and I'll tag it; happy to take a PR too.`
