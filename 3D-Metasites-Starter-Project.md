This project is a good starting point for your experiences that are to be published to 80 Level 3D Metasites. It is built in Unreal Engine 5.1 and comes bundled with the following goodies:
1. 2 types of player pawns: Walking pawn and flying pawn
2. Basic HUD with pointer and controls menu
3. Screen-pointer click-based interactables
4. Demo level

Demo GIF:

![demo](https://github.com/80lv/3D-Metasites-Starter-Project/blob/docs/Images/starterproject.gif)

# Try It Yourself
You can play through the demo level on the [80 Level cloud](https://80.lv/cgs/3d-metasites-starter-project).

# Setup
> [!NOTE]
> To keep your metasites best-supported with our cloud, this template is only targeted at the latest version of Unreal Engine. To verify the currently-supported version, check in either of these places:
> 1. The branch name on the main page. For example, if it says "`version/5.4`", then 5.4 is the current version. OR
> 2. `EngineAssociation` field in the `StarterProject80lv.uproject` file.

Go to the "Code" button dropdown, and clone or download it.

## Clean slate
Open the project. You can now start creating your experience. Import assets, make new levels, add/modify the blueprints to craft your intended experience.

## Existing project
In case you already have a completed project, it's super easy to integrate your experience with this project:
1. Open the project in **Unreal Engine 5.3**.
2. Head over to **Content > Levels** and right-click on **MainLevel.** Select **Asset Actions > Migrate...**

<img src="https://github.com/80lv/3D-Metasites-Starter-Project/blob/docs/Images/starter-1-migrate.png" width="800">

3. Make sure everything under the Game folder is selected, and nothing under the Engine folder. Click OK.

<img src="https://github.com/80lv/3D-Metasites-Starter-Project/blob/docs/Images/starter-2-migrate2.png" width="800">

4. Browse to your experience and select the **Content** folder. Bear in mind, the migrate tool will replicate this project's folder structure in your project, which means folders with the same name will get merged. So, if your project already has a folder named **Blueprints**, this project's **Blueprints** assets will also get added to it. This is usually okay.
5. You are now ready to use the starter project in your experience!

# Get Started
1. Head over to **Project Settings.**

<img src="https://github.com/80lv/3D-Metasites-Starter-Project/blob/docs/Images/starter-3-project-settings.png" width="600">

2. Under **Maps & Modes**, set the **Default GameMode** as **GM_StarterProject**. You'll see that a bunch of details below get auto-filled, especially the **Default Pawn Class** and **Player Controller Class** which are our custom classes (blueprints).

<img src="https://github.com/80lv/3D-Metasites-Starter-Project/blob/docs/Images/starter-4-mapsnmodes.png" width="800">

3. Open your level and make sure it has a **PlayerStart** component. Hit play. You should be able to walk around the level now, and check controls on the bottom-left of the screen.

> [!NOTE]
> The default pawn (player) is a "walking" pawn. If you're looking for a "floating" pawn that isn't affected by gravity, switch the Default Pawn Class to BP_FloatingPawn.

# Breakdown

The template consists of 4 key ingredients:

1. 2 types of players (**BP_WalkingPawn** and **BP_FloatingPawn**) and a common player controller (BP_PawnController)
2. 3 types of input mappings (**IM_WalkingPawn**, **IM_FloatingPawn**, **IM_SettingHotkeys**)
3. 1 HUD widget (**W_HUD**)
4. 1 interactable (**BP_InteracatableSample**)

Let's take a brief look at each of these. It'll be helpful if you open them in Unreal while going through the following sections.

# 1. Players

> [!NOTE]
> Input handling in the player controller and all players is housed under the Input Graph. Other functionality is spread across the Event Graph and functions.
>
> <img src="https://github.com/80lv/3D-Metasites-Starter-Project/blob/docs/Images/starter-5-eventgraph.png" width="300">

## BP_PawnController

This controller contains functionality that is common across all types of players.

1. Setup the HUD widget.
2. Process common inputs like walking, sprinting, looking, interacting as well as admin controls like setting graphics. (Check **AddPawnInputContext** function and **InputGraph**.)
3. Setup the current pawn and its walk speed.
4. Fire a line trace every second from the center of the screen to detect interactables.

It also contains some utility functions like switching the player pawn type at runtime and getting the current active pawn.

You don't need to worry about most of the variables, except:

1. **SpeedBase**: Walk speed for both the pawns. Change this to your requirement.
2. **SpeedSprint**: Sprint speed for both the pawns.
3. **InputCategoriesOrdered**: The order in which the input controls will be sorted in the guide menu. Rearrange these to your requirement, or add new categories here if you've added them in the input mappings (see below).

As we'll see below, both pawns implement the interface **I_PlayerPawn**, which exposes a few handy events for each pawn to assign functionality to. The controller can then call these events directly without worrying which kind of pawn is currently active.

## BP_FloatingPawn

This is the simplest kind of pawn with minimal extra functionality.

In the **Event Graph**, we implement the **SetupPlayer** event to add the input context **IM_FloatingPawn** to *enable* inputs like walking, sprinting, looking, interacting, although their *processing* is left to BP_PawnController. We also implement **SetMoveSpeed** to pass on the movement speed to the appropriate *Movement Component*. You can see the functionality for all interface events under **Interfaces** section.

<img src="https://github.com/80lv/3D-Metasites-Starter-Project/blob/docs/Images/starter-6-pawninterface.png" width="300">

Also, there's a SpringArm component (with a Camera) that adds a small smoothing lag to the movement. If you don't want it, you can turn it off.

<img src="https://github.com/80lv/3D-Metasites-Starter-Project/blob/docs/Images/starter-7-springarm.png" width="800">

## BP_WalkingPawn

The **Event Graph** is similar to BP_FloatingPawn, and there's the *SpringArm* component with the smoothing lag.
But this pawn also has some extra functionality.

Two view modes are available for this pawn, a third-person view (default) and a first-person view. They are controlled by the boolean **IsFirstPerson?** which, among other places, is used in the **Construction Script** to setup the default view. You can also modify the following variables to set the camera location and behaviour: **SpringArmLengthFirstPerson**, **SpringArmLengthThirdPerson**, **CameraOffsetFirstPerson** and **CameraOffsetThirdPerson**. Try changing the values to see their effect.

In the **Input Graph**, we process the jump input, which is specific only to this pawn. We also process another input to toggle between first-person and third-person view.

> [!NOTE]
> If you only need the first-person view always:
> 1. Set **IsFirstPerson?** to true.
> 2. Clear out the _Skeletal Mesh Asset_ and _Anim Class_ values from the _Mesh_ component.
> 3. As a bonus, you can completely remove the folder **Content/Characters**.
> 4. You can also remove _IA_ToggleFirstPerson_'s entry from _IM_WalkingPawn_ under _Content > Input_ and remove its handling from **BP_WalkingPawn's Input Graph.**

# 2. Input

All the input config is housed under the folder **Input**. According to the new [Enhanced Input system](https://docs.unrealengine.com/5.0/en-US/enhanced-input-in-unreal-engine/) introduced from Unreal 5.0, we have split the config in Input Actions and Input Mappings. There are 3 input mappings: 1 for each player and 1 for admin controls, which contain input actions corresponding to everything a player can do.

Each entry in an input mapping corresponds to an input action and the *Player Mappable Key Settings* are set to the experimental one for it to show up in the guide menu. In addition, it's also given a human-readable *Display Name* and a *Display Category*.

<img src="https://github.com/80lv/3D-Metasites-Starter-Project/blob/docs/Images/starter-8-input.png" width="800">

This category should match one of the categories stored in the variable **InputCategoriesOrdered** in **BP_PawnController**. If you're adding a new category (for a new or old input action), add it to the variable too.

> [!IMPORTANT]
> This template does not support player remapping of keys. Even though we use *Player Mappable Key Settings*, it is only for display purposes. If you need player remapping, you'll need to add the functionality yourself.

# 3. HUD

The HUD widget **W_HUD** contains:

1. **PointerImage**: A simple image at the center of the screen to act as the pointer. You can change it or remove it entirely.
2. **CanvasGuide**: A toggle-able menu that is dynamically populated by the currently enabled input keys.
3. **CanvasGuidePrompt**: A prompt to show the guide when it's hidden.

> [!NOTE]
> All visuals can be customized here, including those of the input keys via the widget **W_Control**.

Since it's intended as a HUD, this widget only deals with *displaying* stuff and has no gameplay functionality. The most important function here is **SetupKeysDisplay** which populates the input keys in the guide menu.

# 4. Interactables

All interactable actors need to implement the interface **I_Interactable**, which contains some basic functions regarding interaction. Because of this, the player controller **BP_PawnController** can call these functions without worrying about the exact type of the interactable.

As an example, check out **BP_InteractableSample** which are the floating, rotating buttons for doors. It implements the interface events in **Event Graph**, and also contains an *event dispatcher* **OnInteract**. It enables you to add an external "response" to the interaction trigger. This is what allows the doors to be opened with these buttons are clicked on.

<img src="https://github.com/80lv/3D-Metasites-Starter-Project/blob/docs/Images/starter-9-interactable.png" width="800">

To make new interactables for your project, all you need to do is create an actor blueprint and add the I_Interactable interface to it. (OnInteract event dispatcher is optional.)

> [!NOTE]
> If your experience does not have any interactables, it's recommended to hide the "Interact" button guide from the controls guide widget so that players aren't misled by it. To do that, simply remove _IA_Interact_'s entry from your pawn's input mapping file. (For example, if you're using the floating pawn, its input mapping file is _Content > Input > IM_FloatingPawn_.) The guide widget will update automatically.
> 
> Additionally, you can also delete the **PointerImage** from **W_HUD** if you want.