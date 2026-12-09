---
title: AI Can Cook. But Can You?
description: AI made building almost free. It didn’t make learning free, and most of us didn’t notice the difference until we started feeling a little dumber every week.

---
## AI made building almost free. It didn’t make learning free, and most of us didn’t notice the difference until we started feeling a little dumber every week.

![](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*_cpf-mZyppbtm4z99szRHQ.png)

A while ago, after a discussion about RAG and embeddings, a student asked me something that sounded half like a question and half like a confession: “I could just ask an AI to build the whole thing. It would probably even work. But then I’d have a shiny RAG app and no idea what’s happening inside it. How do I build it *and* actually learn the ins and outs?”

I gave him a long answer. A very long answer. Somewhere in the middle of it, I realized it wasn’t really about RAG at all. It was about how to learn anything while you build, in a world where an AI will happily build it for you. So I decided to write it down properly, in a way anyone can adapt to their own projects.

Here’s a quick test. Think of the last thing you built with AI’s help. Now imagine the AI is down tomorrow. Could you rebuild it?

If your honest answer is “yes, mostly,” congratulations, you can close this tab. If it’s “kind of” or a nervous laugh, keep reading. You’re in very large company.

A lot of developers are living a strange contradiction right now. Our GitHub graphs have never been greener. We ship features in an afternoon that used to take a week. And yet many of us feel like our brains are running at 3% battery. We build things we can’t explain, fix bugs we don’t understand, and quietly hope nobody asks “why does this work?” in code review.

This isn’t because AI makes you dumb. It’s because of where the learning used to happen. Before AI, building was slow and painful, and that pain forced you to debug, read docs, and figure out why things broke. **AI removed the friction. Some of that friction was where you were learning.**

So the struggle is now optional. Which means the learning has to become deliberate. That’s what this article is about, and we’re going to explain it with a pot of chickpea curry.

## Takeaway curry vs a chef beside you

Why chickpea curry, of all things? I first gave this as a talk titled *“හදලා කඩලා ඉගෙනගමු”*, which means *“let’s learn by building and breaking”* in Sinhala. When the organizer announced the event, a tiny typo turned it into *“කඩල හදලා ඉගෙනගමු”: “let’s learn by making chickpeas.”* It became a running joke well before the session even started.

