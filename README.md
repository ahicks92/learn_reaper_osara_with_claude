# Learning Reaper and OSARA with Claude: An Experiment

## The Really Quick Version

Pick a folder. Either use git or GitHub to get this repo in that folder. Open Claude Code in that folder. Ask about
Reaper.

This uses submodules. Clone with --recursive if you do this via the CLI.

You will need OSARA and SWS. CLAUDE.md files also assume NVDA.

I have tested this with Opus 4.6. It is also probably well below your expertise if you already know Reaper well. See
below.

An example of what you can get out of it is [here](./reaper_audio_editing_tutorial.md).

## Overview

As many people know, I'm working on an MMO for the blind. As part of that, I need to learn Reaper. The general approach
to that if one is blind is to be told to check the action list, and to use Google to find a bunch of various disjointed
resources that cover some tiny portion. For that reason, I have not previously learned Reaper, and in fact I was
expecting to spend days getting as far as making basic loops.

I found myself thinking, though. If I can get [Factorio Access](https://github.com/factorio-access/FactorioAccess/) to
be self-maintaining and it can code large Rust codebases too, maybe I can get Claude to teach Reaper.

To my surprise, the answer turns out to be "yes". I didn't expect this to work, but now that it has, I have had a few
people ask me to share, so here it is. This took me from knowing nothing about Reaper to making basic loops in an hour
or so.

The big trick here is three things:

- I know what I want out of the DAW, just not how to get it.
- Claude knows about DAWs in general.
- If you know how to ask nicely, you can get Claude to grab literally all the information it can find on a topic and turn
  it into organized Markdown.

So I sent Claude on an odyssey and it went forth and gathered a bunch of stuff. Honestly, I don't have a full list in one
place. The Reaper Accessibility wiki, for one. It also has a copy of OSARA's code to look at, and extracted default
config files from a Reaper install. Basically, this folder takes Claude from "I generally know about DAWs" to Reaper
specifics. The way Reaper works is that, for example, marking time regions is simple, but you have to search the actions
list with literally thousands of actions to find it to learn it the first time.

What this can't do is be 100% accurate. It does get things wrong. It does leave out steps or misunderstand screen
reader things. Don't expect this to be perfect or as good as your music composer friend. But it turns out that having
75% of the info on what you're trying to do is 90% of the battle, at least in my experience. Filling in the hole by
searching for exactly the thing Claude mentioned or figuring out one action in the chain of actions you need is much
simpler.

The first thing we did is I asked Claude for a tutorial on some basic tasks: making loops, time and pitch stretching,
etc. That is [here](./reaper_audio_editing_tutorial.md). Again, it is not 100% accurate, but it's enough to get a handle
on it.

I'm slowly pushing the envelope here as I continue to learn Reaper, so this will be maintained for a little while. I'm
not looking for pull requests or contributions at this time. As the heading at the top said, this was a crazy experiment
style thing that turned out to work, not my next project. But you may also find it useful.
