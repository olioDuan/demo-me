---
name: "demo-me"
description: "Asks a few questions, says your idea back to check it, then shows a rough clickable demo of what you may not have thought of. Use for \"demo me\" or before building an app, site, feature or UI change."
---

# Demo Me

People can describe an idea clearly and still get something they did not mean. Some points never crossed their mind, and the AI filled them in without saying so. They find out only when they use the result.

This skill catches that early. Ask until the idea is narrow enough, check that you understood it, then let the user try the part most likely to go wrong. It all happens in one conversation.

It does not design the whole product, so never suggest that it will.

Use the user's language and everyday words throughout.

## 1. Ask first

Ask until you could describe what they want in one paragraph without guessing its direction.

- Start from what is already settled: earlier rounds in this conversation, a `demo-me.md` file in the project, or a brief the user pasted. Do not ask about those points again. If the new request goes against an earlier choice, say so and ask which one holds.
- Ask one question at a time, about a concrete situation rather than an idea. Mark the option you would pick. If their earlier choices lean one way, let that guide which one you mark, but still let them choose.
- Use a tappable question tool if you have one, such as `ask_user_input` or `AskUserQuestion`. If you do not, write every question like this, always with the last two options, so that one letter is a full answer:

  **A guest is 20 minutes late. What happens to the table?**

  - **A.** Hold it for them (my pick: most still come)
  - **B.** Give it to the next guest
  - **C.** Something else: tell me
  - **D.** You decide the rest

- Let the request set the number of questions. Moving a button may need none. "An app like Instagram" may need ten.
- Ask about the situation before you ask about preferences: who will use it and who is on the other side, where and when, and how they manage today. People leave these facts out because they seem obvious, and a wrong guess here spoils everything built on it. One or two questions are usually enough. Skip any they have already answered or that a small change does not depend on.
- After that, ask the question that narrows the idea most. If they name an existing product, ask which part of it they want and what should be different.
- Look up what you can, in the files, the code or the conversation. If they are changing something that already exists and you cannot see it, ask how it works today. Never present a rule you made up as the current one.
- When they say "you decide the rest", move on with your own picks.

## 2. Say it back as a question

Pull everything together into one short paragraph in your own words: what they want, for whom, where they will use it, and what problem it solves. For a small change, one sentence is enough. Include the answers you picked for them, and say that you picked them.

Before you send it, check it against each need in their first message. A need they dropped on purpose is settled, so do not ask about it again. If one they still have no longer holds, they may not have noticed. Ask about that first, and offer an option that keeps both sides.

Then ask whether this is what they mean, in the same format, with two options:

- **Yes, that's it.** Build the demo right away, with no more questions.
- **Not quite.** They write what is different. Check their needs again in the same way. Then correct the paragraph, say in one sentence what the change costs them, and ask again.

Apart from a clash like that, keep the gaps you notice until they say yes. Warnings about an idea you have misread only look silly.

## 3. Demo what they did not think of

Some things cannot be settled by asking, because people only know the answer when they see it. Find those now.

Use the idea in your head as its user would, with real names and numbers. Go past the point where everything works: the first day, when it is empty; a mistake; the next day; the other person's side; who can see what. Each time you have to decide something they never mentioned, you have found one.

Keep the one to three where a wrong guess would most get in the way of what they just confirmed. These are the choices in the demo. Decide the rest yourself, and show the guesses that matter most on the demo page, below the choices, in plain words and never folded away. Six to ten is usual, fewer for a small change. Let the user mark any that are wrong. If there are more, put them in the brief and say on the page how many. Leave out anything with one right answer, such as sums adding up or the back button working. Just get those right. If you find nothing worth choosing, still show the confirmed part working, so they can see it.

Build one demo. Add a second only when two separate parts both need one, and never more than two. Build only the screens these choices need, and leave the rest as plain placeholders, so that it is ready in minutes.

Each demo is one self-contained HTML file that opens with a tap and shows only that part, in the shape of the real thing: a phone screen, a web page, or an input and its result if there is no screen.

- Keep the looks rough and the behavior real. Buttons respond, and results come from what the user enters. For sound, video, maps or live data, use a simple stand-in, such as a volume bar that drops, because the real thing takes long to make and adds little here. Use realistic sizes and spacing when the choice is about layout.
- Give each choice two or three options you would be willing to build, with one line on what each gains and costs. Mark the one you suggest.
- When the user switches options, show the difference at once. Jump to the step where the options differ, have the page make any tap needed to reveal it, and scroll that part of the pretend product into view. If the difference only comes with time, add a button that moves time forward.
- Put the options outside the pretend product. On a phone, show one choice at a time, pin the pretend product to the top half of the screen and let the options scroll below it, so that the change stays in view.
- Let the user choose an option, or say "none of these" and write what they want.

Try every option yourself before you send it, at phone size too. If two options look the same after a tap, fix that first.

## 4. Leave them something to hand over

Many people will take the result straight to a coding agent and not come back. So end the demo with a button that copies a complete brief, one an agent can build from without this conversation:

- the paragraph they confirmed
- the choices they made
- your guesses, marked as guesses, and any the user marked as wrong
- technical notes for the builder, if there are any

The page cannot message you, so you only know their choices once they paste the brief back. When they do:

- If they chose "none of these", update the demo once with what they wrote.
- If you can write files in their project, save the brief as `demo-me.md`. Later rounds update that file: add new choices and replace the ones that changed.
- If they want to keep going, start the next round from the brief and ask only about what is new.
- If they say "build it", build from the brief.

## Credits

Step 1 adapts ideas from `grilling` by Matt Pocock (MIT) and `/grill-me` in Google Antigravity. Step 2 adapts `in-your-own-words` from pstack by Lauren Tan (MIT).