![](https://miro.medium.com/v2/resize:fit:1400/1*X5YuZe-suYuyfnduOkVZOQ.png)

So I leaned into it, and used chickpea curry as the analogy for the whole session. The typo explained the idea better than my title did.

Imagine you hire a great chef to cook chickpea curry for you every day for a year. You’ll eat very well. But at the end of the year, can you cook chickpea curry?

No. You’ll be an expert at eating it. Possibly at rating it. Not at making it.

Now imagine the same chef doesn’t cook for you. Instead, they stand beside you while you cook, and answer whenever you ask. You’ll burn a few things, ask a lot of questions, and probably learn faster than any cooking course could teach you.

Same chef. Completely different outcome.

That’s AI. It can **cook for you** or **cook with you**, and it will happily do either. Its default, though, is to cook for you, because that’s what you usually ask for. “Build me a login page.” “Fix this error.” Dinner is served, and you’ve learned nothing about cooking.

To be clear, this isn’t an anti-AI article. Using a pressure cooker doesn’t make you less of a cook. The goal isn’t to use AI less. It’s to know, at every step, which of the two the AI is doing, and to choose.

## How lucky are we?

Stop and think about this for a second. Every one of us now has an experienced cook in the kitchen, all the time. One who is endlessly patient, never makes you feel stupid for asking the same question three times, is awake at 2am, and has nothing better to do than help you.

Previous generations of developers learned from grumpy forum replies, docs written by people who’d long forgotten what it’s like not to know, and the occasional senior who had five minutes on a Friday. We have a kind, patient chef at our service whenever we want.

So throughout this article, I won’t give you magic prompts. Instead, I’ll ask a simpler question at every step: if that chef were standing beside you right now, what would you ask them? Then ask the AI exactly that.

## The recipe: five steps

I call this approach **Pull Learning**: instead of a course pushing topics at you, a goal pulls the knowledge toward you. It runs as a loop of five steps:

1. **Frame:** decide what you’re cooking, and what “done” tastes like.
2. **Scout:** read the recipe before Saturday.
3. **Build:** cook it.
4. **Break:** mess with it on purpose.
5. **Deepen:** learn why the recipe says what it says.

AI makes step 3 almost instant. Steps 4 and 5 are the ones it lets you skip, and they’re exactly where the learning lives. That’s the breaking part of my talk’s title, and the part most of us have quietly stopped doing.

Let’s cook.

## Step 1: Frame

You don’t start by deciding to “learn cooking.” That’s how cookbooks end up as very expensive shelf decorations. You start with something concrete: “I’m making chickpea curry on Saturday. Done when the chickpeas are soft and the gravy tastes right.”

In tech, it’s the same. “Learn load balancing” is a topic. “Run three copies of my app behind one URL and keep it working when one dies” is a goal. Goals have finish lines; topics have reading lists.

### Decide what you want to own

Here’s the part most people skip. Even experienced cooks buy some things ready-made. Plenty of great home cooks buy curry powder instead of roasting and grinding their own, and they choose that on purpose.

So before you start, decide which parts you want to *own* and which you’re happy to delegate. Feeling dumb usually comes from delegating everything by default, without ever deciding.

This is the perfect first conversation with your chef. You wouldn’t say *“make me chickpea curry.”* You’d say: *“I want to learn to make this myself. Which parts really matter, and which are fine to buy ready-made?”* Ask the AI the same: tell it what you want to *learn*, not just what you want *built*, and ask which parts are worth doing yourself.

## Step 2: Scout, or read the recipe before Saturday

There’s a special kind of heartbreak in reading a chickpea recipe at 4pm on Saturday and finding the words “soak overnight.” The guests arrive at 7. The chickpeas do not care about your deadline.

Scouting means spending half an hour seeing the shape of the thing before you start: what it’s for, what the core ideas are, and what beginners always miss. You don’t need to understand it yet. You just need to know what you’re walking into.

This is where having a chef around is brilliant. Before touching a pot, you’d ask them: “What’s this dish really about? What are the few things that matter most? What do beginners always get wrong? Don’t cook anything yet, just walk me through it.”

That last part matters. Without it, an eager chef (and an eager AI) will just cook the whole thing, and you’ll skip straight to dinner.

One caution: AI’s map can be confidently wrong. Check it against the official docs, or a good book’s table of contents, before you trust it with your Saturday.

## Step 3: Build, and keep a magic list

Now you cook. Follow the recipe, ask the chef when you’re stuck, and get something on the table.

Let’s talk about canned chickpeas. They’re great. They save you a night of soaking and an hour of boiling. But if you always use canned, you’ll never learn how long chickpeas take, why they go hard, or what soaking does.

AI-generated code is the canned version. It’s perfectly fine to use, as long as you know that’s what you chose. The problem isn’t canned chickpeas. It’s forgetting there was ever another kind.

### The magic list

Here’s the one rule for this step: **you’re allowed to use things you don’t understand, but never silently.**

Keep a list. Every time you use something you couldn’t explain, it goes on the list. Why does the recipe add coconut milk last? Why fry the spices first? Why does this config have `proxy_set_header` in it? Onto the list.

This list is the most valuable thing you’ll produce in this step. More valuable than the code. It’s a map of exactly what you don’t know yet.

Your chef is perfect for this. You’d cook with them one step at a time, not watch from the doorway while they do the whole dish. And every time something felt like magic, you’d ask: “Why do we do it this way? What happens if we don’t?” Do exactly that with the AI: small steps, and a “why?” for anything you couldn’t explain.

## Step 4: Break, mess with it on purpose

The curry is done. It tastes good. Most people stop here. This is exactly where you shouldn’t.

Breaking is where you find out whether you understand the dish or just followed instructions very obediently. And it’s the step AI made the easiest to skip. Something fails, you paste the error, the AI pastes back a fix, everything works, and you’ve learned precisely nothing.

### Play “what happens if”

The rule is simple: **predict first, then check.**

- What happens if you add the tomatoes before the chickpeas are soft? *(They stay hard. Acid slows the softening.)*
- What if you skip the soak? *(Still hard after the usual cooking time. Budget an extra hour and some regret.)*
- What if you add a pinch of baking soda? *(They soften much faster.)*
- What if you boil the coconut milk hard? *(It splits and goes greasy.)*

Now the tech version: you have three instances behind a load balancer. You kill one in the middle of a request. What happens to that request? What happens to the next one? Predict it, then actually do it. Whatever surprised you goes on the magic list.

### Turn off the GPS

You can drive anywhere with GPS. But turn it off and take a detour, and you find out whether you know the city or just know how to follow a blue line.

Five quick tests for “do I understand this, or did I just make it work?”:

1. Predict what happens before you change something, then check.
2. Break it on purpose and predict how it fails.
3. Change one requirement and adapt it without searching.
4. Explain it out loud without notes.
5. Rebuild it from scratch and see if you can make better decisions this time.

### Let the chef quiz you

Imagine your patient chef at this stage. You wouldn’t ask them to taste it and fix it for you. You’d say things like:

- “Quiz me. Ask me what happens if I change something, and let me answer first.”
- “What could go wrong if I cooked this for fifty people instead of five?”
- “Here’s how I think it works. Tell me where I’m wrong.”
- “Help me set up a tiny experiment to see what really happens if I add the tomatoes too early.”

And when something goes wrong mid-cook, a good teacher doesn’t grab the spoon out of your hand. They ask you questions until you spot the problem yourself, and only give a hint when you’re truly stuck.

It’ll feel slower. It is slower, by about ten minutes. Those ten minutes are the difference between a developer who uses AI and one who’s being used by it.

## Step 5: Deepen, or why the recipe says what it says

Remember the magic list? Now you pay it off.

This is the moment you finally learn why. Acid stops chickpeas softening. Baking soda speeds it up. Many spice flavors dissolve in fat, not water, which is why you fry them in oil first. Suddenly the recipe isn’t a list of rules you obey. It’s a set of decisions you understand, and could change.

Here’s the funny thing: if you’d read all that chemistry before cooking, it would have been boring and you’d have forgotten it by Tuesday. After you’ve had hard chickpeas and a split gravy, it’s fascinating. That’s why this step comes after Build and Break, not before. I like to put it this way:

> Practice makes theory readable. Theory makes practice transferable.

The second half matters just as much. Once you know acid slows the softening, you know it for beans and lentils too, not just this one curry. Understanding the why is what lets you carry a lesson from one project to the next.

![](https://miro.medium.com/v2/resize:fit:1400/1*oUc74Hwe5lq4nU91gxtOxw.png)

### The trap: explanations that feel like understanding

LLMs writes beautiful explanations. You read one, nod along, feel smart, and remember nothing the next day.

So don’t ask your chef to recite the chemistry. Ask them to teach it: “Why does acid keep chickpeas hard? Don’t just tell me, ask me questions until I get it.” Or: “What did cooks do before this technique, and why did it win?” A human chef might get tired by the third “but why?”. Yours never will.

Then go read the real source: the docs, the spec, the original paper. AI is a great guide to the library. It shouldn’t be the only book you read.

The test for this step is simple. Close the chat window and explain it yourself. If you can’t, you read it, but you didn’t learn it.

There’s one ingredient I haven’t named yet, even though it’s been there all along: **pain**. Every technique exists to solve a problem, but AI can hand you the solution before you’ve ever experienced the problem. Sometimes, feeling that pain first is what makes the solution finally click.

There’s a lot more to unpack here, so let’s save it for another article.

## Could you cook it tomorrow?

That’s the only question that matters. Not “did it work?” Everything works now; AI made sure of that. The question is whether you could do it again, change it, fix it, or explain it to someone else.

So use your chef the way you’d use a real one standing beside you. Let them cook for you for the parts you’ve decided not to learn, and cook *with* you for everything else.

## Homework

Pick one thing you built with AI recently. Run the five “turn off the GPS” tests on it this week. Whatever you can’t answer is your next magic list, and probably your next favorite thing to learn.

And before you go, take a moment to be grateful. For most of history, learning something properly meant finding a teacher who had time for you, and very few people were that lucky. Now every one of us has a patient, tireless chef in the kitchen, at any hour, for any question. If you’re curious, there has never been a better era to be a learner.

What a time to be alive!

Happy cooking.