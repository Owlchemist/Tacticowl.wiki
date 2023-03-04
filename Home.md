WIP...

# Delegate code snippets
Below is an example of how to use fast delegates to access the Tacticowl extensions. You could use this as a template and swap out the bits to access any of the other extension methods you need access to.

```csharp
using Verse;
using HarmonyLib;

[StaticConstructorOnStartup]
static class TacticowlHooks
{
	public delegate bool GetOffHand(Pawn pawn, out ThingWithComps thing);
	public static GetOffHand getOffHand;
	public static bool tacticowlActive;

	static TacticowlHooks()
	{
		var method = AccessTools.TypeByName("Tacticowl.DualWieldExtensions")?.GetMethod("GetOffHander");
		if (method != null)
		{
			getOffHand = HarmonyLib.AccessTools.MethodDelegate<GetOffHand>(method);
			tacticowlActive = true;
		}		
	}
}
```

Example of use:

```csharp
if (TacticowlHooks.tacticowlActive && TacticowlHooks.getOffHand(pawn, out ThingWithComps offhand))
{
	//Code here
}
```