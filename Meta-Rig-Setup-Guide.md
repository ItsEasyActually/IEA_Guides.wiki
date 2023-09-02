# Quick Guide for Meta Rig Development

This will be written using the new addon as a basis as it makes the process a bit easier, plus it's the intended future of modding. This also uses the Retargetting Addon, found [here](https://github.com/Mwni/blender-animation-retargeting)

## Step 1 - Initial Setup
Import the object you want to use. You can import as Armature or not, either way you'll need to convert it to an armature before you can start animating if starting from an Adventure or Basic model. I also recommend running the `Correct Armature Visuals` utility before making any changes. I like to keep all of the checkboxes ticked as it makes sorting much simpler.

![Knuckles from SA1 with a corrected armature](images/meta/image01.png)

If you decided to run `Correct Armature Visuals`, the only thing left to do is make it so only the `No Effect` group is displayed. This name is not correct when referring to Basic/SA1 models as they work from a hierarchy and are not directly attached to the mesh data. If you pop over to the Armature's `Data` tab, you can set the selected layer to the second one. This will only display the bones that are typically used for animations.

![Data Tab with a single Selected Layer](images/meta/image02.png)

![Knuckles' Armature with just the one Layer Selected](images/meta/image03.png)

## Step 2 - Building the Meta Rig
To get started on making a Meta Rig, I recommend making a new `Collection` to store all of the Meta Rig data, including any custom shapes you may decide to use.

If you know, generally, how to build a rig, you can just glance over this and reference it as needed for some "best practices" on building a meta rig for these models. If you're following along in full, hopefully this will cover the process well enough for a newcomer.

### Starting Point
One of the best ways to start is by starting your root node for the meta rig at the feet of the model you'll be working with. _Generally speaking_, this will work well in-game, but there may be some situations where you may have to make some positional corrections afterwards. Either way, having a node here makes general positioning much easier.

![Placement of the Root Node for the Meta Rig](images/meta/image04.png)

From here, it's just a matter of adding bones in the spots you want to have control over. Normally this is the body, head, arms, and legs. You may also want a tail controller, which will be included on this Meta Rig, and you may also want a Head and Eye Controller setup. That one is a bit more complex to setup, so it will have a dedicated section at the end of this guide. 

### Meta Rig Building
The easiest way to build out the meta rig is to simply add bones where each joint is on the base rig so everything aligns properly. First step to making this a little bit easier is to set the snapping mode to vertex. You can either turn snapping to always be on or you can simply hold the `Ctrl` key when moving any items.

![Vertex Snapping setup for Bones](images/meta/image05.png)

#### Body and Head
As these two tend to be some of the easier bones, and where the rest of the bones will attach to, we'll be starting here. With the Meta Rig in `Edit Mode`, you can add bones by just pressing `Shift + A` and new bones will be placed wherever the 3D cursor is. Once you've added the bone, go ahead and make sure it's in place properly. It's good practice to make the bottom (head) of the bone aligns with the bone it will be modifying while the top (tail) of the bone connects to where you may have a child bone begin. In this case, you'll want the top to match where the base rig's head node is.

![Meta Rig Body Bone aligned properly](images/meta/image06.png)

Additionally, when you've added a new bone, be sure to update the name of the bone and adjust its relations appropriately when necessary. In the case of the body, best practice is to name it Body and parent it to the main Root we made previously.

![Bone Info with the updated Name](images/meta/image08.png)

Now on to the head. This one can be aligned directly straight up or connected to where the eye controls on the base rig are. Best way to add this bone (and other pre-connected bones) is by `Extruding` from the Tail of the parent bone. The below image shows the head bone to connected to the base rig eye controls. It also has the axis display turned on. You can turn these on in the `Data` tab's Viewport Display settings. These will be important in a moment, so I do recommend turning them on.

![Meta Rig Head Bone added and aligned](images/meta/image09.png)

Now there's one set of bones to add still for the body before we move on to the limbs. **The connectors!** These just act as a means to connect everything to the body and are not necessary. I find them helpful visually. It also helps with ensuring you have good points to build the limbs from without needing to manually parent new nodes.

![Meta Rig with all Connector Bones added at the Body](images/meta/image10.png)

And finally, the optional tail controller. This one you'll want to extrude out from the Head of the Body node. When you go to rename it, make sure you correct the parent of the Tail Connector bone to be the Body and not the Root bone. Then just extrude a bone out for the Tail directly so you have full control. You can also just add a bone to where the Tail will be if you are skipping creating the connectors.

![Meta Rig Tail Connection](images/meta/image11.png)

#### Making Limbs
I'm going to walk through the process for creating an arm and a leg. Overall, the process will be the same on both, just minor differences here and there. These concepts should be viable for a lot of types of limbs (or similar) of rig setups. In short, this one is just a matter of creating extrusions from the connectors tail between each limb control on the base rig. Below you'll see an assembled arm down to the fingers. This also required having the other layer on the base rig visible to align the bones properly for the hand, fingers, and thumb. That is a simple matter of selecting the correct layer on the base rig again. Meshes for the fingers and thumb are visible in the below image to help visualize how the arm is constructed.

![Assembled Meta Rig for the Left Arm](images/meta/image12.png)

Some minor adjustments have been made while adding the other side's arm if you notice some difference between the above image and the following image. You'll also be able to see how kind of messy these base poses are for characters in these games.

![Meta Rig with both arms added](images/meta/image13.png)

The same as above applies to the legs and feet of course. You may start to some issues with the axis on the legs however, and this is where we will want to perform some basic roll corrections as needed. 

![Meta Rig Leg Bone with bad Roll](images/meta/image14.png)

You'll see above how the bone is aligned at a roughly 45 degree angle. This is due to the bone's `Roll` being incorrect. This is not generally good rig building practice, and it will cause issues with our IK system later. You'll want to adjust the `Roll` using either `Ctrl + R` with the bone selected OR you can directly edit the value in the Bone's transform properties in the `Bone` tab. Either way, you'll want to realign it so the X is facing forward and the X is pointing to the left as shown below.

![Meta Rig Leg Bone with Corrected Roll](images/meta/image15.png)

Once the leg roll is fixed, you're set to go ahead and add the remaining parts just like we did with the arms. Same deal applies with extending the toe bone out to your liking to match how the mesh is sized. Once you've completed that and repeated the process on the other side, you should have the basic setup for the meta rig complete!

![A completed Meta Rig](images/meta/image16.png)

## Step 3 - Setting up the IK Controllers
Now it's time to setup all of the controllers for the meta rig. From this point on, you can hide the base rig if it makes it easier for you. Mine will be hidden during this section. The IK setup will allow for a more fluid way of animating, and the meta rig we just built should be completely viable for working with an IK system.

### IK Arm Controllers
First thing's first, we need to add the controls at the wrist which will be used to move the arm. The simplest way to do this is to click on the connection point between the third arm joint and the hand, and then extrude a new bone to the left/right (depending on the side you're working on). Once created, you'll need to remove its parent info and reparent it to the root bone (if you have one). This is so it will not inherit any info from the Body.

