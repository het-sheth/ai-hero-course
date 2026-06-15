# What Are Agent Skills | Day 2 Steering

> Source: AI Coding for Real Engineers (Cohort 004), Day 2 · Steering — "What Are Agent Skills".
> Immutable transcript/article capture. Do not rewrite.

## Summary

So we've been talking about AGENTS.md and progressive disclosure, and we've not been very kind to
AGENTS.md.

So wouldn't it be great if there was a built-in solution accepted by the community as the right way
to do progressive disclosure when you're steering agents?

## Agent Skills

And that solution is Agent Skills. It's an open format accepted across coding agents, including
Claude Code.

It is a simple open format for giving agents new capabilities and expertise.

Agent skills are folders of instructions, scripts, and resources that agents can discover. The key
word there is discover, because they are not forced to take this information in. They're not forced
to see it, but it is in a place that they can easily discover it.

## How Skills Work: Progressive Disclosure

Let's take our example from before to illustrate what we mean.

(Diagram 1)

Before, all of these React Router-style instructions were just forced on the agent. They were
present in its context window. Same for all of these front end ones and same for all of these
database ones. All of the instructions were right there.

But what if instead we refactored these into their own file and we gave a little bit of metadata to
the agent to say: use this skill when you need help with the React Router Framework, use this one
when you need help writing front-end code, use this one when you need help writing database or
Drizzle code.

And so all the agent would see by default would be the name of the skill and then the description
of the skill:

(diagram-3.png)

And then if it chose to, inside the session, it could basically call the React Router skill and
bam - all of the instructions would become available to it:

(diagram-4.png)

This is the idea behind skills: they allow you to progressively disclose instructions.

They also allow you to kind of build a user interface for your agent of all the information it
might need to know.

## Skills in Practice

Inside the repo, I've added a couple of example skills. These are skills that I genuinely found
were very useful while I was building out this application.

If we open up the Explorer, we can see them inside .claude, then skills here. And there are two
skills here: one for a better SQLite 3 rebuild, and the first one we're going to look at is
pnpm-not-found:

(Showing the position of skills in the explorer)

Notice how these skills, just like the CLAUDE.md, are inside the project folder. Just like
CLAUDE.md, you can have them inside the project like this, or you can have them scoped globally to
your user.

In my setup I've got some user scoped skills and some local skills. Of course, the ones that are
scoped to the project are much easier to share with your teammates as well. So that's worth
thinking about too.

If we click into SKILL.md here, we can see that it follows a certain pattern. It has a piece of
front matter at the top here, which has the name and the description.

```
---
name: pnpm-not-found
description: Fix pnpm command not found errors by enabling corepack. Use this when pnpm cannot be found, corepack errors appear or the package manager is missing.
---
```

It turns out that LLMs really don't know about corepack, and maybe you don't either! But if you
encounter errors like pnpm command not found, you can just run corepack enable and then everything
will wire itself together.

So this is a perfect thing to put in a skill because I don't want this in a global CLAUDE.md file
because the error really only happens very rarely. But when it does happen, it's really high
leverage for the LLM to know how to fix it.

## More Skill Examples

The other skill that I've got here is this better-sqlite-3-rebuild. The description reads:

Use when seeing errors about better-sqlite3 native module...

So it's a very clear description of when I wanted to invoke this skill. It's again, very similar to
the other pnpm skill that we had there. It's just trying to fix a relatively rare issue where if
it's a Node module version mismatch, then it should run npm or pnpm rebuild.

These are perfect use cases for skills because we're just steering the LLM in the right direction
to avoid a rare issue.

## Progressive Disclosure Within Skills

Now you may be thinking: if you look at this diagram, how possible is it to go even further in the
progressive disclosure?

Is it possible within the React Router skill to have other documents inside there that might speak
to specific weirdnesses with React Router? Could you potentially take the entire React Router
documentation and put it inside a skill?

Well, you absolutely could.

For instance, if you wanted to just create an extra little file inside better-sqlite-rebuild,
perhaps just take this and just imagine this is like a more complex script than you think, put it
inside script.sh, and then you can just have the script in there and reference it from this file.

The way you reference it is simply by using a markdown link here that's very, very easy for the LLM
to follow.

(Showing how to use a markdown link)

