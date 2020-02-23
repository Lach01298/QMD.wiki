# Intro 
The ore leacher is an advanced ore processor where you put various ores in with some fluids and you get multiple items out.
Here are some examples of recipes:
![2020-02-23_12 27 17](https://user-images.githubusercontent.com/8176057/75102055-0e399200-5639-11ea-9fa1-1c47f34eb215.png)

In each case nitric, hydrochloric and sulfuric acid is use to extract 2.5 (on average) of the ores dust with the possibility of various trace dusts such as nickel, cobalt, thorium and niobium.

#Craft Tweaker Integration
Uses the same system as nuclearcraft. Variables in [] are optional
commands are:
* 'mods.qmd.ore_leacher.addRecipe( input item, input fluid 1, input fluid 2, input fluid 3, output item 1, output item 2, output item 3, [time multiplier], [power Multiplier], [radiation])'
* 'mods.qmd.ore_leacher.removeAllRecipes()'
* mods.qmd.ore_leacher.removeWithOutput(output item 1, output item 2, output item 3)
* 'mods.qmd.ore_leacher.removeWithInput(input item, input fluid 1, input fluid 2, input fluid 3)'