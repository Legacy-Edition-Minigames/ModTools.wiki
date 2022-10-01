# **PLEASE help me word this better, i'm *really* bad at explaining this**

***


For your map to successfully load, it must have its borders properly configured

When placing the borders, you must keep in mind where they must be placed, the Positive border must be at the *most positive coordinates* of your border area you'd like, same goes for Negative, but for the *most negative coordinates* of the border

To explain this further, the positive border goes at the top corner and the coordinates must be the most positive coordinates possible for the border
* *If the coordinates are not the most positive, jittering or being clipped out of the map at start can occur*

The negative border must go to the bottom corner, and the coordinates must be the most negative possible for the border
* *Do not place the negative border above the positive one, otherwise all players will die upon the match starting*

Here is an image of a properly set up border

<img src="https://user-images.githubusercontent.com/65347035/193378777-11604b91-4fda-4d1a-9b7c-a2b57d5d7d41.png" width="1000" />

The positive border is done at the South-East corner, while negative is done at the North-West corner
* *Camera is facing mostly South in this image*