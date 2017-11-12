You can create your personal algorithm in a very simple way.
<br><br>It starts with your algorithm's name

        "yourAlgorithm" {
Then there is the mathematical expression which will modify the pokémon's experience. You can use these values:
<br>#PLAYER, #POKEMON_EXP (along with the [placeholders](https://github.com/happyzleaf/PokexpMultiplier/wiki/Placeholders)). (You can even suggest others as [pull requests](https://github.com/happyzleaf/PokexpMultiplier/pulls)).<br>
You can even use a #VALUE that would change from player to player.
<br><br>Now, let's create an algorithm that multiplies the experience for the #VALUE of the player, but then it removes 300

            algorithm="#VALUE * #POKEMON_EXP - 300"
Here is the default value which will be used if none is found in the user/group 's meta (`pokexp_value`).
You can delete it if your algorithm isn't using it.

            "default_value"=3.7
            messages {
This is will be sent when a player executes /pokexp info.
<br>If none is specified here, it will use the default one. You can use:
<br>#PLAYER, #VALUE and all the [placeholders](https://github.com/happyzleaf/PokexpMultiplier/wiki/Placeholders) you want.

                info="&3#PLAYER's experience will be multiplied by #VALUE but will be subtracted 300"
This is will be sent when a player earns experience from a battle. You can use:<br>
#POKEMON, #PLAYER, #VALUE, #OLD_EXP, #NEW_EXP and the [placeholders](https://github.com/happyzleaf/PokexpMultiplier/wiki/Placeholders).

                message="&8#POKEMON&3 gained #NEW_EXP"
            }
        }


Full code:

    algorithms {
        [...] Other algorithms
        "yourAlgorithm" {
            algorithm="#VALUE * #POKEMON_EXP - 300"
            "default_value"=3.7
            messages {
                info="&3#PLAYER's experience will be multiplied by #VALUE but will be subtracted 300"
                message="&8#POKEMON&3 gained #NEW_EXP"
            }
        }
    }