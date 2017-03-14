http://stackoverflow.com/questions/3545230/simulate-mouse-clicks-on-python

You can use PyMouse which has now merged with PyUserInput. I installed it via pip:

apt-get install python-pip

pip install pymouse

In some cases it used the cursor and in others it simulated mouse events without the cursor.

from pymouse import PyMouse

m = PyMouse()
m.position() #gets mouse current position coordinates
m.move(x,y)
m.click(x,y) #the third argument "1" represents the mouse button
m.press(x,y) #mouse button press
m.release(x,y) #mouse button release
You can also specify which mouse button you want used. Ex left button:

m.click(x,y,1)
Keep in mind, on Linux it requires Xlib.