A unified programming practices keep the code clean and well-structured. The intention is to make code that is easy to read and maintain.

## General
File names use the class name and are capitalized. The only exception is `main.cpp`.

The maximum row length is 80 characters.
Tabs for intending,
Space for aligning.

## Markings

### TODO
TODO marking is used either at the beginning of the header file or a specific source file row to describe things that need to be fixed or improved.
`TODO(<firstname>): `, e.g. `TODO(jouni): `.

### NOTE
NOTE marking is used in header or source file on a specific row to help the reader to understand the code. The NOTE marking also tells the reader who they need to contact for additional information.
`NOTE(<firstname>): `, e.g. `NOTE(jouni): `.

### Generic Comments
Generic comments are used to help the reader to understand the code in a similar fashion to NOTE markings. It is not necessary to name generic comments. One to two row comments should use `//` notation while comments longer than that use `/* */` notation.

## Code Stylings

### Classes

### Methods

	Window::Window(int newWidth, int newHeight,
				   std::string title, bool fullscreen):
		window(nullptr),
		renderer(nullptr),
		width(newWidth),
		height(newHeight) {
		    resize(width, height, title, fullscreen);
	}

    void Window::refresh() {
    	// code
    }

### Loop Structures

	while (SDL_PollEvent(&event)) {
	    // code
	}

### If-Else Structures

	if (fullscreen) {
		window_flag = SDL_WINDOW_FULLSCREEN;
	} else {
		window_flag = SDL_WINDOW_SHOWN;
	}

### Exceptions

	SDL_Renderer *Window::getRenderer() {
		if (!renderer) {
			throw "getRenderer: Renderer could not be found.";
			return nullptr;
		}

		return renderer;
	}