![Adding a Wrist Control Bone to the Meta Rig](images/meta/image17.png)

![Meta Rig Wrist Control Bone Info](images/meta/image18.png)

Now we need to add the Elbow Controller which is used for orientating which direction the arm is facing. The best way I've found for adding these is to click on the middle bone, set the 3D cursor to this point, and then simply add a new bone. To move the 3D cursor to the selected bone, select the bone, press `Shift + S`, and select `Cursor to Selected`. 

![Cursor in the Center of the Middle Arm bone with the Elbow Control moved](images/meta/image19.png)

Once you add the new bone, you just need to move it wherever it will best work. This can often be trial and error. This controller is intended to control the "point" of the elbow, so my best advice is to just play around with the positioning until you get something that works well. This will become more apparent in a moment, so for now just move it either behind or to the right of the rig. And don't forget to update its parent to the Root like we did with the wrist controller!

![End of Arm Chain with IK Constraint Added](images/meta/image20.png)

For the one in the image, I moved it to the right by 1.5 and behind the rig by 1 as a starting point. Now we can build the IK system. Swap to Pose Mode and select the "wrist" or last bone in the arm chain. Once selected, switch to the `Bone Constraints` tab and add an Inverse Kinematics Constraint. It will look like this once you have it setup.

![Arm Bone with IK Constraint Chain](images/meta/image21.png)

Now it's just a matter of setting up the specific parts. Your `Target` will be the Wrist Control we made prior, and the `Pole Target` will be the Elbow Control we just made. Before setting those, I recommend updating the `Chain Length` first. For these rigs, the chain length will be 2 or 3 depending on how many bones make up the limb.

![A full setup Arm IK Constraint](images/meta/image22.png)

The chain length will update the orange dash line which will show which bone is the end of the chain. Now setup your Target and the Pole Target. Once set, the IK bone will yellow and it will likely rotate in an odd manner, as shown below. This is a simple fix by playing with the `Pole Angle` within the constraint. In this case, -50~ puts it about where it was in the default, and -90 aligns it a little more closely where the angle matches more to point directly at the Elbow Control. This will often times vary rig to rig, so just play with the value until you get something that looks and feels good. Now if you grab the Wrist Control and move it, the entire arm will move and rotate based on the position of the `Pole Target`. 

![gif/video of the IK working](images/meta/image23.gif)

Now just repeat this for the other arm, and we can move on to setting up the legs.

