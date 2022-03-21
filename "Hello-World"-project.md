# Setting up a project:

Trough the development of the engine, this page will get updated **a lot**.

First we will include Benga into our project:

```C++
#include "Benga.h"
```

Then we make an application class:
```C++
class App : public Benga::Application {

public:
	App() {

	}

	~App() {

	}
};
```
And for now, we also fill in a function for the engines entry point:
```C++
Benga::Application* Benga::CreateApplication() {

	return new Sandbox();
}
```
And that should run! At this point there is nothing more to the engine