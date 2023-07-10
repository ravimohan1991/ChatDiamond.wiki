The purpose of the page is to demonstrate the way of adding Emotes in Chat Diamond. You need not be an IIT CS graduate (with no backs) to understand and practically apply the knowledge. However, commits speak thousand words, my phrase which hasn't caught on, you may want to see [0bee2742](https://github.com/ravimohan1991/ChatDiamond/commit/0bee2742e4a3df38f00ef9d711d3be6c3ac80673).

Suppose that you want to add the wave animation. First you need a sequence of .pcx or .bmp pictures generating the desired animation, like so

![WAVE1](https://github.com/ravimohan1991/ChatDiamond/assets/2173654/2732e628-fc00-40c6-9814-a736cc6c4a11)
![WAVE2](https://github.com/ravimohan1991/ChatDiamond/assets/2173654/c4848240-0377-497b-90de-73cae547b48b)
![WAVE3](https://github.com/ravimohan1991/ChatDiamond/assets/2173654/3711034b-accf-487d-9c22-20ba2ae0c2b3)
![WAVE4](https://github.com/ravimohan1991/ChatDiamond/assets/2173654/e208df67-90f6-4c52-a0cb-94e74716b819)

I am supplying packaged .pcx files [Wave_Images.zip](https://github.com/ravimohan1991/ChatDiamond/files/11700673/Wave_Images.zip). You, then, need to extract them to ```ChatDiamond/Textures``` directory. You may want to note down the specifications of the image files. Next, we want to import the images to our ChatDiamond package. We do that by adding the following lines in ```CDUTChatTextTextureAnimEmoteArea.uc```

```
 // Wave Emote
 #exec Texture Import File=Textures\WAVE1.pcx Name=ANEWave0    Mips=off
 #exec Texture Import File=Textures\WAVE2.pcx Name=ANEWave1    Mips=off
 #exec Texture Import File=Textures\WAVE3.pcx Name=ANEWave2    Mips=off
 #exec Texture Import File=Textures\WAVE4.pcx Name=ANEWave3    Mips=off
```
Here ```ANEWave0``` is the name that we will be using to refer the image ```Wave1.pcx```, within the package. Note that number of imports depends on the number of .pcx files you have for a complete sequence of the animation.

We need to tell Chat Diamond about the textures we imported, about the animation rate we want to play, and the size of the images to be displayed. All this is done using the data structure [```AnEmote```](https://github.com/ravimohan1991/ChatDiamond/blob/0bee2742e4a3df38f00ef9d711d3be6c3ac80673/Classes/CDUTChatTextTextureAnimEmoteArea.uc#L192). So we declare a global variable ```AnimWaveEmote```, like so
```
 var AnEmote AnimBarfEmote;
 var AnEmote AnimWaveEmote;
```
and start filling up with the information like so, in function [```Created()```](https://github.com/ravimohan1991/ChatDiamond/blob/0bee2742e4a3df38f00ef9d711d3be6c3ac80673/Classes/CDUTChatTextTextureAnimEmoteArea.uc#L336)
```
 AnimWaveEmote.CurrentAnimFrame = 0;                      // keeps track of the current frame being displayed
 AnimWaveEmote.TextSymbol = "/a";                         // the chat message symbol equivalent for the emote, this apppears in Emo window's emoji frame                          
 AnimWaveEmote.Atlas[0] = texture'ANEWAVE0';              // imported textures
 AnimWaveEmote.Atlas[1] = texture'ANEWAVE1';
 AnimWaveEmote.Atlas[2] = texture'ANEWAVE2';
 AnimWaveEmote.Atlas[3] = texture'ANEWAVE3';
 AnimWaveEmote.TexChatSizeFraction = 0.80;               // the size of images
 AnimWaveEmote.StatusBarText = "Wave!";                  // the text to display on status bar when mouse hovers on the miniframe in Emo window
```
For a smooth configurable, size interpolation add the following code in [```Resized()```](https://github.com/ravimohan1991/ChatDiamond/blob/aaf7699555d9069d104019f423f45531505fcf43/Classes/CDChatWindowChat.uc#L763) and [```ConfigurationUpdated()```](https://github.com/ravimohan1991/ChatDiamond/blob/aaf7699555d9069d104019f423f45531505fcf43/Classes/CDChatWindowChat.uc#L774) routines of ```CDChatWindowChat```
```
TheTextArea.AnimWaveEmote.TexChatSizeFraction = 0.08 * FrameWindow.EmoSize;
``` 
Finally we tell ChatDiamond the emote's text equivalent text sequence like so
```
RecognizableEmoTextSymbols[27] = ":y";
RecognizableEmoTextSymbols[28] = ":4";
RecognizableEmoTextSymbols[29] = ":3";
RecognizableEmoTextSymbols[30] = "/b";
RecognizableEmoTextSymbols[31] = "/p";
RecognizableEmoTextSymbols[32] = "/a";
```
Note the index of ```RecongnizableEmoTextSymbols``` array, which should be incremented without gap. Now we need to make certain more incremental edits which are like so
1. in function [```GetEmoteTextSymbol```](https://github.com/ravimohan1991/ChatDiamond/blob/0bee2742e4a3df38f00ef9d711d3be6c3ac80673/Classes/CDUTChatTextTextureAnimEmoteArea.uc#L274) make the following edit
    ```
    case  32: return  AnimWaveEmote.TextSymbol;
    ```
2. in function [```GetEmoteSatusBar```](https://github.com/ravimohan1991/ChatDiamond/blob/0bee2742e4a3df38f00ef9d711d3be6c3ac80673/Classes/CDUTChatTextTextureAnimEmoteArea.uc#LL289C18-L289C39)
    ```
    case  32: return  AnimWaveEmote.StatusBarText;
    ```
3. in function [```GetEmoTexture```](https://github.com/ravimohan1991/ChatDiamond/blob/0bee2742e4a3df38f00ef9d711d3be6c3ac80673/Classes/CDUTChatTextTextureAnimEmoteArea.uc#L314)
    ```
    case  32: return  AnimWaveEmote.Atlas[AnimWaveEmote.CurrentAnimFrame];     
    ```
Again a reminder, the "case" index should match the ```RecongnizableEmoTextSymbols``` in the subsequent edits on addition of emotes.

Moving on, we modify the function [```DrawChatMessageWithEmoji```](https://github.com/ravimohan1991/ChatDiamond/blob/0bee2742e4a3df38f00ef9d711d3be6c3ac80673/Classes/CDUTChatTextTextureAnimEmoteArea.uc#L776) to include the following snippet
```
else if(Identifier == 55)
{
 	EmoteYDrawCoordinate =  DrawY - AnimWaveEmote.Atlas[AnimWaveEmote.CurrentAnimFrame].VSize * AnimWaveEmote.TexChatSizeFraction / 2 + SomeHeight / 2;

 	DrawStretchedTexture(C, DrawX, EmoteYDrawCoordinate, AnimWaveEmote.Atlas[AnimWaveEmote.CurrentAnimFrame].USize * AnimWaveEmote.TexChatSizeFraction,
 			AnimWaveEmote.Atlas[AnimWaveEmote.CurrentAnimFrame].USize * AnimWaveEmote.TexChatSizeFraction, AnimWaveEmote.Atlas[AnimWaveEmote.CurrentAnimFrame]);

 	LateralDisplacement +=  AnimWaveEmote.Atlas[0].USize * AnimWaveEmote.TexChatSizeFraction;
 	DrawX += AnimWaveEmote.Atlas[0].USize * AnimWaveEmote.TexChatSizeFraction;

 	Message = Mid(Message, EmojiLocation + 2);
}
```
look for the function [```LookForEmojiTextRepresentation```](https://github.com/ravimohan1991/ChatDiamond/blob/0bee2742e4a3df38f00ef9d711d3be6c3ac80673/Classes/CDUTChatTextTextureAnimEmoteArea.uc#LL960C15-L960C45) (pun intended) and modify like so
```
...
for(Counter = 0; Counter <= 32; Counter++)
{
  ...
  case  32: EmoArray[EmoCount].Identifier = 55; break;
  ...
}
```
extremely important that case number (here 32) and Identifier (here 55) match with the previous entries. Also ensure that the loop goes over all the elements of ```EmoArray``` including the latest entry (here 32). Finally, last edit for the file ```CDUTChatTextTextureAnimEmoteArea.uc```, look for the [```Tick```](https://github.com/ravimohan1991/ChatDiamond/blob/0bee2742e4a3df38f00ef9d711d3be6c3ac80673/Classes/CDUTChatTextTextureAnimEmoteArea.uc#L902) and modify like so
```
...
AnimWaveEmote.CurrentAnimFrame++;
...
if(AnimWaveEmote.CurrentAnimFrame > 3)          // looping condition here three means there are four elements or frames which 
{
 	AnimWaveEmote.CurrentAnimFrame = 0;		
}
```
Here we are just telling Chat Diamond to loop the frame counter in accordance with the number of frames that we have for repetitive animation.

Lastly, in the file ```CDEmoDisplayArea.uc```, we make a minor change in the function [PrepareMFDrawLL](https://github.com/ravimohan1991/ChatDiamond/blob/0bee2742e4a3df38f00ef9d711d3be6c3ac80673/Classes/CDEmoDisplayArea.uc#L492) like so
```
for(EmoCounter = 29; EmoCounter < 33; EmoCounter++)
```
Please refer to commit [aaf76995](https://github.com/ravimohan1991/ChatDiamond/commit/aaf7699555d9069d104019f423f45531505fcf43) (or [57611fa1](https://github.com/ravimohan1991/ChatDiamond/commit/57611fa108133a4877aa2b1d93ece7376d40e4ce)) to see precise insertions of the code. The final result is like so

![image](https://github.com/ravimohan1991/ChatDiamond/assets/2173654/904da5a5-46bc-4fdc-a775-b8b64d02fbe0)

![image](https://github.com/ravimohan1991/ChatDiamond/assets/2173654/a6146919-cfc2-4765-b5df-e6fad37c6ce8)
