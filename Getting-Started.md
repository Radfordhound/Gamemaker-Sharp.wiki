#Getting Started
Hi, there! Thanks for your interest in the GM-Sharp project! :)

I'm assuming by this point you already know what GM-Sharp is (If not, look [here](https://github.com/Radfordhound/Gamemaker-Sharp/blob/master/README.md).), and that you're just trying to figure out what the heck you're supposed to do to be able to start porting your GML code over to C#. Which, of course, is why I wrote this guide. So, without any further ado, let's get started, shall we? :wink: 

##Prerequisites
I'm assuming you've already used PC's to some degree here. You don't need to be a master-mind by any means, but you **DO** need to know the basics of using your PC. Like, for example, what the "start menu" is. (Yeah, real basic stuff like that. :P)

You also need to have the following programs (Don't worry, they're all free. Except for Windows, of course. :P):
* **Windows XP or higher.** _(Not really a program as we all know. But, still. An important requirement. I haven't **TESTED** GM-Sharp on XP, so while it **SHOULD** work with it out-of-the-box... well, I can't guarantee anything. Also, no. I don't intend to support XP. It's long dated at this point and expecting me to make my fresh code work on an OS from 2001... well... I'm sorry, but that's just un-canny. I don't mean to be a jerk, but while this should work on Windows XP... please update your PC! Just do it. I know it costs money, but do it anyway! Please. For humanity's sake.)_
* **Visual Studio** (Or some other C# IDE. I recommend [Visual Studio 2013 Community Edition](http://go.microsoft.com/?linkid=9863608&clcid=0x409), as it's free and has pretty much all of the features of the professional edition. Although, be warned! It doesn't work on XP and it's a decent-sized download once the installer begins.)
* **MonoGame** (Grab the latest version [here](http://www.monogame.net/2015/03/16/monogame-3-3-2/).)
* **GM-Sharp** (Obviously. :P Grab the latest version [here](https://github.com/Radfordhound/Gamemaker-Sharp/archive/master.zip).)

And possibly something else if I'm forgetting it. :| (Yeah, way-to-go me! If this guide doesn't work for you, make an issue explaining your problem and I'll try and fix the guide. :wink:)

##Installing GM-Sharp
Oh, gosh. Here it finally comes! The actual guide! I'm getting scared...

Alright, so first off, install Visual Studio and MonoGame if you haven't already. Once you've got that all installed, extract the "master.zip" you downloaded from [here](https://github.com/Radfordhound/Gamemaker-Sharp/archive/master.zip) to a convenient place (Like in a folder called "GMSharp" within your Documents folder.), and open the folder with all those extracted files in Explorer. You should see something like this:

![](https://raw.githubusercontent.com/wiki/Radfordhound/Gamemaker-Sharp/pictures/gettingstarted1.png)

Next, open a new explorer window (Keeping the old one open.), and navigate to your Visual Studio directory within your Documents folder that should've been created when Visual Studio was installed. (It should be something like "C:\Users\ **Your User Name Goes Here** \Documents\Visual Studio 2013") Then go to "Templates", then "ProjectTemplates", and finally "Visual C#". There should be a folder called "MonoGame" (Or something similar.), proving that you're in the right place as well as the fact that you successfully installed MonoGame. It should look something like this:

![](https://raw.githubusercontent.com/wiki/Radfordhound/Gamemaker-Sharp/pictures/gettingstarted2.png)

If so, great! You're doin' good! Now put both explorer windows you opened side-by-side, like so:

![](https://raw.githubusercontent.com/wiki/Radfordhound/Gamemaker-Sharp/pictures/gettingstarted3.png)

In the one containing the GM-Sharp repository (The one on the right in the above image.) there should be a "Templates" folder. Go inside it. You should see a folder titled "GMSharp".

![](https://raw.githubusercontent.com/wiki/Radfordhound/Gamemaker-Sharp/pictures/gettingstarted4.png)

Basically, copy this folder (I assume you know how to do this.) to the folder open in the other explorer window (The one on the left side of the screen in the previous picture with the "MonoGame" folder.) so your "Visual C#" folder looks something like this:

![](https://raw.githubusercontent.com/wiki/Radfordhound/Gamemaker-Sharp/pictures/gettingstarted5.png)

Awesome! You've installed everything! Now you can move on to actually making a game! :)

##Making a new game project
Now, open Visual Studio and the create new project window. (File->New->Project... or Ctrl+Shift+N) Under "Templates->Other Languages->Visual C#->GMSharp" There should be a project labelled "GM-Sharp Windows Application". Click on it. Your screen should now look something like this:

![](https://raw.githubusercontent.com/wiki/Radfordhound/Gamemaker-Sharp/pictures/gettingstarted6.png)

If so, awesome. You did the previous steps correctly. Simply give your Project a name (Preferably one without spaces or weird characters, but sometimes they work OK, too.), and choose which folder it should go in. Un-check "Create directory for solution" if it isn't already un-checked (Unless you know what you're doing and want things to be "neater."), and press "OK".

If all goes well, Visual Studio should create your project with no errors or warnings. (If you see a little caution sign on the right, don't worry. We'll get to that in a sec. :wink:) Congratulations! You've just made a GM-Sharp game! :) ...But you're not done yet.

See, for some bizarre reason, Visual Studio doesn't copy over dll's I add to custom templates when creating a new project from that template (Don't worry if that didn't make sense. You don't need to understand any of that. :wink:), so I decided it'd be easier to just not include the dll with the template.

Instead, you need to copy it over manually. Now, I hate putting an extra step on someone, but trust me when I say this really isn't much of a step. It's actually extremely easy.

###Copying over the dll
Okay, so, as previously-mentioned, I chose not to include the main GM-Sharp dll with newly-made GM-Sharp projects as I was having some difficulty getting Visual Studio to do so. Because of that, your project'll have a "missing reference" and won't compile (Or "build" and "start" for those of you new to more professional programming.) correctly. You should see it if you expand the "References" node within the "Solution Explorer" on the right side of the screen. It'll look like a little caution sign underneath the "GMSharp" reference. Like this:

![](https://raw.githubusercontent.com/wiki/Radfordhound/Gamemaker-Sharp/pictures/gettingstarted7.png)

Obviously, we need to fix that. What may surprise you is that it's actually pretty straight forward!

So, first, close your solution in Visual Studio (But keep Visual Studio open!) by going to "File->Close Solution".

![](https://raw.githubusercontent.com/wiki/Radfordhound/Gamemaker-Sharp/pictures/gettingstarted8.png)

Then, open the folder you made your GMSharp game project in. It should look something like this:

![](https://raw.githubusercontent.com/wiki/Radfordhound/Gamemaker-Sharp/pictures/gettingstarted9.png)

In a new explorer window, go back to the folder you extracted GM-Sharp to in the "installation" step. Then go to "GMSharp", "Windows", "bin", and lastly, "Debug". You should see a file called "GMSharp.dll". Click on it to select it.

![](https://raw.githubusercontent.com/wiki/Radfordhound/Gamemaker-Sharp/pictures/gettingstarted10.png)

Now, copy that "GMSharp.dll" file to your game project's folder. It should look the same as before, but now with the extra dll file included.

![](https://raw.githubusercontent.com/wiki/Radfordhound/Gamemaker-Sharp/pictures/gettingstarted11.png)

If so, perfect. Now you just need to go back to Visual Studio, re-load the project (You can do this quickly by going to "File->Recent Projects and Solutions", and clicking on the top item in the list.), and look at the solution explorer again. Tada! That freaky caution sign should now be gone (If it isn't, don't worry. It happened to me, too. Try clicking on it! Sometimes Visual Studio just needs to "refresh", and clicking on the caution sign makes it do that. It usually just magically disappears after clicking on it.), and you're done! Free to create games in the wind like the master coder you are! :D

![](https://raw.githubusercontent.com/wiki/Radfordhound/Gamemaker-Sharp/pictures/gettingstarted12.png)


Before I end this, though, just one more thing. You may find after compiling your game (I'll tell you how to do that in a later tutorial.) and attempting to run it, you get this nasty error saying something about something going wrong during a step.

![](https://raw.githubusercontent.com/wiki/Radfordhound/Gamemaker-Sharp/pictures/gettingstarted13.png)

(Yeah, I see I used some improper grammar when writing the above error message. Whoops! I'll fix that shortly. :wink:)

Don't worry, this is totally normal. Basically, your game just doesn't know what to do as you haven't added any code yet. Think of it like trying to run a Game Maker game without a room. Game Maker won't let you do that, as it would cause errors. Here, though, you can, as there's no way (I know of, at least.) of making Visual Studio check for this before starting your game. And, well, look at what happens! :| Quite a show, huh?

Bottom line: If you get the above error when compiling and running your game, just ignore it. It'll go away on it's own once you add some working code. ;)

##Yay! I did it! ...What now?
Well, now you make some games, silly! How do you go about doing that? Well.. I'll get into that later. ;) This wiki isn't complete yet as you probably know, so when I add a section to it explaining how to make some basic games, I'll link it here. ;)

Thanks once more for your interest in this project! I hope it helps you more easily move into the world of C#! :)