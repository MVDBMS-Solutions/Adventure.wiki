# Welcome to the MVBASIC Adventure game wiki!

## Q&A
1. **Q:** Does this work with _my_ MVDBMS? 
   **A:** Check [here](https://github.com/MVDBMS-Solutions/Adventure/wiki/Verified-MVDBMS-Platforms)
1. **Q:** Is all code for Pick / MVDBMS BASIC this bad?  
   **A:** Um, arguably no. The BASIC code here was originally written in 1985 to directly mimic the original Fortran. So it's kinda "old on top of ugly" and not updated in any way. That's part of what this repo is about - Modernizing the code without losing any functionality. Fun challenge, eh?
1. **Q:** What's all that junk in ADVENT.MASTER?  
   **A:** That's internal data used by the program. This is how the original game saved its data, and nothing has been change for this MVBASIC version. So while you may occasionally see legible text in there, just assume this is all binary data for game-only usage.
1. **Q:** What can/can't we use for saved game names?  
   **A:** Since the save-name is used as the key in ADVENT.MASTER,SAVED.ADVENTURES, it's advisable not to use characters that are invalid for item Ids. Specifically, don't use a space. Will there ever be an enhancement to validate or modify those IDs? I dunno, you tell me.

## Game Info
You can find a lot of info about this game with the following references.

**WARNING!** There's not much point in playing this game if you aren't suffering. Back when this game was first created we didn't have the Internet to search for answers. We had to learn the game by playing it. That's why it's fun. Try just playing it. Let it challenge you. Let it keep you awake at night. Experiment!

1. [Short Video](https://www.worldvideogamehalloffame.org/games/colossal-cave-adventure) about the game origins (no spoilers).
1. About the game at [Wikipedia](https://en.wikipedia.org/wiki/Colossal_Cave_Adventure) ("probably" no spoilers)
1. [Walkthrough](http://www.sierrahelp.com/Walkthroughs/AdventureWalkthrough.html) (will definitely spoil it for you)
1. https://rickadams.org/adventure/ : Links to forum, history, the actual cave, and other resources.
1. [Open Adventure](https://gitlab.com/esr/open-adventure) : A FOSS port of the final version by the original authors from around 1995. [Information](http://www.catb.org/~esr/open-adventure/history.html) about this version and notes by Don Woods (author!). And [more](https://opensource.com/article/17/6/revisit-colossal-cave-adventure-open-adventure).
1. [Maps and other resources](http://www.spitenet.com/cave/) by Mari J Michaelis : Mostly spoilers but helpful info too. Visit at your own risk of spoilage. See also the reference to playing Adventure by SMS ... which we actually could do with this repo too.
1. [Play on Android](https://play.google.com/store/apps/details?id=com.ecsoftwareconsulting.adventure430) It would be more fun if this MVBASIC version were ported to mobile ... anyone? Go for it!

1. For more, Google for "[colossal cave adventure walkthrough](https://www.google.com/search?q=colossal+cave+adventure+walkthrough)"

## No-Spoilers map
Thanks to Mari J Michaelis : http://www.spitenet.com/cave  
(Currently hot-linking, will fix that if/on approval for reproduction (pending)).


![](http://www.spitenet.com/cave/images/AdventureMap-noClues.jpg)