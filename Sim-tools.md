# Simulators and tools of the trade

There are quite a lot of tools available nowadays, but generally speaking here's what you might have heard of or used already:


* [Raidbots][raidbots]
* [AskMrRobot (AMR)][mrrobot]
* [SimulationCraft (SimC)][simc]
* Spreadsheets / Website tools for specific specs ([see bottom of this page][spreadsheets])

The interesting thing here is that these are all essentially the same thing, just wrapped with a different interface.


## Raidbots
In a literal sense, in the case of *Raidbots*, it's just a nice way to run SimC simulations without having to know how SimC works, and it lets you run interesting comparisons between talents, gear, gear sets, and so on, with just a few clicks. But it literally runs SimC in the background. Very nice, as we'll get into later.

Raidbots as a tool is very much an impulsive "I need some information that is only relevant **right now**" type of tool, and doesn't really help you in the long term. But it's very useful in the short term, as we'll get to later in this guide!


## AskMrRobot (AMR)
AskMrRobot is a similar story, although it runs a very customized simulator, but it is non the less basically equivalent to SimC in terms of simulating WoW characters. After all there's really only one way to do it; do it accurately or do it wrong... And with both of these projects (AMR & SimC) being huge projects worked on by skilled developers, chances are both are going to do it as accurately as they can. And in fact they exchange information between each other frequently!

AMR is notable for being much more than just a simulator - it's a character *planner* - it's a great tool to use throughout a raid tier or through a whole expansion, because it gives you so much information about how to spend resources, bonus rolls, what gear to go for at different points in time, and so on.


## SimulationCraft (SimC)
SimulationCraft, or SimC, is really a bare-bones tool. For someone who isn't technically minded or has never used it before, it's not necessarily hard to use, but it's very easy to get *weird or wrong results*, and even easier to make the wrong conclusions based on it. It can also be pretty demanding to run, as a full stat weight simulation can take hours to run even on a powerful desktop machine.

> This is one of the big reasons Raidbots etc are popular, because they run the simulations on their server, hence you don't have to leave your PC working up a storm while you wait for the results...

SimC has a **lot** of options, many of which are hidden behind config files or command line arguments. While SimC has a user interface, it's also a command-line tool, which is how it's being used by other tools such as Raidbots.

Since SimC is a program that you download and run on your own, it's also important to keep it up to date. If you don't update it, it's not going to give you up-to-date results, which makes sense. So, always check if it's up to date, before you do anything with it!



## Spreadsheets and other similar tools
There are a *lot* of different neat tools out there to help with character development. Complex spreadsheets, website such as ShadowCraft and FemaleDwarf (Hunter tool), other tools such as Rawr and so on, were good tools in their time. But they are **not** simulators. They are not the same thing.

A spreadsheet or similar formulaic tool, as the name suggests, is really just a complex formula that tries to calculate a result based on a bunch of input values. With the same input, the result will be the same, every time. That might seem nice, but in reality, things don't work that way. And this ends up being *really important* when talking about synergies and situational awareness of how a spec is played. The only way to take all these things into account, is to actually simulate it. Hence, SimulationCraft was born.

There was a great article written on this ["Formulation vs Simulation" over on the SimC GitHub Wiki][formvssim], and if you care to dive deeper into the difference and why Simulation has become much more relevant over the years, feel free to read the post there!


[raidbots]: https://www.raidbots.com
[mrrobot]: https://www.askmrrobot.com
[simc]: http://www.simulationcraft.org
[spreadsheets]: #spreadsheets-and-other-similar-tools
[formvssim]: https://github.com/simulationcraft/simc/wiki/FormulationVsSimulation