# y code when ai?

*Hadley Wickham, Chief Scientist, Posit · June 2026*

📺 [Watch the talk on YouTube](https://www.youtube.com/watch?v=oi5mopOO4_Y)

![Title slide: "y code when ai?"](slides/slides.001.jpeg)

Today I wanted to share my thinking about AI. I'm someone who writes a lot of code, and it's really changed the way that I produce our packages, but I still fundamentally believe that code is super important. So that's something we'll talk through today.

![Alternative title slide: "lowkenuinely skills-maxxing fr before you get code-mogged by AI"](slides/slides.002.jpeg)

And given the success of packages like [genzplyr](https://hadley.github.io/genzplyr/), I also have an alternative talk title for you: lowkenuinely skills-maxxing fr before you get code-mogged by AI. So if you understand what that means, you are well set up to succeed in the coming years.

## Big picture

![Illustration: a kneeling man reaching out to a smoking robot rising from a genie's lamp](slides/slides.004.jpeg)

I want to start with the big picture. The first thing is that no matter how you feel about AI, the genie is out of the bottle and it's not going back in. I still feel pretty ambivalent about AI, pretty conflicted. Obviously it can be a tremendous lever in writing better code, but there are also so many negative things, from the environmental impact to increasing the concentration of wealth. It's all built on the theft of intellectual property on an unprecedented industrial scale. So there are lots and lots of bad things about AI, and I still feel conflicted about my use of it, but it also feels like something that we all have to deal with. It's coming, like it or not. We can't put the genie back in the bottle.

![Illustration: a man dancing joyfully with a friendly robot](slides/slides.005.jpeg)

But on the plus side, I think you can actually have a great time with AI. It can be genuinely fun and genuinely empowering.

![Illustration: split scene — a man typing at a typewriter, and the same man relaxing on a couch talking with a robot](slides/slides.006.jpeg)

For me personally, a lot of this resolves around changing the way that I think about producing code. No longer is it me typing code directly into the computer; now I'm having this conversation with a robot — [Claude](https://claude.ai), in my case, which we'll come back to later — that's interpreting my thoughts and providing a remarkable iterative feedback loop that I still find really rewarding.

![Illustration: a man and a robot at a forking path — a bright spring forest on one side, a dark forest on the other](slides/slides.007.jpeg)

But there's definitely a fork in the road — there are two paths you can take when using AI to write code. The first is the one you probably hear the most about in the media.

![Illustration: a man addressing a factory floor full of robots working at computers](slides/slides.008.jpeg)

This is the scenario where you become the manager of an army of robots, a factory of robots who are constantly beavering away day in, day out, and you're frantically trying to feed them with as many good ideas as you possibly can. Taken to its extreme, this leads to something pretty dystopian.

![Illustration: a post-apocalyptic "Gas Town" — a man riding a spiked war truck, cracking a whip over scrappy robots](slides/slides.009.jpeg)

I don't know if any of you have seen Steve Yegge, a pretty famous computer programmer and software engineer; his ["Gas Town"](https://steve-yegge.medium.com/welcome-to-gas-town-4f25ee16dd04) piece depicts this dystopian future where all you're doing is trying to optimize the sheer volume of code that you produce.

![Illustration: robots writing code and flowcharts on whiteboards](slides/slides.010.jpeg)

But that's not the only way forward. There's also a way forward where you use AI to write higher-quality code. One of the things that's really interesting as we learn more about using AI for high-quality software engineering is just how many of the existing best practices — things like good documentation, strong tests, and caring about how your code is organized — continue to be really, really important. And in many ways they're more accessible than they used to be. As the cost of writing code goes down, you can spend more time, or more of Claude's time, architecting your code so it's easier to understand and easier to modify in the future.

![Text slide: "It's still your work"](slides/slides.011.jpeg)

The thing that's really important to hold onto is that regardless of how the code is produced, it's still your work. You are responsible for the work that you and AI do together. If you choose not to engage with that work, you can churn out mediocre work faster than you ever could before, with very little intellectual engagement. But that's not the only option. If you really dig in, I truly believe that you can produce higher-quality work than you ever have before.

![Illustration: a disengaged painter slumped on a phone beside a dull canvas, versus an inspired painter creating a vivid, colorful canvas](slides/slides.012.jpeg)

Because at the end of the day, I think the best metaphor for AI is as an amplifier. If you want to be lazy, you can be more lazy with less effort than at any other time in human history; you can solve problems with basically zero intellectual engagement. But you don't have to do that, because it can also amplify the best of us. You can use it to go deeper, to engage more in any of the domains that you're working in. I love the quote from [Tukey](https://en.wikipedia.org/wiki/John_Tukey) about how statisticians get to play in everyone's backyard, and AI gives us the ability to do so even further, to go even deeper than we have before.

![Illustration: a robot singing into a microphone beside a guitar amplifier](slides/slides.013.jpeg)

To me, that's one of the reasons I think statisticians and data scientists are well poised to do well in this era of AI. We have the skills to program, and these skills are now massively amplified — if you know how to program in one language, you can now effectively program in any language. We have this deep, ingrained skepticism about where data is coming from: who collected it, why did they collect it, what are the things we need to worry about? And we have this understanding of variation, which I think is so important with LLMs, since they're fundamentally stochastic machines. So LLMs and AI are, I think, a massive amplifier. You can certainly use them to amplify the worst aspects of yourself, but you can also use them to amplify the best aspects.

## Practical advice

Now I want to turn my sights on something a bit more practical, and just to make sure we're level set — because there's so much variation in what people understand about AI and LLMs, and the best practices are changing at a frantic rate. If you're basing your opinions on AI as of six months or a year ago, that's badly outdated. So I want to give you some concrete advice about the things that me, my team, and the folks I talk to find most impactful.

![Slide: "Three companies making frontier models" — Claude (Anthropic), ChatGPT (OpenAI), Gemini (Google)](slides/slides.015.jpeg)

First, to be clear, there are three companies producing these so-called frontier models, the best of the best. The first, and my personal favorite, is [Anthropic](https://anthropic.com), who produces Claude. It tends to be a little more expensive than the other models, but in my opinion it's the best all-rounder. It's certainly the model I find best at writing R code — it produces probably 90% of the R code I write today. The responses aren't always great, but they're surprisingly insightful and knowledgeable. It's surprisingly dumb at other times, but we'll come back to that later and talk about how you protect yourself from that kind of dumbness.

Then we've got [ChatGPT](https://chatgpt.com), produced by [OpenAI](https://openai.com). I hear a lot of positive things from my colleagues, particularly for using it for code review. The downside of ChatGPT is that it has the most obviously evil CEO — which isn't to say any of these CEOs are uniformly good, but Altman seems to be particularly, obviously not good.

And finally you've got [Gemini](https://gemini.google.com), by Google. I think this is a bit of a distant third place. The advantage is that Google desperately wants to stay relevant and has huge buckets of money to spend, so if you're trying to save money, Gemini seems to be pretty aggressively subsidized. It's got a pretty good free plan; you can get a lot done with Gemini without spending much money. At the end of the day it's not much worse than OpenAI on that front, and it's also really good at image generation. That's what I use to produce all of the images in the slides I showed earlier — and, of course, because I'm me, that's now all automated in an R package called [bananarama](https://hadley.github.io/bananarama/), which I use to generate the majority of my slides in seconds.

![Slide: "Open models show promise" — Gemma 4 (Google) and Qwen 3.5 (Alibaba)](slides/slides.016.jpeg)

So those are the frontier models — the best, and the most expensive to create and to consume. On the other hand, you've got open models, sometimes also known as local models, because these are models that you can actually download and run on your own computer. There's a lot of promise here. They seem to be roughly trailing behind the frontier models by about six to nine months. So if a frontier model can do something today, then in a year's time you can be reasonably certain that one of these open models is going to be almost as good. That implies something, because there was a really big inflection point in the use of AI for coding that happened around the end of December last year. That's when [Claude Code](https://anthropic.com/claude-code) and [Codex](https://openai.com/codex) really took off — there was a step change in their functionality that has dramatically transformed the practice of software engineering. So based on that prediction, we should expect to see open models getting good right about now, towards the end of the year. And I think we're starting to see that: [Gemma 4](https://ai.google.dev/gemma) from Google and [Qwen 3.5](https://github.com/QwenLM) from Alibaba are showing a lot of promise. My colleague Simon has written a [blog post](https://simonpcouch.com/blog/2026-04-16-local-agents-2/) about this recently, showing that these local agents are getting pretty good.

I think it's better to focus on these being open rather than local, because if you want to run them locally you still need a pretty beefy computer. If you've got a really expensive MacBook, those are pretty good; otherwise you're going to need specialized GPU hardware, which is exceedingly expensive at the moment. But even if you're running an open model on someone else's computer, there's a lot of competition there to drive prices down. So if you want to use one of these open models hosted somewhere else, those tend to be pretty good deals.

![Slide: "You can't just use a chat interface", with a claude.ai screenshot](slides/slides.017.jpeg)

But the most important thing I want to tell you is that if your primary way of using an LLM is through a chatbot interface on the web or your phone, you are missing out on at least 90% of the goodness. Chatbots on the web are great for casual exploration, the questions that come up in your personal life. I use them all the time — to create recipes to use up leftovers in the fridge, to answer questions I have about gardening and things in Texas, and just random facts I want to learn more about. Really fantastic. But if you're using them for data science, for programming, you're missing out on probably 90% of what they can do.

![Diagram: the chat interface branching into two paths — ellmer (writing code to use LLMs) and Claude Code / Posit AI (using LLMs to write code)](slides/slides.018.jpeg)

So what should you be using instead? There are really two paths here. The first is to write code that uses LLMs — for example, using a package like my [ellmer](https://ellmer.tidyverse.org) package, which lets you talk to LLMs from R. The second is using LLMs to write and run code, giving them an environment where they can write the code, run it, look at the output, and then iterate, which, as I'll talk about shortly, is super important.

![Code slide: "Programming LLMs gives data science super powers" — an ellmer type_object / chat_structured example](slides/slides.019.jpeg)

If you're a data scientist, you should learn to program with LLMs, because they give you data science superpowers. In particular, there's a toolkit called [structured data extraction](https://ellmer.tidyverse.org/articles/structured-data.html), which makes it very easy to go from unstructured data — whether that's text, images, PDFs, video, or audio — and get it into a nice tidy rectangle. Once you've got that rectangle, all of your existing statistical and data science skills come into play. This is just a very small snippet of what that looks like in ellmer. First you define what you're trying to extract: I'm going to extract something with names that are strings and ages that are integers. Then I can give it some data and it will extract the name and the age from free, unstructured text.

![Slide: "Like turning images into tidy datasets" — parallel_chat_structured run over photos of handwritten name/age note cards, producing a tidy tibble](slides/slides.020.jpeg)

The really cool thing about this is that you can do exactly the same thing now with images. I made these little note cards. Previously, this is a task that would have required a ton of specialized machine learning; now you can throw it into a bog-standard LLM and extract that data into a data frame, which you can then use in any way — you already know how to use data. So it's super powerful, and it opens up really wide areas of analysis that were previously inaccessible to data scientists.

I think of that as writing code that calls an LLM. We're going to write a function that works like any other function in your programming language, except that behind the scenes it's using an LLM — which means we can give it a vague task that we haven't precisely scoped out, like we normally need to do with coding. The other approach is to run the LLM in an environment where it can write the code, run it, and inspect the outputs. When you think about it, this is eminently reasonable. If you give a human the task to sit down with pen and paper and write some R code or some Python code, you've got to be a pretty darn good programmer before your code actually runs, let alone gives you the right answer reliably. So as a human, what do you do? You take a stab at it, you try it out, you look at what happens, and then you turn the crank to get better and better. This is all about giving the LLM that same opportunity — giving it a harness so that it can run code and get the outputs.

![Screenshot slide: "You get better results when the LLM can run its own code" — Posit Assistant alongside Claude Code running in Positron's terminal](slides/slides.021.jpeg)

There are two ways you can do this inside [Positron](https://positron.posit.co) or [RStudio](https://posit.co/products/open-source/rstudio/). One is to use Posit Assistant, the Posit AI assistant, which you can use with any LLM provider; or you can just run whatever you're currently using inside the terminal. Both of these have pros and cons. The main advantage of Posit Assistant is that you now have an R session, or a Python session, that both you and the AI are collaborating on. That's so useful, because when the AI writes plotting code, you can see the plot; when it writes data manipulation code, you can use the data viewer and actually look at that data. So I think this is super powerful, and it gives you this feedback.

![Slide: "Why does this matter?" — no more copy and paste; knows your installed/loaded packages; knows your variables; can read your plots; gives the LLM a feedback loop](slides/slides.022.jpeg)

So why do this? The first thing is that it gets rid of copying and pasting. If you're asking ChatGPT to write some code, copying that from ChatGPT into RStudio, pasting it in, running it, and then when it doesn't work copying the error message, pasting it back into ChatGPT, and it does something — what you've done is give the LLM the fun part, which is writing code and thinking about code, while you do the boring, tedious part of copying and pasting code back and forth between systems. One thing we all need to be aware of as we think about AI impacting our jobs is: how do we make sure we keep the fun stuff for us, for the humans, and give the AI the stuff that's less interesting and less fun?

Also, the lesson we've learned from reproducible research, from [R Markdown](https://rmarkdown.rstudio.com), from [Quarto](https://quarto.org), is that when you can do everything in one system, you're no longer copying and pasting between things. That's just more reliable, more robust, better science in general.

But also, because the LLM can now run code, it can check things like: what packages do you have installed? What packages do you have loaded? That means it's more likely to write the type of code you want off the bat, because it knows the packages you're currently using and it knows what data you have loaded. No longer do you have to provide that additional context to the chatbot — it can just derive it from your environment. It knows you've got this data frame with these variables of these types. So now its chances of getting high-quality code on the first iteration are much higher.

LLMs can also read your plots — and I have an asterisk here. My colleague Simon put [this benchmark](https://simonpcouch.github.io/bluffbench/) together. It's basically some plots where we've flipped one of the axes. This is a plot of fuel economy, with the size of the engine on the x-axis and miles per gallon on the y-axis. As a human, if you look at this, you're going to think, hmm, that's pretty surprising — I would not expect fuel economy to increase as the size of the engine gets bigger. But what an LLM often does, because it's pretty lazy, is just look at the axis labels and say, well, okay, fuel economy decreases as engine size increases. So if you give this to a bunch of models, about 80% of the time they'll incorrectly interpret this plot. So while LLMs can read plots, I think we're just in the early days of understanding what problems they have interpreting them. Certainly one of those problems is being lazy and just relying on what they expect to see, rather than actually looking deeply — obviously a problem that we humans can fall prey to as well. But it's definitely something you need to be aware of when working with LLMs.

But most importantly — and I've said this several times already — it gives LLMs this feedback loop, where they can write some code, try it out, and see what happens. This is incredibly powerful. I think this is one of the things that took Claude Code from being an interesting novelty to something that every software engineer basically demands to use today. It's not that LLMs are necessarily always that smart: sometimes they show astonishing flashes of insight and intelligence, and other times they're just crushingly stupid. But when you give them a feedback loop, even when they're being dumb, they'll just grind their way through, doing one stupid thing after another, and eventually grind their way to an answer — in a very slow and painful way, but at least it's them doing it, not you as a human.

![Diagram: "The feedback loop is really powerful" — write code → run code → randomly make changes → back to write code](slides/slides.023.jpeg)

This feedback loop is really powerful, because it's the same feedback loop you start with when you start programming: you write some code, you run it, you get an error message you don't really read, and you just randomly make some changes. And even this not-very-good feedback loop eventually gets you to success.

![Diagram: "The feedback loop is really powerful" — write code → run code → read error message → back to write code](slides/slides.024.jpeg)

LLMs have an even more powerful feedback loop, because one of the things they're better at than humans is that they will actually read error messages. This is a surprisingly useful skill, because error messages aren't always informative, but they often are, and so reading one can lead the LLM to produce code that's more likely to be correct.

![Diagram: "The feedback loop is really powerful" — write code → run code → read documentation → back to write code](slides/slides.025.jpeg)

They can also read documentation, because in R and Python, reading documentation — or generating it — is just another function. So they have this ability to introspect: what can functions do? They can read examples and look up edge cases, which is super powerful.

![Diagram: "This is particularly useful for package development" — write code, write tests, run tests in a tight loop](slides/slides.026.jpeg)

This is particularly useful for package development or software engineering, because we have this notion of unit tests. Unit tests are kind of like the double-entry bookkeeping of software development: they allow you to say what you expect a function to return. And I think this is the biggest difference between software engineering and data science, and one reason AI is being adopted a little more slowly in data science. When you're a software engineer, you typically know what you expect to see — you have some vision in your head of what a function is going to do, what the code is going to reveal. But very often when you're doing data science, you're doing it precisely because you genuinely don't know the answer. That's why you're doing data science, why you're doing statistics: you're trying to answer a question that maybe no one has answered before. So in data science, we don't have this feedback — and I'll speculate shortly about what we might have instead. But this ability, even when the LLM is writing both the tests and the code, gives you that double-checking: the chance of both the code being wrong and the test being wrong in exactly the same way is much smaller than either of them being wrong independently. So this cycle of testing and running code is a really powerful engine to drive software development.

## Data science?

![Slide: "What is the feedback loop for data science?" with three large question marks](slides/slides.028.jpeg)

But that's different in data science. We don't have this — we don't know what the right answer is. So what is our feedback loop? I don't know. Is there one? Is it possible to automate? There are certainly many parts of our jobs that we'll be able to automate, hopefully the parts we like the least. But there's no way to write a unit test to say whether a plot is informative or whether this is the correct model. So fortunately for us in data science, I think there's still a big role for humans. That tends to mean that when you're doing data analysis assisted by an AI, the AI is going to have to check with you much more frequently than when it's doing software.

But there are a few experiments I've been doing, because I think there's a kind of meta-technique here. If LLMs are writing more and more of our code, how do we reassure ourselves that the code they're writing is correct? One way is by asking the model to express itself in a variety of different ways. If all of those ways line up and tell us what we're hoping to see, then we feel more trusting of the model than if we were just looking at a single output.

![Slide: "Experimenting with data dictionaries" — tables + fields, relationships, glossary; an elevators example](slides/slides.029.jpeg)

One way I've been exploring this idea is through [data dictionaries](https://github.com/hadley/data-dict.yaml). Data dictionaries have obviously existed for a very long time, but they seem particularly important today, because there's a lot of knowledge you have about a dataset that your AI agents do not. You need some way to convey it to those agents — to write it down in a semi-structured format, which we'll see shortly, so that they can use it. The funny, or possibly depressing, aspect of this is that it's always been true: writing down what you know about a dataset has always helped your human colleagues. But somehow it's way more compelling to do this for an AI agent than it is for your human colleagues.

So let's take a look at a data dictionary, which I have open in Positron here. This is a dataset about elevators in New York City that came to me from my colleague [Emil Hvitfeldt](https://emilhvitfeldt.com), and this is its data dictionary. So what is a data dictionary? Well, we've got a list of tables — this dataset just has one table, data about elevators. We've got some free text telling us about it: this is registered elevator devices. You might already be wondering, what's the difference between an elevator and an elevator device? We'll see some answers to that later. Where did this data come from? The [New York City Department of Buildings](https://www.nyc.gov/site/buildings/). How did we get it? A freedom of information request. When did we get it? September 2015 — so probably a little out of date now. What have we got? About 76,000 devices. And what are those devices? Elevators, escalators, dumbwaiters, and other vertical transportation devices. So we're getting some context for this data.

![Demo: the elevators data dictionary (`data-dict.yaml`) open in Positron, showing the table description, the parquet source, and the start of the column definitions](demo/01-data-dict-overview.jpg)

Where is this data? It lives in a [parquet](https://parquet.apache.org) file. If you don't know about parquet files, I highly recommend learning about them. If there's one word you remember from this webinar, it should be parquet, because parquet files are like CSV files but basically better in every possible way. They're much smaller and much faster to work with, and they encode information about the type of each variable and missing values in a way that's robust from session to session. You can easily share them with your colleagues no matter what programming language they're using.

So that's the data, and now we're going to describe each of the columns in this dataset. I'm not going to go through these exhaustively, but for each column we've got the name — this one is the DV device number — and what sort of type it is: it's a string. We've got any constraints we know about: this column is the primary key, a unique identifier for each elevator device. And again, we've got some free text and a few examples. Seeing examples is so useful, for humans and for AI agents. In this case, just with five examples, you'd probably look at this and say, it looks like there's some structure in this identifier — they all seem to have a number, followed by a letter, followed by another number. So maybe this is some kind of composite key that's actually made up of other things. That's something you'd probably want to dig into if you're doing more data science here.

![Demo: the `dv_device_number` column in the data dictionary — its string type, the `primary_key` constraint, a free-text description, and five example values](demo/02-column-device-number.jpg)

What else do we have? We've got the device status, which is an enum — meaning it comes from a fixed set of possible values: A, D, H, J, or W. It's required. It's a single-letter code for registration status. And so on and so forth for every column in this dataset. We can see what sort of data it is, we've got a place to jot down what we know about it, and we have some examples that help us see a typical value. So we've got lots of columns. In this case we've only got one dataset, but if you've got multiple datasets in a data dictionary, you also describe the relationships between them.

![Demo: the `device_status` column defined as an enum with values A, D, H, J, and W, each mapped to a meaning (active, dismantled, NYCHA, no jurisdiction, work in progress)](demo/03-status-enum.jpg)

We also have a glossary here. A glossary is super useful, because there's always going to be domain- or data-specific terminology that you want to describe to your colleagues and to the AI agent. A great one here is DOB, which you might automatically assume means date of birth; in this context, it means the New York City Department of Buildings. So it's really nice to have that domain-specific glossary at your fingertips too.

![Demo: the glossary section of the data dictionary, defining domain terms like BIN, BBL, and DOB — with DOB highlighted as "New York City Department of Buildings"](demo/04-glossary.jpg)

So this is the static data dictionary, but I think one of the big values of this data dictionary, to me, is the dynamic component. So I'm going to show you some git diffs.

Here I have a git diff where I consistently represented missing values, and I can see this in three ways. The first way is I can see what code the LLM wrote: it wrote something that loops over all of the columns and replaces any empty strings with missing values, and it also modifies the zip code column so that any entries with zero now get a missing value instead. So now we've nicely and correctly encoded our missing values, so they're no longer represented in inconsistent ways. We can also see this in the data dictionary, because it's removed the comment saying some values are zero indicating missing data. The great thing about having conventions and specific ways of representing missing values is that you no longer need to write that knowledge down — it's implicit in the data.

![Demo: a git diff for the commit "Consistently represent missing values" — `clean.R` gains a loop replacing empty strings with NA across character columns and zeroes in `zip_code` with NA](demo/05-diff-missing-values.jpg)

Here's another one. In this change, I parsed the dates. Before the change, you can see all the date columns were just listed as strings using YYYY-MM-DD format. After it, Claude has written code to transform these character columns into date columns, so now we've got proper dates. Now when we plot them or compute means or other summary statistics, we're going to get correct summaries rather than working with strings. And again, we can reassure ourselves that Claude has done the correct job, because we see both the change in the code and the change in the data dictionary.

![Demo: a git diff for the commit "Parse dates" — the `dv_lastper_insp_date` column in the data dictionary changes from `type: string` to `type: date`](demo/06-diff-parse-dates.jpg)

Now, the one thing that's missing here — the one disadvantage of parquet files compared to CSV files — is that there's currently no way to look at a diff of a parquet file. This feels really important to me, because when AI is writing code, you want to be able to see exactly what it did to your data. So this is something I'm hoping we can implement in the future: as well as the changes to the code and the changes to the data dictionary, you'll be able to scroll through and see exactly what changed in the data.

![Slide: "Yields a powerful data cleaning workflow" — a coding agent updates the R script, parquet file, and data dictionary in parallel (drop dummy data, parse dates, standardise missing values)](slides/slides.030.jpeg)

So I think this is a really interesting and powerful pattern: by representing what the LLM has done in a variety of ways, it's easier for us to reassure ourselves that it's done the correct thing than if we were just looking at a single representation. This is basically what I showed you. When you're doing data cleaning, you've now got this workflow where you ask it to parse the dates or fix the missing values, and you can see exactly what it's done across the representations — the R script, the parquet file, and the data dictionary.

![Screenshot: the ggsql.org website — "Query · Visualize · Understand"](slides/slides.031.jpeg)

Another tool we've been working on recently is [ggsql](https://ggsql.org). If you've heard of ggplot and you've heard of SQL, you can pretty easily imagine what ggsql is: it's just [ggplot2](https://ggplot2.tidyverse.org) syntax expressed as SQL. If you're familiar with R or Python, you're probably thinking, well, why would I want to do that? And that's a totally reasonable position. But there are a very large number of people who only know SQL and don't know R or Python, and those people haven't had a good visualization framework before.

![Code slide: "Some ggsql" — a penguins query with VISUALISE / DRAW / PLACE / SCALE / LABEL clauses](slides/slides.032.jpeg)

So now you can write SQL code that creates visualizations, the same way you can write ggplot2 code in R or [plotnine](https://plotnine.org) code in Python. This is powerful because you're helping people move away from a point-and-click GUI to text — and text is great, because an AI can write it for you, you can diff it to see what's changed, and other people can read and review it.

![ggsql output: a scatterplot, "Relationship between bill dimensions in 3 species of penguins"](slides/slides.033.jpeg)

And this is the type of plot that ggsql produces, which, unsurprisingly, looks pretty similar to what you might see from ggplot2.

![Slide: "How is this related to AI?" — SQL has a safer execution model; LLMs translate ggplot2 to ggsql well; the experiment took ~3 months instead of ~12](slides/slides.034.jpeg)

So there are two other aspects of why this has anything to do with AI. The first is that if you're asking your LLM to generate code to create plots, and you're doing that with R or Python, it has to be able to run R or Python code — and R or Python code can do anything. In many scenarios that's fine: if you're just exploring locally on your computer, you're not going to ask it to do anything crazy, and you're probably not going to deliberately prompt-engineer it into deleting all the files on your computer. But it certainly has that power at its fingertips. One of the advantages of ggsql is that it's just SQL, so an LLM can generate it and we can visualize it without having to run arbitrary code.

The other, less obvious thing is that this is a project we could have done any time in the last five or ten years, but we didn't, because it would have been a lot of work — probably a year's worth of work to get to the point where we could ask, do people actually care about it? Now, with AI, we can do this sort of experiment so much more quickly. We can produce a tool that other people who aren't familiar with R or Python can use, and we can do that in about three months instead of a year, and then get feedback and iterate. The response to ggsql has been great so far, and it's something we'll consider continuing to invest in.

Oh, and the only other point I didn't mention — the other cool thing — is that if you just ask an LLM to pretend that ggsql exists and write SQL code to create a ggplot2 visualization, it's not actually that far away from real ggsql. With ggsql, we give you a prompt you can use to get the AI to produce higher-quality plots off the bat. Ideally you want to give it the feedback loop so it can try: ggsql gives it an informative error message, and if it's not perfect on the first try, it can try again. But it does an amazingly good job with very little prompting, because we've deliberately designed ggsql to be this sort of mind-meld of ggplot2 syntax and SQL.

## Conclusion

![Illustration: a grid recap of the earlier robot illustrations](slides/slides.036.jpeg)

So, to sum up: I've given you this big-picture view. The genie's out of the bottle, and we can't stuff it back in. But it's not all bad news, because at least for me, working with AI can be tremendously empowering and fun at times. A lot of this just centers around changing what it means for me to be a software developer and a data scientist — introducing this new collaborator that's helping me write a lot of code.

But you absolutely get out what you put in. It's more important than ever to sweat the details, to go deep, to stay intellectually engaged. And I believe you can use that to produce the best work of your career.

![Illustration: "Quality vs Quantity" — the forking-path image above the whiteboard robots (quality) and the robot factory (quantity)](slides/slides.037.jpeg)

But it's really important to bear in mind that you have this choice between quality and quantity — and it's not an either-or. There are definitely times when you just need to quickly prototype something. One thing I use Claude for, where I just don't really care about the quality of the code, is whipping up a quick [Shiny](https://shiny.posit.co) app. It's basically free to create a Shiny app now; you can create one to answer one tiny question. I did this the other day in a data analysis: I was doing a clustering analysis and manually checking, well, how does it look with four clusters? How does it look with eight clusters? And I thought, I should just make a Shiny app. Claude can do that — give me a slider so I can drag it back and forth and look at the output. I don't really care about that Shiny app; the quality is unimportant. That's a great place where velocity, or quantity, is more important.

![Illustration: a robot singing into a microphone beside an amplifier](slides/slides.038.jpeg)

But for the stuff that you really care about, that's important to you and your professional development, you can go deep on quality. You can use AI to pick apart your ideas, to pick apart your code, and produce high-quality work. Because at the end of the day, AI is an amplifier. And I really urge you, to the best of your abilities, to use it to amplify the best parts of you, the most human parts of you — not the laziest part. Thank you.
