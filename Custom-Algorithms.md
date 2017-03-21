You can create your personal algorithm in a very simple way.
It starts with:

    algorithms {
        "yourAlgorithm" {
Here is the mathematical expression that will modify the pokémon's experience. You can use these values:<br>
#PLAYER, #POKEMON_EXP, #VANILLA_EXP and #VANILLA_EXP_LEVEL. (you can suggest others in the [forum thread](https://forums.spongepowered.org/t/pixelmon-pokexpmultiplier-v1-0-2-set-a-custom-experience-multiplier-per-groups-users/17105))<br>
You can even use a #VALUE that would change from player to player.<br><br>
Now, let's create an algorithm that multiplies the experience for the #VALUE of the player, but then it removes 300

            algorithm="#VALUE * #POKEMON_EXP - 300"
            
            messages {
This is will be sent when a player executes /pokexp info. You can use:<br>
#PLAYER, #VALUE, #VANILLA_EXP and #VANILLA_EXP_LEVEL.

                info="&3#PLAYER's experience will be multiplied by #VALUE but will be subtracted 300"
This is will be sent when a player earns experience from a battle. You can use:<br>
#POKEMON, #PLAYER, #VALUE, #OLD_EXP, #NEW_EXP, #VANILLA_EXP and #VANILLA_EXP_LEVEL.

                message="&8#POKEMON&3 gained #NEW_EXP"
            }
        }
    }


Full code:

    algorithms {
        "yourAlgorithm" {
            algorithm="#VALUE * #POKEMON_EXP - 300"
            
            messages {
                info="&3#PLAYER's experience will be multiplied by #VALUE but will be subtracted 300"
                message="&8#POKEMON&3 gained #NEW_EXP"
            }
        }
    }