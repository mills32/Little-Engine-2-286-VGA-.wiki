Welcome to the Little-Engine-2-286-VGA- wiki!
---------------------------------------------

This is why LT2 (and LT1) is fast, it only updates one column of tiles in the non visible video ram.

![0000.gif](https://github.com/mills32/Little-Engine-2-286-VGA-/blob/main/WIKI/0000.gif)  

Tiles are at another part of non visible video ram, they are transferred using "latch copies", a kind of "proto-blit" function EGA and VGA has, in this mode, only one byte transfer copies 32 bit (8 pixels). 


Sprites in LT2
------------------------

EGA and VGA can paste a byte from ram to video ram in a special way, so that bits containing 0 leave background unchanged (transparent) and bits containing 1 are replaced with one colour. This gives us free transparency for objects. (This is shown in Michael Abrash's graphics programming black book).

We can only draw monochrome graphics using this, it is like some hardware sprites on early computers and consoles, which can only use monochrome objects with transparency, but in the case of EGA/VGA, CPU still has to do some extra work. Doing a few passes we can combine several colours and it is still very fast for 286.

Before pasting bytes in video ram, EGA/VGA can rotate them, so we can place the data wherever we want, generating smooth movement not limited to 8 pixel chunks.

The process to draw a moving object to video ram goes like this:

- Set a rotate value (only once) which is the x position of the sprite & 7.
- Set colour 1 with set/reset register (only once per colour)
- Set a left mask, so only the right part of bytes is drawn.
- Copy sprite bytes for colour 1.
- Set a right mask, so now the left part of bytes is drawn (without destroying the already pasted right part).
- Copy sprite bytes for colour 1 again.

![Sprites.gif](https://github.com/mills32/Little-Engine-2-286-VGA-/blob/main/WIKI/Sprites.gif)

We only need one "out" for the rotate value, and then 3 outs for every colour used, and this is again very fast on 286, because most of the work is made in hardware.

Below you can see the complete process of drawing a sprite, note cpu only has to copy bytes, and we don't care about any complicated mask or code, just byte copies. If the sprite is compiled like in this engine, cpu only executes "mov word,byte" instructions, which are very cheap on 286 (and very slow on 8088/86, that's why I decided to make the engine for 286), using literal numbers with the sprite bytes and the vram pointer.

![Sprite1_pasting.gif](https://github.com/mills32/Little-Engine-2-286-VGA-/blob/main/WIKI/Sprite1_pasting.gif)

Every colour pass becomes smaller and smaller so the cpu usage is low if you use cartoon style images. For a 386, this is probably so fast it can draw lots of sprites, assuming it is fast enough to restore the background.


Restoring sprite background
---------------------------



