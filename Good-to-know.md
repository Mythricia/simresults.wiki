# About simulators and their results

There are a few things that you should know about simulators and their results. Although optional reading, this will help you make the most of your simulations, and also help you avoid mis-interpreting the results like so many people often do! Or if you're just a geek and you enjoy, y'know, knowledge, then maybe it'll be interesting reading. If not, you can skip this and move on to the next page.


------


## Modern Simulators are **really accurate**, but not very realistic

This might seem obvious, but there are a lot of people who don't believe simulators like SimCraft or AskMrRobot etc are actually very realistic or "accurate", because they don't see the same results in-game as the simulators are suggesting. Which is a fair observation, but the conclusion is misguided.

Modern, well-developed simulators like SimCraft and AskMrRobot (which itself uses tech very similar to SimC behind the curtains), are really very accurate and mimic the game extremely closely. The problem however is that it's hard to replicate the *circumstances* of the real game. The simulators either mimic a completely static fight with no movement and no mechanics, or they create a very simplistic model of a fight (move for 5 seconds every 30 seconds, a new add spawns every 1 minute, etc). Even at the best of times, these are pretty bad approximations of real WoW gameplay.

On the other hand, they simulate things like spell travel time and obviously all the spell effects themselves, but also things like latency, human reaction time, and so on, is all taken into account. Even bugs and glitches in the game are usually replicated, and fixed when the in-game counterparts are. So when it comes to replicating the mechanics of the game, they are really very good indeed.

So what does all of this mean in the end? Well, it really just means that you have to understand what the circumstances were for the simulator when it produced your characters simulated DPS, or stat weights (stat weights are bad, [*read more here*][about-stat-weights]). If the simulator was just nuking the boss, using optimal ability priorities, optimal raid buffs, and optimal timing, it's not really surprising that it produced much higher DPS than you were able to do in-game while fighting a real boss doing real raid mechanics.<sup> [1](#sidenote) </sup>

What is less obvious to people however, is that it also affects things like stat weights / stat priorities, talent values, trinket values, and so on, and it can have a huge effect. Even on a single target fight, the question of whether you have to move at all or not, can flip the stat weights upside down for some specs. Which is unfortunate, if you have geared, enchanted, gemmed and specced for a certain stat, because the simulator told you so. Well, the simulator was not wrong, but *you* used the information wrongly!

It's important to always keep this in mind. Understand **WHY** you get the results that you are getting, from a simulator. Understand what aspect of the results you can make use of, and which aspects are maybe highly situational, and so on.

This is the major point of this guide - how to make practical use of the information you get out of simulators.

---------

#### Sidenote

> Simulations can provide a good benchmark for you to aspire to. Running a simulation of your character with no raid buffs against a target dummy, and then replicating that run in-game, can give you a good idea of how close to the theoretical DPS you can get. If you are off by more than 5 or 10%, it may be an indication that you have room for improvement as a player. It's not absolute proof! But it can be a good indication that there's something you might be missing.


[about-stat-weights]: https://github.com/Mythricia/simresults/wiki/Stat-Weights-are-BAD