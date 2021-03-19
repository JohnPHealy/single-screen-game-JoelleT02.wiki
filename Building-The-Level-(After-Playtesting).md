The first thing I did after the playtesting section was add particle effects to the elevator, in order to simulate the wind that blows you upwards.

The next thing I did was replace the ball with a custom-made character sprite, made by myself in Photoshop.

![](https://media.discordapp.net/attachments/770443289618022411/822507300395941889/Ya_Boy.png)

Once those were done, I got to work on adding the enemies; the original sketch had three enemies, two of which were stationary. However, I scrapped the idea of them shooting the player, and instead made them move back and forth between two patrol points. 

![](https://media.discordapp.net/attachments/770443289618022411/822511134392451072/unknown.png)

I didn't give the player the ability to kill the enemies; this was a design decision, as I wanted the player to avoid obstacles rather than try to take them on. Although getting them to kill the player on impact and make them respawn was difficult, I got it done in the end. This was also when I got the player and enemy sprites to swap on the x axis whenever they turned around, though it may not be too obvious due to the nature of the sprites.

With those out of the way, I got to work on cinemachine. I added in a full level view at the beginning of the level, a zoomed in camera for the majority of the level, and a group camera for the wind section.

I then used the same code I used for the enemies and made the lava and spikes kill the player on impact.

I added in a simple pause menu, which starts the game once the button is pressed. I also added the controls onto it.

Finally, I added tokens that add to the player's score once collected. The player's score doesn't reset upon death, as I couldn't figure out how to make the tokens respawn.