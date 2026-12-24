# GraviSim: 2D Orbital Gravity Simulator

Presentation: [📄 View Full Presentation](https://riaanvanwyk.vercel.app/p?GraviSim_Presentation)
<br><br>
![Python Version](https://img.shields.io/badge/python-3.12%2B-blue)
[![License: All Rights Reserved](https://img.shields.io/badge/License-All%20Rights%20Reserved-red.svg)](./LICENSE.txt)
![Build Status](https://img.shields.io/badge/build-passing-brightgreen)

##### How To Run GraviSim: Quick Guide 
You will need to have Python 3.12 - 3.15 on your system. Then download the zip of this GitHub repo. Extract it and go inside the `src` folder. Then, initially run<br>
`python app.py --build` (this will install all of the necessary packages for the program to be able to run and make a `venv` folder)<br>
After it has finished, run:<br>
`python app.py --run` to run GraviSim.

#### Description:

##### 1. Introduction 
This Python project has not been made in one week, it has evolved from a simple way for me to learn how to draw pixels to the screen using `ursina`, till making a program with a single preset, no menus, no `<Create Simulation> ` feature, but working physics, to what it is today; which is a fully functional 2d Orbital Gravity Simulator, feauturing the ability to simulate 2 circular objects interacting gravitationally in space, where you can manually alter the Color, Radius, Weight, Velocity (x and y), and starting position (x and y), using the `<Create Simulation>` button, and 6 Presets that have altered these values in a predefined way. Also the ability to `<Toggle Trails>`, which just adds a nice white trail after both of the objects.
##### 2. Architectural Overview and Design 
When I was adding a menu function to the program, after I have implemented the core Newton's Laws Logic, I decided to make clicking an item (`Load Preset`, `Create Simulation`, `Toggle Trails`) on the top menu bar open a separate `tkinter` window.
There was several reasons for this choice, the first because if i wanted to implement the `<Create Simulation>`, and  the `<Load Preset...>` menus actual popup windows inside of the parent window, I would have to constanly check one or more of the objects were trying to render on top of the menu, and then not let it render. But the problem was that there was not just one menu with a dialog, there were 2, meaning that the sizes for each menu could probably be different. Let alone, I also only have a basic state management handler for the menu system, I would have to expand it to accommodate both systems. That's why I used `tkinter` to make a seperate window, so that the OS could handle all of the tricky stuff.
My custom Per-Pixel CPU renderer is also not as suitable as `tkinter` for rendering sub-menus.

##### 3. Core Physics engine Mathematics 
This paragraph is focussing entirely on the Physics.py file, since that is basically the entire physics engine. Originally I was using trigonometry to vectorize all the forces independantly and then put them back together, but this was a complex method. 
DetermineDistances function essentially takes in 2 `Planet` classes and calculates the x, y, and single-vector distances between them seperately. The function returns a `dict` with the 3 values for easy access later.
The ComputeForce() function takes in 2 `Planet` classes and a “G” value (the Gravity constant). The function is the embodiment of the F = G * m1 * m2 / r^2 formula which calculates the gravitational force between 2 bodies in space. I added dampening if the bodies are too close,  otherwise I risk a `ZeroDivisionError` or very unpredictable behaviour, especially in the preset where the balls are flying directly towards eachother. 
We also only return one force, because The Fx and Fy forces do not work independantly.

In the ApplyForce() function, which takes in 2 `Planet` classes and one Force, we use DetermineDistances() function to get all 3 distances again (x, y, single-vector). Then, to work out the individual forces Fx and Fy, we use a trick. Fx is equal to Total force * Cosine(theta), but Cosine theta is just `X / r`, otherwise said as the distance in the x-direction divided by the single-vector distance. Repeating this with `Y / r`, we can get  both values Fx and Fy without using trigonometry.
Then, we update the velocities of both planets via the formula v=\frac{F}{m}t, where t is constant and falls away. 
The UpdatePosition() function simply adds the velocity to the x and y coordinates of the given Planet.

##### 3. Installation, Prerequisites, and Execution:
You'll need Python, and between versions 3.12 and 3.15. Your python `tkinter` module should also be installed. Then download the zip of this GitHub repo. Extract it and go inside the `src` folder. Then, initially run<br>
`python app.py --build` (this will install all of the necessary packages for the program to be able to run and make a `venv` folder)<br>
After it has finished, run:<br>
`python app.py --run` to run GraviSim.

##### 4. Usage 
When the `app.py` is running, Preset 1 will be loaded an a menu of `Load Preset... | Create Simulation... | Toggle Trails...` will be at the top. To exit the program, use the 'x' button on your device. To Load a preset, use the Load Preset... button, which will give you an option of 6 presets. Preset 1 is the one already loaded at the start of the program. Various presets have various different colors and sizes and other starting paramters pre-selected that result in somewhat stable orbits. 


    

#### **Loading Presets**

To load a preset:

-   Go to `Load Preset...`
    
-   Choose one of the six available presets
    

Preset 1 is the default preset shown at startup. Each preset simply provides a different set of initial conditions (mass, radius, velocity, position, color). They demonstrate various orbital behaviors. For example, Preset 3 looks like a small green planet orbiting very non-uniformly around a big yellow "sun".

#### **Creating a Custom Simulation**

To create your own simulation:

-   Go to `Create Simulation`
    
-   A Tkinter window will appear where you can set:
    
    -   Color
        
    -   Radius
        
    -   Mass
        
    -   Initial X/Y position
        
    -   Initial X/Y velocity
        

#### **Trails**

You can toggle orbital trails using:

-   `Toggle Trails`
    

This adds a white trail behind one of the objects.


##### 5. Project Structure 
```
Project Structure -> 

(Folder) src
   ---> main.py - Entry point that runs the Ursina simulation/render loop, handles planet trails, and drives the top menu bar
   ---> app.py - Sets up venv, installs dependencies, and launches app
   ---> PlanetClass.py - Defines the Planet class storing position, velocity, mass, radius, and color with getters/setters
   ---> PlanetColors.py - Stores RGB color definitions and a helper to look up color names from RGB values
   ---> Physics.py - Calculates distances and gravitational forces (with softening), updates planet velocities, and steps positions
   ---> Presets.py - Defines six predefined two-planet configurations with preset positions, velocities, masses, radii, and colors
   ---> Renderer.py - Custom 2D framebuffer renderer for shapes, bitmap text, coordinate conversion, and mouse input
   ---> font.png - The font image file used to render text inside the main window.
   
          
