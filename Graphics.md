[[https://github.com/Synodic-Software/Soul-Engine/blob/master/Documentation/Graphics.png|alt=Soul Engine Graphics Architecture]]

# System #

## Platform ##
The Graphics Architecture makes use of the Platform class which allows for a compile time definition of what the project is being built for. Each of the classes marked `Compile Time` make use of this class to limit what functions are callable for the project without any run time overhead.

# Raster Engine #

## Graphics API ##
Here, Soul Engine uses its own graphics API that represents a common abstraction between every platform's graphics API. As a hardware interface, the API that is chosen happens at compile time.

## Raster Manager ##
The Raster Manager provides higher level functions and abstractions that group together various graphics commands.

# Display #

## Window ##
Any windowing library is implemented in the Window class, exposing different functions based on the platform in use.

## Window Manager ##
The Window Manager has no concept of what windowing library is used and therefore may not have all Window class functions available to it on any given platform. The manager stores all window data is a data oriented fashion and limits the window count to one if a console or similar platform is used.

## Widget Manager ##
The manager stores all widget data is a data oriented fashion.

## Widget ##
A widget represents any Soul Engine window that is placed inside an associated Window. An inherited class is a Layout which must be used to organize Widgets in relation to each other.