So this is a great way of hiding complexity within your skill. Your skill might want to bundle
scripts, it might even bundle images. You could bundle anything you can put on the file system
inside a skill, but you don't have to put it inside the proper SKILL.md file.

## Two Types of Skills

I want to note something interesting finally, which is I think of there as being two types of
skills.

| Skill Type    | Who Invokes? | Use Case |
| ------------- | ------------ | -------- |
| Agent-invoked | The LLM      | Skills that help the agent complete its task (e.g., validation rules, framework guidance) |
| User-invoked  | The human    | Skills that change agent behavior (e.g., write a PRD, run TDD, plan a refactor) |

Skills that you want the LLM to invoke, such as the ones that we've been looking at here, or skills
that you personally want to invoke.

You can invoke a skill in the same way that you invoke any command inside Claude. We can actually
use the skills command to list all the available skills.

```
/skills
```

You can see we've got some project skills here and I've got a bunch of user skills up here:

(Showing project and user skills)

And we can press escape to close this.

To invoke a skill, all we've got to do is just, let's say, use one of these skills here. So let's
say we just invoke the better-sqlite-rebuild skill:

(Invoking the better-sqlite-rebuild skill)

And I just pressed return here to invoke it.

## Agent-Invoked vs. User-Invoked

Now the difference between a user invoked skill or an LLM invoked skill is controlled by attributes
in the front matter.

If you don't want Claude to be able to run a skill, you can specify disable-model-invocation: true
in the front matter:

```
---
name: pnpm-not-found
description: Fix pnpm command not found errors by enabling corepack
disable-model-invocation: true
---
```

This means that the description won't be available to Claude Code. The skill will only appear in the
user's list of invocable skills.

If you wanted to do the opposite and make it so only the model could invoke it, then you can set
user-invocable: false:

```
---
name: better-sqlite-rebuild
description: Use when seeing errors about better-sqlite3 native module
user-invocable: false
---
```

This means that it won't appear on the list of commands and only the LLM will be able to invoke it.
Which actually kind of makes sense for this because we never really want to call it from within a
session.

## Summary

So that's what agent skills are. They are a mechanism for steering the LLM using progressive
disclosure.

And I think of there as being two groups: either user invoked skills or LLM invoked skills.

## Video Transcript

00:00 So we've been talking about agents.md and progressive disclosure, and we've been kind of
like, not very kind to agents.md. It is not great that agents.md just puts everything into the
global scope. That is no fun at all. So wouldn't it be great if there was a built-in solution
accepted by the community as the right way to do progressive disclosure when you're steering
agents. And that solution is Agent Skills.

00:22 This is an open format accepted across coding agents, including flawed code. Anthropic were
the ones that invented it, but they then gave it away. It is a simple open format for giving agents
new capabilities and expertise. Agent skills are folders of instructions, scripts, and resources
that agents can discover. The key word there is discover, because they are not forced to take this
information in.

00:43 They're not forced to see it, but it is in a place that they can easily discover it. Let's
take our example from before to illustrate what we mean. Before all of these React Router style
instructions were just forced on the agent like immediately. They were present in its context
window. Same for all of these front end ones and same for all of these database ones.

01:02 All of the instructions were right there. But what if instead we refactored these into their
own file and we gave a little bit of metadata to the agent to say, use this skill when you need
help with the React Router framework. Use this one when you need help writing front-end code. Use
this one when you need help writing database or drizzle code. And so all the agent would see by
default would be the name of the skill and then the description of the skill.

01:24 And then if it chose to, inside the session it could basically call the React router skill
and bam, all of the instructions would become available to it. This is the idea behind skills. They
allow you to progressively disclose instructions and they allow you to kind of build a user
interface for your agent of all the information it might need to know. So inside the repo, I've
added a couple of example skills. These are skills that I genuinely found were very useful while I
was building out this application.

01:50 If we open up the Explorer, we can see them inside .clawd, then skills here. And there are
two skills here, one for a better SQLite 3 rebuild, and the first one we're gonna look at is pnpm
not found. Notice how these skills, just like the claw.md, are inside the project folder. Just like
claw.md, you can have them inside the project like this, or you can have them scoped globally to
your user. In my setup, I've got some user-scoped skills and some local skills.

