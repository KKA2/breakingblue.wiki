# User Manual

> Breaking Blue is a 2-D Action/Adventure game in which you play as a Blue soldier
> instrumental in the battle against the Reds.



### Build directions
- Ensure all needed libraries installed.
-- Requires SDL2, SDL2_image and SDL_mixer

- Download package
[breakingBlue.tar.gz](https://github.com/KKA2/breakingblue/blob/master/breakingBlue.tar.gz)

- Unpack archive
```sh
$ tar -xzvf breakingBlue.tar.gz
```

- Build with makefile
```sh
$ make all
```
- Start game
```sh
$ ./main
```

### Controls

* [SPACE] - Used to start game within menu
    * Used to punch in Levels 1-4
* [ENTER/RETURN] - Kick (Available Levels 2-4)
* [SHIFT] - Enable flight mode (Levels 2-4)
* [c] - Continue to next text display or clear text
* [DOWN ARROW] - Crouch
    * Fly downwards if flight enabled 
* [DOWN ARROW] + [LEFT/RIGHT ARROW] - Roll
* [UP ARROW] - Jump
    * Fly upwards if flight enabled
* [q] - Quit
* [LEFT/RIGHT ARROW] - Run left/right

### Known Bugs

- Can sometimes glitch through floors when rolling
- Enemy collision detects general vicinity over exact pixels