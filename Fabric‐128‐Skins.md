# OUTDATED, WILL UPDATE EVENTUALLY

So on multiple servers I've been in on Forge versions I have seen people with 128x128 skins also called HD skins. However I don't really see this used over on Fabric, and it's something that's been stopping me from using fabric, so this is now a page to help set that up! For this pages example I am using a 128 Classic Skin

# Step One - Download Customizable Player Models
First your gonna wanna go [Download](https://modrinth.com/plugin/custom-player-models/versions?l=fabric) the mod and load with it. Pretty simple

# Step Two - Download a 128 Base for Classic or Slim
Now depending on what mode your skin is will change which version you will need to [Download](https://drive.google.com/drive/folders/1MJPkDLFecp3p2w1vr5bKscSHfYjYMbmZ?usp=sharing), so be sure your downloading the right one. How you can tell is if your skins arms are 6 or 8 pixels wide. If they're 6 then it's slim, and if they're 8 then it's classic.

# Step Three - Load the CPM model in Blockbench
First off if you do not have the CPM plugin, please click File in the upper left hand corner and click Plugins.
![](https://i.imgur.com/L0vcFYh.png)

Now your going to go to the Available Tab, and type in CPM and it will be the first result
![](https://i.imgur.com/y1Pzr9z.png)

Click install, and wait for it to install (Shouldn't be too long). Now that it is installed, click file again, and you will find a new option labeled "Open Customizable Player Models project." Your going to want to click it, and load in the .cpmproject file you downloaded earlier
![](https://i.imgur.com/gxupjIP.png)

# Step Four - Add your skin
This is easy but has a lot of sub-steps, and will assume you already have your 128x128 skin ready. Over on the left side, click the two squares with a plus symbol titled "Import Texture," and import your skin. Now you should have two textures in the Textures tab, "Base 128 Texture (your model)" and your skin
![](https://i.imgur.com/fzCScJ1.png)

Now over on the right side you will see six folders titled "head", "body", "left_arm", "right_arm", "left_leg", and "right_leg". Your going to want to select all 6 folders, and then go over to your imported skin and right click to open a new menu.

![](https://i.imgur.com/hngq4EQ.png)

Your now going to click "Apply to Elements" and now your skin is on the model! And just to make sure nothing goes wrong, make sure to delete the Base Texture the model came with.

![](https://i.imgur.com/AoVMCAq.png)

Step Five - Save and Load up
Now that your skin is loaded, make sure everything is working right, and when your ready click File in the top left corner again. Now go down to Export, and at the bottom you will find "Export Customizable Player Models Project"
![](https://i.imgur.com/D1ITFDP.png)

Now you will have opened your file editor, from here is now personal preference on where you want the model to be stored, but make sure to keep it's location in mind. For me personally, I make a folder in the instant titled "cpm models" and save it there. But where you save it is up to you. And make sure to properly name it so you know what model it is!

![](https://i.imgur.com/PRXdVV0.png)

![](https://i.imgur.com/nwnw8FS.png)

Now that you have it saved and know where it is, load up your Minecraft with the mod installed. Assuming your playing on a server, load into the server and make sure the server has the mod installed as well. Once there, go to the game menu, click options, then Skin Customization. And in the top left you will find a new button titled "Open Skin Editor" click it.

![](https://i.imgur.com/kXGlIRv.png)

![](https://i.imgur.com/TOCLrG8.png)

![](https://i.imgur.com/w5V12Ya.png)

If it's your first time opening this menu you may get a prompt for some settings for the menu. Make sure to set them right, and then move on to the next step. Now click File in the upper left corner and click Load

![](https://i.imgur.com/0yOu9Mw.png)

Now you will have opened an in-game file director box. Depending on where you saved your model may make this step difficult. By default the mod will open that instances folder, so if you changed it elsewhere you will need to search more for it. Once you found it, click it, and in the bottom right corner of that box click Ok.

![](https://i.imgur.com/FTKXQ2f.png)

Now you have the model loaded up, but you can't just leave this menu yet. Click File, then go down to "Test Ingame" and click it. A title will appear now, click Ok, and now you may click File then Exit.

![](https://i.imgur.com/rAmiyaP.png)

Depending on what your normal Minecraft skin was, when you look at yourself you may see something odd.

![](https://i.imgur.com/Jcivf1H.png)

If you don't see this, then your fine! But if you do see it, it's also fine and a simple fix! This issue is caused by the Mod 3d Skin Layers, and can be solved a number of ways.

## Method 1 - Mod Reset
This method is super easy, go back to your game menu, and click the Mods button. Now you will likely see 3d Skin Layers at the top, hover over it, and click the three dials that appear.

![](https://i.imgur.com/ogu7AIE.png)

Now just click Reset in the bottom right, and it will be fixed!

![](https://i.imgur.com/WAteLIw.png)

## Method 2 - Hide Layers
This is an easier way, just go back to the Skin Customization menu, and disable these options (Cape off is my preference, it doesn't mess with your gameplay)

![](https://i.imgur.com/pG8Um6u.png)

## Method 3 - Just leave it
You can also just let it be, this is because the third layer only appears to you. Other people don't see it, and instead see your 128 skin. 


And now your 128 skin is on Fabric versions :D