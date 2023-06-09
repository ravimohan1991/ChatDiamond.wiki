The purpose of the page is to demonstrate the way of adding Emotes in Chat Diamond. You need not be an IIT CS graduate (with no backs) to understand and practically apply the knowledge. However, commits speak thousand words, my phrase which hasn't caught on, you may want to see [0bee2742](https://github.com/ravimohan1991/ChatDiamond/commit/0bee2742e4a3df38f00ef9d711d3be6c3ac80673).

Suppose that you want to add the wave animation. First you need a sequence of .pcx or .bmp pictures generating the desired animation, like so

![WAVE1](https://github.com/ravimohan1991/ChatDiamond/assets/2173654/2732e628-fc00-40c6-9814-a736cc6c4a11)
![WAVE2](https://github.com/ravimohan1991/ChatDiamond/assets/2173654/c4848240-0377-497b-90de-73cae547b48b)
![WAVE3](https://github.com/ravimohan1991/ChatDiamond/assets/2173654/3711034b-accf-487d-9c22-20ba2ae0c2b3)
![WAVE4](https://github.com/ravimohan1991/ChatDiamond/assets/2173654/e208df67-90f6-4c52-a0cb-94e74716b819)

I am supplying packaged .pcx files [Wave_Images.zip](https://github.com/ravimohan1991/ChatDiamond/files/11700673/Wave_Images.zip). You first need to extract them to ```ChatDiamond/Textures``` directory. You may want to note down the specifications of the Next, we want to import the images to our ChatDiamond package. We do that by adding the following lines in ```CDUTChatTextTextureAnimEmoteArea.uc```

```
 // Wave Emote
 #exec Texture Import File=Textures\WAVE1.pcx Name=ANEWave0    Mips=off
 #exec Texture Import File=Textures\WAVE2.pcx Name=ANEWave1    Mips=off
 #exec Texture Import File=Textures\WAVE3.pcx Name=ANEWave2    Mips=off
 #exec Texture Import File=Textures\WAVE4.pcx Name=ANEWave3    Mips=off
```
Here ```ANEWave0``` is the name that we will be using to refer the image ```Wave1.pcx```, within the package. Note that number of imports depends on the number of .pcx files you have for a complete sequence of the animation.

