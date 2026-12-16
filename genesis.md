# Keen Dreams' game code on the Mega Drive / Genesis

This branch lets the game code of Keen Dreams be compiled for the 68000 of a Sega Mega Drive / Genesis. Everything it adds is between
`#ifdef KD_MD` and `#endif // KD_MD`, with the released lines beside it; none of them is changed or taken away. Without `KD_MD` the source is the
one that was released; the only other difference is a line end after the last line of `kd_def.h`, which had none.

`KD_MD` is set by a separate project, a builder that makes a cartridge ROM from the user's own game files. It has what is not here: the console's layer
(video planes, sprites, sound chips, pad, battery RAM) and what joins this code to it, `kd_md.h`, `kd_glue.c`, `kd_save.c` and `kd_lib.c`. So this branch
alone does not make a ROM.

What is different where `KD_MD` is set:

- It is compiled with gcc and 16-bit ints (`-mshort`), so that sums wrap where they did on the PC. Only `kd_act1.c`, `kd_act2.c`, `kd_demo.c`, `kd_keen.c`,
  `kd_play.c` and `id_us.c` are used; assembly and everything that talks to DOS or the PC's hardware is left out.
- The level is read through `KD_Tile()` instead of far pointers; states are constants in ROM.
- The control panel speaks of the pad's buttons, saved games go to battery RAM, and there is a page for cheats where the music would be.
