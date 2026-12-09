# AOS Tutor

An unofficial study tutor for Advanced Operating Systems (Politecnico di Milano), packaged as a skill for the command-line tools **Claude Code** and **Codex CLI**, running on your own computer. It works on the published course material (slides, lab handouts, past exam papers, example code) and helps you practise with questions, exercises and explanations.

> [!WARNING]
> **Experimental.** This tutor is being tested. Its content, behaviour and installation may change or disappear at any time, without notice.
>
> **Unofficial and unsupported.** Its answers come from a language model and **may be wrong**, even when they sound confident. The slides, the assigned readings and the lectures are the reference; the syllabus defines the exam. The kinds of exercise it proposes do not reflect the structure or content of the exam.
>
> Only the command-line Claude Code and Codex CLI are supported. The web and mobile chat apps (claude.ai, ChatGPT) cannot install it. Other tools may work, but you are on your own.

## Install

Open Claude Code or Codex CLI in a terminal and paste this prompt. The tool will ask permission to run `git` and write outside your working folder: allow it.

```text
Install the AOS Tutor skill (Advanced Operating Systems, Politecnico di Milano).

1. Source: https://github.com/polimi-aos-lab/aos-tutor (public git repo, SKILL.md at
   the repo root). Install nothing else and from no other source.
2. Destination, depending on which harness you are:
   - Claude Code: ~/.claude/skills/aos-tutor
   - Codex:       ~/.agents/skills/aos-tutor
   If the destination is already a clone of that repo, run `git pull` there instead.
   If it exists and is anything else, stop and ask me.
3. Clone with `git clone --depth 1`. If git is missing, tell me and stop.
4. Check that <destination>/SKILL.md exists and its frontmatter says `name: aos-tutor`.
   Do not run any script from the repository.
5. Tell me where it is installed, how to start it (/aos-tutor in Claude Code,
   $aos-tutor in Codex), how to update it, and show me the Disclaimer section of SKILL.md.
```

## Use

Start it with `/aos-tutor` (Claude Code) or `$aos-tutor` (Codex), then say what you want to study: a topic, a slide deck, a lab or a past exam paper. Some examples (in Codex, write `$aos-tutor` instead of `/aos-tutor`):

```text
/aos-tutor I want to review RCU
/aos-tutor ask me questions on the I/O slides, one at a time
/aos-tutor explain the difference between TSO and PSO, then check that I understood
/aos-tutor I keep confusing tasklets and workqueues
/aos-tutor show me some kernel code with a concurrency bug and let me find it
/aos-tutor give me a small Linux module to write, like the ones in lab 5, and review my code
/aos-tutor let's work on the February 2026 paper, exercise by exercise
/aos-tutor ripassiamo lo scheduling di Linux, in italiano
```

You can answer in your own words, ask for a hint, or say you want to move on. When you stop, the tutor summarises what you got wrong and which pages to review.

**Model.** Use the most capable model your plan offers, with high reasoning effort (in both tools, `/model` lets you choose). Smaller or faster models make more mistakes, especially on memory models, locking contexts and kernel code, and follow the tutor's rules less reliably. With a weaker model, double-check every answer against the slides.

**Update:** say `update aos-tutor`. **Uninstall:** delete the folder (`~/.claude/skills/aos-tutor` or `~/.agents/skills/aos-tutor`).

## License

[CC BY-NC-SA 4.0](LICENSE) (Vittorio Zaccaria, Politecnico di Milano). The license covers `SKILL.md`, `references/` and the instructor's material in `corpus/`. The code in `corpus/examples/` remains the property of its authors, under the terms of the original repositories ([aos-miosix](https://github.com/polimi-aos-lab/aos-miosix), [aos-concurrency](https://github.com/polimi-aos-lab/aos-concurrency)).
