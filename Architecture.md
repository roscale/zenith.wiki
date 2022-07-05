# Pieces

The project is made of 2 big parts:
- Dart code using the Flutter framework
- C++ code playing the role of the embedder for the Flutter engine

The Flutter engine is written in a platform-agnostic way, which means that Flutter doesn't know how to read user input or display something to the screen. Every OS has a different API for this kind of stuff. This is where the embedder comes into play. The embedder itself will be platform dependent and will act as a bridge between the platform and the Flutter engine.

When you compile a regular Flutter app on Linux, an embedder written in C++ is bundled with your app. When you run your app, the embedder runs first (the C++ main function) which will initialize the Flutter engine and run your Dart code. This embedder makes use of GTK to show a window on the screen and capture input events from the platform which will be forwarded to the Flutter engine.

The default embedder will try to use GTK to communicate and spawn a window using the current diplay server, either X.Org or some Wayland server. We cannot use this embedder because we *are* the display server hosting other clients, and this is why a custom embedder is required.

To learn more about Flutter on embedded devices, visit these links:
- [https://flutter.dev/multi-platform/embedded](https://flutter.dev/multi-platform/embedded)
- [https://github.com/flutter/engine/tree/master/examples/glfw#flutter-embedder-engine-glfw-example](https://github.com/flutter/engine/tree/master/examples/glfw#flutter-embedder-engine-glfw-example)