02:16 Of course, the ones that are scoped to the project are much easier to share with your
teammates as well, so that's worth thinking about too. If we click into skill.md here we can see
that it follows a certain pattern. It has a piece of front matter at the top here which has the name
and the description. Just like we mapped out earlier, by default, only these things are available
to the agent. So it cannot see the rest of this file inside here.

02:40 The description says, fix pnpm command not found errors by enabling core pack. Use this when
pnpm cannot be found, core pack errors appear, or the package manager is missing. It turns out that
LLMs really don't know about corepack, and maybe you don't know about corepack either, but if you
encounter errors like pnpm command not found, you can just literally run corepack enable and then
everything will wire itself together. So this is a perfect thing to put in a skill because I don't
want this in a global claude.md file because the error really only happens very rarely. But when it
does happen, it's really high leverage for the LLM to know how to fix it.

03:11 The other skill that I've got here is this better SQLite 3 rebuild. Used when seeing errors
about better SQLite native module, node module mismatch was compiled against a different Node.js
version. So it's a very clear description of when I wanted to invoke this skill. It's again very
similar to the other PNPM skill that we had there. It's just trying to fix a relatively rare issue
where if it's a node of module version mismatch then it should run NPM or PNPM rebuild.

03:35 These are perfect use cases for skills because we're just steering the LLM in the right
direction to avoid a rare issue. Now you may be thinking if you look at this diagram How possible
is it to go even further in the progressive disclosure? Is it possible within the React Router skill
to have other documents inside there that might speak to specific weirdnesses with React Router?
Could you potentially take the entire React Router documentation and put it inside a skill? Well,
you absolutely could.

04:03 For instance, if you wanted to just create an extra little file inside Better SQLite Rebuild,
perhaps just take this and just imagine this is like a more complex script than you think, put it
inside script.sh, and then you can just have the script in there and reference it from this file.
The way you reference it is simply by using a markdown link here that's very, very easy for the LLM
to follow. And so this is a great way of hiding complexity within your skill. Your skill might want
to bundle scripts, it might even, I don't know, bundle images. You could bundle anything you can put
on the file system inside a skill, but you don't have to put it inside the proper skill.md file.

04:41 So this is why skills are really so exciting, because the progressive disclosure inside them
means you can fit really high leverage, high power things in them and then bundle those up really
simply and share them with any coding agent and your team. And so skills as a steering mechanism
are really, really attractive. I want to note something interesting finally, which is I think of
there as being two types of skills. Skills that you want the LLM to invoke, such as the ones that
we've been looking at here, or skills that you personally want to invoke. You can invoke a skill in
the same way that you invoke any command inside Claude.

05:15 We can actually use the skills to command to list all the available skills. You can see we've
got some project skills here and I've got a bunch of user skills up here and we can press escape to
close this. To invoke a skill all we've got to do is just let's say use one of these skills here. So
let's say we just invoke the better SQLite rebuild skill and I just pressed return here to figure it
out. And it thinks, you know, it's a little bit weird kind of doing it in this conversation, but it
sort of figures out what's going on and it's going to run PNPM rebuild.

05:45 Hello, Edit Matt here. Before when I was teaching this, I was teaching something inaccurate,
but now I found a better version of it. Before what I was saying was to turn this into a user
invoked skill, you could actually just omit the name and description and turn it into this. It turns
out that agent skills, if you want to distribute them and use them in lots of places, then you do
actually need the name and description. So this is actually an invalid skill here.

06:07 Instead, if you don't want Claude to be able to run this skill, you can specify some extra
little front matter here. You can specify disable model invocation true. This means that the
description won't be available to Claude Code. If you wanted to do the opposite and make it so only
the model could invocate it, then you make it user invocable and you say false. This means that it
won't appear on the list of commands and only the LLM will be able to invoke it.

06:30 Which actually is kind of makes sense for this because we never really want to call it from
within a session. So it turns out the intuition I had about there being user invocable skills and
LLM invocable skills, then you know that is actually something that's supported by the spec. Very
cool. So That's what agent skills are. They are a mechanism for steering the LLM using progressive
disclosure.

06:50 And I think of there as being two groups, either user invoked skills or LLM invoked skills.
Nice work and I will see you in the next one.
