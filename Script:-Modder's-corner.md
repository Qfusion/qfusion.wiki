Welcome to the modder's corner! Here you can learn about creating game-types and other modifications with fusion.
This page is mostly based on the [Warsow wiki](http://www.warsow.net/wiki/Gametype%20Scripting) and the [Warsow modifications forum](http://www.warsow.net/forum/6). _A lot of details are still lacking though!_

***
qfusion is modifiable using AngelScript. Angelscript is a scripting language with strong similarities to C++. A good code writing editor is [Geany](http://www.geany.org/), but you can also [setup CodeBlocks to write AngelScript](http://www.warsow.net/forum/thread/10710/1).

The complete manual about the scripting language can be found [here](http://www.angelcode.com/angelscript/sdk/docs/manual/doc_script.html). More specific details are linked below:

* [Global declarations](http://www.angelcode.com/angelscript/sdk/docs/manual/doc_global.html)
* [Statements](http://www.angelcode.com/angelscript/sdk/docs/manual/doc_script_statements.html)
* [Expressions](http://www.angelcode.com/angelscript/sdk/docs/manual/doc_expressions.html)
* [Data types](http://www.angelcode.com/angelscript/sdk/docs/manual/doc_datatypes.html)
* [Reserved keywords and tokens](http://www.angelcode.com/angelscript/sdk/docs/manual/doc_reserved_keywords.html)
* [Operator precedence](http://www.angelcode.com/angelscript/sdk/docs/manual/doc_operator_precedence.html)

For a full list of qfusion scriptable gametype features refer to the AngelScript C registration file in the source code. Note that this is only for advanced users though ;)
***
However here are some simple beginners tutorials:
* [[Assign different movement features to different players|Script:-Different-movement]]
* [[Assign different models to different players|Script:-different-model-per-player]]
* [[Creating new map entities|Script:-new-map-entities]]
* [[How to structure and package a mod|Mod-structure-tutorial]]

***
Other more or less unsorted scripting details mirrored from the Warsow wiki can be found [[here|Script:-Other-things]].

***
Various details gathered from the coding forums:
* Adding new weapons: the weapon damages, reloads, projectile speeds etc are set in gs_weapondefs. The behavior of the weapons (i.e., rl fires a linear projectile that explodes when it touches a surface) is set in g_weapons.
* Some (partially outdated) details on adding [new GLSL shaders](http://www.warsow.net/forum/thread/15232/1)