### IK Leg Controllers
When building the leg controllers, it works identically to the arms. You setup a control for the ankle and one for the knee of the leg. Since how to set it up was covered above, I'll be simplifying this to only show the main differences. When creating the ankle control, you'll typically want to have them oriented behind instead of to the left or right of the leg.

![Meta Rig Ankle Controls](images/meta/image24.png)

The knees work similarly in their difference, however they are usually in front instead of behind. As shown below.

![Meta Rig Knee Controls](images/meta/image25.png)

And just like the arms, you'll grab the last leg joint in the chain to add the IK Constraint to, setup the chain length, and then set your `Target` and `Pole Target` bones accordingly. 

#### One Thing To Note
This does come with some issues when the rig is statically posed like ours currently is. You will need to make a minor edit to the "knee" joint in the leg so it will point in the proper direction once the IK is added. It's just a very small change made in edit mode, as seen below.

![Before small edit](images/meta/image26.png)

![After small edit](images/meta/image27.png)

**This minor edit is required so the chain has an orientation to follow. It will not impact anything with getting this rig attached to the base rig**

Once you have completed the above edits (if they weren't like this already), you can proceed with the IK setup as described before. In this example, the `Pole Angle` ended up being set to 180. As previously stated, it's just a matter of playing around with it until you find something that works and feels correct. Once complete though, you now have a very basic IK rig!

![Simple Pose with all IK Constraints Setup](images/meta/image28.png)

## Step 3.5 - Setting up the Layers and Custom Shapes
**This step is optional, but it is generally helpful for most workflows.**

### Layers and Groups
Now that the basic IK rig is setup, it's time to setup the layers and the custom shapes if you wish to have them. Switch back to Edit Mode with the Armature, and select the bones you typically won't be animating. Below is a selection of the typical ones you won't be animating.

![Meta Rig with Non-Animated Bones Selected](images/meta/image29.png)

Once you have these selected, press `M` and you can move them to a new bone layer. This will allow you to hide them whenever necessary. You can also go into `Pose Mode` and assign them to a group so you can easily select them when necessary. With those bones now moved to a new layer, you can just have the main ones used for animation displayed like so.

![Meta Rig with only the Animated Bones Visible](images/meta/image30.png)

One thing I like to do now is add them to groups to separate between location and rotation intended bones. You can create groups however best works for you. This is my super basic setup that helps in organizing and streamlining my animation workflow.

![Meta Rig with Bone Grouping](images/meta/image31.png)

Red bones will only have Rotation keyframes, green bones will only have Location keyframes, and the yellow node can have both Location and Rotation keyframes.

### Custom Bone Shapes
Custom Bone shapes all come down to personal preference and if you even want them. Personally, I find them helpful to use for control points and they make selections. The most commonly used shapes are just using Empty Objects. Just create an empty sphere inside of the Collection for your Meta Rig (or wherever you wish). Once created, in `Pose Mode`, head to the `Bone` tab and open the Viewport Display options. Here you can select any shapes in the scene to use. You can also set the position, rotation, and scale of the Custom Shape without having to modify the object itself. The below image shows a setup making use of empty circles, spheres, and cubes for the specific parts of the rig.

![Meta Rig with Custom Shapes and Groups](images/meta/image32.png)

## Step 4 - Retarget Setup
With your Meta Rig all built, now it's time to setup the Retarget info. This part is a bit annoying, and it may vary dramatically between different characters or general model setups.

First, make sure you have the addon enabled. It'll appear in the same toolbar where the SAIO Addon appears under the name `Retarget`. Go back into `Object` Mode and change your selection to the base rig. In the Retarget tool menu, the `Target` should have the same name as your base rig. If it does, set the source to your meta rig. In this case of Knuckles, it looks like this:

![Retarget Tool with the Base Rig as the Target](images/meta/image33.png)

From here, you'll need to create a `Bone Mapping`. It's relatively straight forward. The main thing to remember is that you're targetting between the comparable bones between both rigs. Below is a complete bone mapping for Knuckles and the meta rig I created.

![Retarget Tool Bone Mapping](images/meta/image34.png)

Next is setting up the `Rest Alignment`. Once this button is pressed, you'll be placed into `Pose Mode` on the base rig. All you need to do is slightly modify any part of the base rig. It can be just a slight change to the head rotation or some slight alignment of the fingers or thumbs. Due to the way the `Rest Alignment` works, it generally needs some slight changes to correctly create the alignment. In the example, simply rotating Knuckles' tail node -0.01 degrees is all it needed to make sure the alignment is set. You can, on rare occassions, get it to align without any changes to the base rig. Feel free to always try that before making changes as well.

Once you press Setup and have an alignment set, your base rig will now be properly bound to the meta rig for animation. 

![Knuckles Binded to the Meta Rig](images/meta/image35.png)

![Knuckles in a Pose Binded to the Meta Rig](images/meta/image36.png)

## Step 5 - Bake Animations
Once you have an animation created on your meta rig and are ready to apply it to your base rig, head back to the `Retarget` tool with the base rig selected in object mode. 

![image of the bake section](images/meta/image37.png)

Here, you'll just need to press the `Bake into Action` button. If you don't have an animation set in the action editor, it will throw an error. If you do have a proper action set on the Meta rig, then it'll bake keyframes for every frame of animation from the meta rig (if you leave the frame step to 1). If you click on the Disable Drivers toggle, it will turn off the drivers binding your Base Rig to the Meta Rig. If everything baked correctly, your model should remain in the same pose and animation you created.

You will need to go through and perform cleanup on the baked animation as it will bake keyframe data onto every node whether it's connected to the meta rig or not. Easiest thing to do is select all of the bones that don't need to be animated (Can do the same thing we did to the meta rig to make those their own layer or group if you want), and then select all of their keyframes in the baked action and delete them. 

The last step to perform is to make sure, once the action is cleaned up, you press the `Push Down` button next to the Base Rig's action. This will make sure the animation is able to be exported via the SAIO addon. 

## Step 6 - Head and Eye Tracker
If you want to make an eye tracker, the good part is the first step is partially done for you. The base rig has a built in set of bones that were likely used originally by their animation team for IK/FK/Tracking setups while animating. This let's us setup the initial tracking, and then we can go further with the system to prevent the eyes from clipping and to make it so we have control from the Meta rig instead of needing to use the base rig.

![Base Rig (Unused) bones for animating the Head and Eyes](images/meta/image38.png)

In the above screenshot, you can see the remaining head and eye controls in the base rig. We won't be using these for the actual controls, but we will be using their positions to setup the controls on the meta rig. This guide will cover adding these controls to the head and to the eyes. Depending on how you want to animate your model, you may choose to only add eye tracking, head tracking, or neither.

### Meta Rig Setup
We'll start with the relatively simple part, adding the Controllers to the Meta Rig. Thankfully if working from an SA1 rig, you have the bone points ready to go. If you're working with a custom rig (or a rig that doesn't have these), the same concepts apply, you just have to set the positions of the controller bones yourself.

As explained back when making the meta rig, the best practice here is using the base rig's positions and adding new bones on the meta rig from there. Below is an image of the meta rig in edit mode with the head and eye controls added in their proper locations, with the base rig also visible.

![Metal Controls added where the Base Rig Bones are](images/meta/image39.png)

Depending on how you may want to animate these, parenting the head controller (center bone) to the body and parenting the eye controls to the head controller are usually the ideal. It should look something like this in edit mode.

![Meta Rig with the Head and Eye Controllers added](images/meta/image40.png)

## Head Constraints
First we'll start with the head constraint as it's the most straight forward part of this system. Going back to the base rig in Pose Mode, select the same node we matched to the head for the meta rig, in the case of Knuckles, it's node 011. Once selected, head over to the `Bone Constraints` tab and add a new `Damped Track` constraint. From here, you'll set the `Target` to your meta rig and set the `Bone` to the head controller we just added to the meta rig. It's likely the head's rotation will now seem incorrect, however that is fixed by modifying the `Track Axis`. In the case of Knuckles in this example, the X axis is the one that tracks properly. It may take some playing with it to find the correct one in your specific situation.

![Damped Track Settings for the Head](images/meta/image41.png)

Now we can add in limitations on the rotation so the head will never exceed specific values. Head on back to the `Bone Constraints` tab and add a `Limit Rotation` constraint. From here, any values of your choice can be used. For this example, I will be using the ones from the game's own head and eye tracker. If you want to do the same for your own project, these can be found if you follow any character's "DirectAhead" functions. Otherwise, as previously stated, any values you deem as usable are fine for this part. Using the game values for Knuckles, this is how the limit rotation ends up looking.

![Limit Rotation Settings for the Head](images/meta/image42.png)

### Eye Constraints
The same concepts are used for the eyes. For Knuckles, the nodes we will be using are 014 (Right Eye) and 018 (Left Eye). The process is identical here, the only difference is which bones you target. Below is how the setup is for both eyes.

![Constraints for the Right Eye](images/meta/image43.png)

![Constraints for the Left Eye](images/meta/image44.png)

Once those have been setup, you should be able to target the head around however you wish now. 

![Head and Eye Tracker Showcase](images/meta/image45.gif)

**NOTE:** This does impact the head node on the meta rig as it will now only act as a minor swivel. If you ever want to use that node for animation over the tracker, all you have to do is untick the eye on the constraints on the base rig to hide them.

## Final Notes
You can use basically any IK/FK workflow setup with this system. This just goes through a very barebones (and possibly not great) setup for working around the limitations within Sonic Adventure. 

Some things you can look into further are controls for animating hands and feet. There's many systems out there where you can keep the foot rotation "flat," and just as many for having sliders that control the hands.

