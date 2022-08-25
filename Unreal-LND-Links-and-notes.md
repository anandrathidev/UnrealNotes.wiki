

From Patrick Gilfillan
Some links:
Video: [The Unreal Engine Game Framework: From int main() to BeginPlay](https://www.youtube.com/watch?v=IaU2Hue-ApI)
he's got a couple of other videos on his channel you might want to check out as well e.g. [Unreal vs. Unity: Actors & Components, Inheritance & Composition](https://www.youtube.com/watch?v=iQ3c-lrHO7o)
Turns out you can control the tick order of actors: https://docs.unrealengine.com/4.26/en-US/ProgrammingAndScripting/ProgrammingWithCPP/UnrealArchitecture/Actors/Ticking/. That page talks about tick groups [which you can set](https://docs.unrealengine.com/4.27/en-US/BlueprintAPI/Utilities/SetTickGroup/) or [tick dependencies between actors](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Engine/GameFramework/AActor/AddTickPrerequisiteActor/)
[UE wiki](https://unrealcommunity.wiki/)
[Some misc notes, might be something useful](https://ikrima.dev/ue4guide/)
[GAS info](https://github.com/tranek/GASDocumentation)
One good way to ramp up I forgot to mention is to look at the sample projects. Play a bit to understand their features and then look through the code/blueprints to figure out how they do certain things. Sample projects for [UE4 ](https://docs.unrealengine.com/4.27/en-US/Resources/SampleGames/)and [UE5](https://docs.unrealengine.com/5.0/en-US/sample-game-projects-for-unreal-engine/)

This one looks kind of interesting https://www.udemy.com/course/unreal-engine-5-cpp-multiplayer-shooter/
Had a look at youtube but tbh I'm not sure what to recommend in particular, I think just search for UE5 beginner tutorial or something like that and pick the recommended ones

Vulkan tutorial that https://vulkan-tutorial.com/