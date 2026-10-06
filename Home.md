## This is a placeholder for the home page of apynimation wiki/documentation

Currently the project is in early development stage, so many things can heavily change in the future.
More detailed documentation will come soon when the project structure is fully chosen and locked in

### Basic usage example (as of October 7th):
You can find more interactive examples in the `examples/` folder in the repository
```py
# importing the module/library
from apynimation import *


# window setup
Window.set_res((640, 480))  # (x, y) window resolution, in pixels
Window.set_fps(60)          # frames per second

# creating a window with this caption
Window.create("My window title")


# creating a scene
my_scene = Scene()
Window.scene = my_scene # use this scene for the window


# adding objects to the scene

# a point that will follow the cursor
cursor_point = Point()

# a circle centered around cursor_point
cursor_follower = Circle(cursor_point, radius=20, color="yellow")

# add the circle to my_scene
my_scene.add(cursor_follower)


# window loop
while Window.is_open:
    # update cursor_point to the current mouse position
    cursor_point.update(Input.mouse_pos)

    # finish drawing this frame
    Window.finish_frame()
```