### Ideas
I started by taking a look at [The assets](https://kenney.nl/assets/bit-pack). I was happy with the choice because it offerred lots of versatility for making different game genres. For a while I have wanted to make something Chips challenge-esque. Where the mechanics are very simple but the map design and puzzles are what make it heaps of fun. Having said that Chips challenge is VERY simple so I kept on looking for some other interesting mechanic that I could tie it with, mostly just to make it more interesting for myself to make.

I walked to the shops, had a beer, did some chores. I think its good to go and do something else whilst you try and come up with ideas. I came back and looked around the web a bit more and saw some prototypes. Both were related to gravity. [The first](https://www.emanueleferonato.com/2020/03/14/html5-prototype-of-a-planet-gravity-platform-using-phaser-3-and-arcade-physics/) was a Planet gravity prototype where you can walk around the platforms.

![Planet gravity](https://user-images.githubusercontent.com/930712/90324290-0f2bfa80-dfb0-11ea-8faf-d8982c1a2ec6.png)

The other was "VVVVVVVV" where the player can flip the gravity.

![](https://user-images.githubusercontent.com/930712/90324317-7ea1ea00-dfb0-11ea-9cad-7211dcafc3d8.png)

So I basically settled on a theme of a puzzle game where gravity is very odd.

### Getting started
[Cloned my Phaser Node Boilerplate](https://github.com/ButsAndCats/phaser-node-boilerplate) and update it to use Google Firebase for hosting.

I knew I was going to be using these assets, so I started by building a simple asset loader and got all the images, tilemaps into the game.
I started by creating a new tileset in Tiled. I used the coloured tiles with the transparent background with no spacing between them. Then I was able to start drawing out the map. I didn't spend long doing this, just enough to get setup and test. I have had issues exporting Tiled before so I didn't want to waste a load of time creating an awesome map just to find out it doesn't work.

![](https://user-images.githubusercontent.com/930712/90324421-089e8280-dfb2-11ea-95a8-e61a93ea911e.png)

So once I had my map loading I needed to add my character.
I added a sprite, the little yellow guy from the sprite sheet and applied some basic gravity to him.
I made it so that it would collide with platform tiles from my tilemap.
I added even listeners on the space bar that would reverse gravity when pressed, and stop they player from flipping it mid-air.
I made the sprite flip so that it was always facing the direction that it is moving.

![](https://user-images.githubusercontent.com/930712/90324477-abef9780-dfb2-11ea-9fe4-cb263e05d9fe.png)

