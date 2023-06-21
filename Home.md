[spdlog]: https://github.com/gabime/spdlog/tree/7f8a61e79d154dcc7836dfb850ec308ad1c10908
[premake]: https://github.com/premake/premake-core/releases
[GLFW]: https://github.com/TheCherno/GLFW

[p_helloworld]: https://github.com/BigHug-yt/Benga/wiki/%22Hello-World%22-project
# Welcome to the Benga wiki!

The Benga game engine is an engine written to make games (wow). It is also a longtime project that I will continue to work on even when the main features and structures are implemented. During its late development it should also be usable to write games (wow again), with little to no changing code when the engine itself gets an update.

On this wiki, the inner workings of the engine will be explained, and when features are added, the wiki will be updated. The wiki will probably follow a similar structure as the actual commits on the engine (f.e. starting with the entry point).

If you just want to start making a game. You can checkout this [hello world project][p_helloworld].

#### Origins:
This game engine was built by following [TheChernos Game Engine Series](https://www.youtube.com/watch?v=JxIZbV_XjAs&list=PLlrATfBNZ98dC-V-N3m0Go4deliWHPFwT), where he builts his game engine [Hazel](https://github.com/TheCherno/Hazel). So if Bengas code looks very similar to Hazels, that's why.\
I learned how to program in c++ from his [youtube channel](https://www.youtube.com/c/TheChernoProject) and when I started this project I didn't know any other way to build a game engine.

#### Libraries (outdated):
* [spdlog][spdlog] is used for the logging system.\
May be replaced in the future.
* [premake][premake] is responsible for the project setup, linking the engine and libraries and is amazing to work with.\
Will not be replaced in the future.
* [GLFW][GLFW] is a multi-platform library for OpenGL.\
Comes from TheChernos adaptation.\
Will not be replaced in the future.


### Entry Point
Imagine you are building a game with Benga, how do you interact with the engine? You will probably make an application, inherited from Benga, and fill in the Run() function. Notice how you never actually write your main function. The main function from where your application will run is part of Benga, but how does Benga know about your own app?

Bengas entrypoint is basically the main function of your program: It starts by creating the application, that you will have to provide, and then runs and deletes it. The way you provide your application is by filling in the ```Benga::CreateApplication()``` function.

F.e., with "sandbox" as our application, the bottom of your code might look like this:
```C++
Benga::Application* Benga::CreateApplication() {

	return new Sandbox();
}
```

### Logging
The logging macros are the following, ranked by severity:
```C++
BG_TRACE(...);
BG_INFO(...);
BG_WARN(...);
BG_ERROR(...);
BG_FATAL(...);
BG_ASSERT(x, ...); //x is a boolean, when true, the program will crash and display the assert message.
```
The library used is [spdlog][spdlog], but may be replaced in the future by something of my own. For now, I am very happy with it.

### Premake
[Premake][premake] is used to setup the VS projects and configurations needed to have an easy time coding, it is a simpler alternative to cmake and has a great wiki.

For now, as this engine is still in early development, there is not much for the user to use, but it made/makes the development of the engine a lot easier. I only have to run 1 .bat file, and everything is immediately updated and ready to go.

### Events
A game is just a video when you have no interaction with the player, so we need user input, any press on your keyboard or movement of the mouse, is called an "event". For now, every event is "blocking", meaning it stops the program to handle the event, f.e.: User presses the w -> program is interrupted and handles the event -> program continues (and perhaps the player moved its position forwards).

Other events can come from the application itself, like a window resize, movement or deletion. These events also need to be handled, but most of the time, you will direct this to the event dispatcher, that will take care of processing and answering the app.

### Precompiled headers
In Bengas pch, the following libraries are included:
```C++
#include <iostream>
#include <memory>
#include <utility>
#include <algorithm>
#include <functional>

#include <string>
#include <sstream>
#include <vector>
#include <unordered_map>
#include <unordered_set>

#include "Benga/Log.h"

#ifdef BG_PLATFORM_WINDOWS
	#include <Windows.h>
#endif
```
This is great for compile time and is also a central place for the include libraries (you don't need to include them anywhere else).

### The Window
You acces the window of your application using ```GetWindow()``` from where you have acces to the following functions:
```
unsigned int GetWidth();
unsigned int GetHeight();
void SetVSync(bool enabled);
bool IsVSync();
```
### Layers and the LayerStack
A layer is a place where you can render stuff and handle events, layers can overlap each other and are basically an application on their own. Most of the time I only use 1.
You can either use ```PushLayer(Layer* layer)``` or ```PushOverlay(Layer* overlay)``` to add a layer to the layerstack of your application. That will render them back to front.