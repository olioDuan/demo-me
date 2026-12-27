<a href="https://olioduan.github.io/demo-me/examples/yoga-waitlist.html"><img src="assets/logo.png" width="830" alt="demo-me. Try your idea before your AI builds it. Click a live demo."></a>

An agent skill that combines [in-your-own-words](https://github.com/cursor/plugins/tree/main/pstack/skills/in-your-own-words) by Lauren Tan with [grill-me](https://github.com/mattpocock/skills), from Matt Pocock and Google Antigravity, then adds a rough demo you can click.

It solves a problem one developer described under a post about grill-me:

> "you need to play with MVP to answer the next interview question"
>
> [Alex Sidorenko on X](https://x.com/asidorenko_/status/2028842025164881920)

In our test with three AI models, it raised **22 of the 24 issues** on our checklist. [How we tested](#how-we-tested)

```
npx skills add olioDuan/demo-me
```

[Click a live demo](https://olioduan.github.io/demo-me/examples/yoga-waitlist.html) · [Other ways to install](#install) · [中文](README.zh-CN.md)

<p><img src="assets/demo-me.gif" width="600" alt="A studio owner asks for a yoga class waitlist. demo-me asks how late people can cancel, says the idea back, then shows a clickable demo. Booking Mia at 5:40 am while she sleeps makes her miss the class and lose a credit. Asking her first does not."></p>

## Three layers, one conversation

### 1. Ask

<p><img src="assets/1-ask.png" width="600" alt="How late can people cancel today? Any time before class, up to 2 hours before, or you decide the rest."></p>

You get one question at a time, with the answer it would pick already marked. It asks about your situation first, because that's what people forget to mention. Tired of answering? Choose "You decide the rest".

**Where it comes from:** [grill-me](https://github.com/mattpocock/skills) by Matt Pocock, and [/grill-me](https://antigravity.google/docs/commands/grill-me/) in Google Antigravity.

### 2. Say it back

<p><img src="assets/2-say-it-back.png" width="600" alt="One paragraph that repeats the idea, then: Is that what you mean? Yes, that's it. Not quite."></p>

You get one short paragraph in its own words, including the answers it picked for you. If something you asked for no longer fits, it tells you here, before anything is built.

**Where it comes from:** [in-your-own-words](https://github.com/cursor/plugins/tree/main/pstack/skills/in-your-own-words) by Lauren Tan.

### 3. Try it

<p><img src="assets/3-try-it.png" width="600" alt="A spot opens at 5:40 am and Mia is asleep. Book her right away is selected, and her phone at 7:10 am says she missed the class."></p>

You get a web page that looks rough and really works. It shows one to three things you never mentioned. Pick an option and the pretend app changes in front of you.

**Where it comes from:** this layer is new. Some questions you can only answer once you see the result.

## What you see in the demo

<p><img src="assets/inside-the-demo.png" width="830" alt="The demo page with six numbered parts, explained below."></p>

1. **Something you never mentioned.** You asked for empty spots to fill themselves. You didn't say what happens at 5:40 am.
2. **A pretend app that reacts.** The buttons work and the messages change.
3. **Options you could really build,** each with what it gains and what it costs. None of them fit? Write your own.
4. **A way to jump ahead,** for problems that only show up later.
5. **The guesses it made for you,** out in the open. Mark the wrong ones.
6. **A brief to copy.** Your idea, your choices and its guesses, ready for your coding agent.

## Use it

Type `/demo-me`, then say what you want in a sentence:

```
/demo-me <your idea>
```

It works for a new app, one feature or one button:

- "Demo me: an app for calling my parents, who live abroad"
- "Demo me: add comments to my photo app"
- "Demo me: where should the sleep timer go on this screen?"

To go another round, paste the brief back. It starts from your earlier choices and asks only about what's new.

## Install

**Claude Code, Codex, Cursor and other agents**

```
npx skills add olioDuan/demo-me
```

**No terminal?** Open [SKILL.md](skills/demo-me/SKILL.md), copy all of it into your AI chat, and write your idea underneath. In a plain chat the questions come as text, and you answer with a letter.

## Good to know

- It helps you decide. It doesn't design the whole product, and the demo is meant to be thrown away.
- The demo takes a few minutes to build, and much longer with slow models.
- The yoga studio and Mia are made up.

## How we tested

We ran demo-me with Gemini, GPT and DeepSeek in December 2026, once per project and model.

- **A yoga class waitlist, 3 runs:** Gemini and DeepSeek raised all 8 issues on our checklist, and GPT raised 6.
- **Three other projects, 9 runs with a role-played user:** 7 runs met the pass criteria we wrote beforehand.

These were small tests of earlier versions, not a benchmark.

## Credits

Layer 1 adapts `grilling` by Matt Pocock (MIT) and ideas from `/grill-me` in Google Antigravity. Layer 2 adapts `in-your-own-words` from pstack by Lauren Tan (MIT). Both licenses are in [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md). demo-me isn't affiliated with or endorsed by any of them.

## License

[MIT](LICENSE)
