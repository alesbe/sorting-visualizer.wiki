The project itself is pretty lightweight, so you'll only need the source code, SFML libraries, and a compiler!

# 1.- Clone the project
First download the source code, to do that, just git clone the project and get into the folder:
```
git clone https://github.com/alesbe/sorting-visualizer
cd sorting-visualizer
```

# 2.- Compile the project
To be able to compile the project, you'll need the SFML libraries, please, refer to the [official tutorial](https://www.sfml-dev.org/tutorials/2.5/). Once you have the libraries, we can proceed!

It's a basic C++ project, so you can try to compile it with your favorite method, (you can add a method to the wiki if you want to contribute with something!), just make sure to include the libraries.

## Windows
### Visual Studio
Create an empty Visual Studio project, add the source code files (all the `.cpp` and `.h` files) and include the libraries (you can follow [this](https://www.sfml-dev.org/tutorials/2.5/start-vc.php) guide). Make sure to add the sfml libraries to the project!

And then, press compile and run!

## Linux
### g++
You can refer to [this](https://www.sfml-dev.org/tutorials/2.5/start-linux.php) guide, but I'll summarize it here:

You can download the libraries with your default packet manager, what's great about that is that you won't need to specify the include directory, g++ will add the libraries automatically for you.

```
Debian/ubuntu: sudo apt-get install libsfml-dev

Arch: pacman -Sy sfml

...
```

To compile the source code and include the libraries, run:
```
g++ *.cpp -o sorting-visualizer -lsfml-graphics -lsfml-window -lsfml-system
```

This will output an executable file called `sorting-visualizer`, and include the libraries `graphics`, `window` and `system`.

To execute the program, run:
```
./sorting-visualizer
```