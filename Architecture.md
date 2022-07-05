# Pieces

The project is made of 2 big parts
- Dart code using the Flutter framework
- C++ code playing the role of the embedder for the Flutter engine

The Flutter engine is written in a platform-agnostic way, which means that Flutter doesn't know how to get read user input or display something to the screen. Every OS has a different API for this kind of stuff. This is where the embedder comes into play. The embedder itself will be platform dependent and will act as a bridge between the platform and the Flutter engine. When you compile a regular Flutter app on Linux, the embedder makes use of GTK to create a window and listen to input events.

[https://flutter.dev/multi-platform/embedded](https://flutter.dev/multi-platform/embedded)
[https://github.com/flutter/engine/tree/master/examples/glfw#flutter-embedder-engine-glfw-example](https://github.com/flutter/engine/tree/master/examples/glfw#flutter-embedder-engine-glfw-example)