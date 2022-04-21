# Setting up a project:

Trough the development of the engine, this page will get updated **a lot**.

First we will include Benga into our project:

```C++
#include "Benga.h"
```

Then we make an examplelayer class that prints any pressed key to the console by first checking the events ```Benga::EventType``` and then casting the event into a ```Benga::KeyPressedEvent&```, a KeyPressedEvent has a ```GetKeyCode()``` method that returns its keycode (most of them line up with ascii and are therefore easily printed out):

```C++
class ExampleLayer : public Benga::Layer {

public:
	ExampleLayer()
		: Layer("Example") {

	}

	void OnUpdate() override {

	}

	void OnEvent(Benga::Event& event) override {
		
		if (event.GetEventType() == Benga::EventType::KeyPressed) {
		
			Benga::KeyPressedEvent& e = (Benga::KeyPressedEvent&)event;
			BG_TRACE("{0}", (char)e.GetKeyCode());
		}
	}

};
```

Then we make an application class that pushes our examplelayer to its layerstack (where it will call ```onUpdate()``` and ```onEvent()``` when necessary):
```C++
class App : public Benga::Application {

public:
	App() {
		PushLayer(new ExampleLayer());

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
And that should run! At this point there is nothing more to the engine.