# Learning-Journal

## Log 1
As of writing this. I've currently got a very basic character controller working. It currently has basic movement alongside a jump.
I need to implement the ground checks to ensure you cannot jump in the air.

The main struggles writing the script for the player character were primarily due to me wanting to find a tutorial that kept the initial monobehavior structure.
This is primarily for two main reasons.

1. Its a simple structure to work with and much easier to understand.
2. I would like to avoid bloating the character script especially when adding extra functionality or adding compatability with other components.

I also need to figure out how to disable the capsule's ability to rotate as it currently begins shifting and falling onto its side at the moment.

Edit: Rotation can be frozen within Rigid body's constraints.

## Log 2
I've been going through a lot of struggles as of late with player movement. I've encountered one primary issue as of late.

Low gravity. This is primarily caused by the code I've been using for the player's horizontal movement. Which led to the vertical speed and therefore effected gravity.

## Log 3

I decided to completely rewrite the player script. Instead of using the VLE's implementation, used another video's.
This completely eliminated the low gravity. This also allowed for a far simpler implementation of jumping.

I've got to implement ground detection for the player.

After that I will be finished with the player character alongside the first component.

## Log 4
I've had no real issues with my 2nd component. UI elements are generally very easy to work with and create scripts for.
(Like creating point system, alongside a timer.)

I do have an issue with my 3rd component. I was able to easily produce simple interactable objects, such as pickups and enemies that delete the player or delete themselves based on tags.
However I want to create a more complex interaction system, that enables the player at close range, press a key such as 'E' to do an interaction. However it is rather complex.

Either I'll have to focus on it later, or maybe make it my 4th component? And pivot my 3rd component to basic interactive objects such as platforms, enemies and pickups.

## log 5
I've finished my 4 components, however I decided to come back and polish the components before producing the final prototype. Issue I've faced again and again is a random unsolvable issue where unity's physics engine will always end not working at all, and it requires completely fresh project to be undone. Its quite the hassle to always try and fix.

## log 6
It seems like I'll have to create a new repository for component 1 considering I cannot properly fix it without completely remaking the project and github will not allow for massive scale changes even with the git ignore.
At the very least I've finally finished and finalised my the player script.

## Log 7

Having difficulties with my moving platform component. The current solution used for changing its momentum is rather clumsy. Using an arbitrary X value for it to end up changing directions instead of using points to properly move them.
My idea of a solution is to use my component 4 enemy pathfinding code as a blueprint and solution for the pathing solution.

I made an attempt using said idea. It did not work for whatever reason. The platform will simply aim for the first waypoint and not update. The code used for enemy routing was not fundamentally tied to other functions of enemy behavior. In spite of this the error persisted.

Even when I copied the script 1 to 1 from the enemy profile, the function did not work.
