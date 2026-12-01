# Rotating_Room_Animation 

## Description

This project creates an animated rotating 3D-style room using Python and the Pillow / Pil library.

The animation uses mathematics through coordinates to make the drawing to create the appearance of a rotating room. The program generates multiple image frames and combines them into an animated file called `rotating_room.gif` when run.

The project demonstrates basic concepts in Python programming, including:

- Using the `math` module for trigonometric calculations.
- Using sine and cosine to calculate rotation and positioning.
- Working with coordinates and vectors.
- Creating and manipulating images with the Pillow library.
- Drawing lines between calculated points.
- Using `for` loops to generate multiple animation frames.
- Using functions to organize and reuse code.
- Creating animated GIFs from multiple images.

## Code Overview

Some of the main components include:

- `line(p1, p2, im)` - Draws a white line between two coordinate points on an image.
- `math.sin()` and `math.cos()` - Calculate the changing positions of points as the room rotates.
- `vectors` - Stores calculated coordinate points used to construct the room.
- `frames` - Stores the individual images that make up the animation.
- `Image.new()` - Creates new blank images for each animation frame.
- `frames[0].save()` - Combines the generated frames into an animated GIF.

The program generates individual frames. Each frame represents a slightly different rotation angle, creating the illusion of continuous movement when played as an animation.

## How to Run

1. Download or clone the repository.
2. Open the project folder in VS Code or another Python editor.
3. Make sure Python is installed.
4. Install the required Pillow library:

   ```bash
   pip install Pillow
   ```

5. Run the Python file.
6. The program will generate an animated GIF named `rotating_room.gif`.
7. Open the GIF to view the completed animation.

## Requirements

- Python 3
- Pillow (`PIL`)

## Output

The program generates a file called `rotating_room.gif`, containing the rotating room animation.

A preview of the animation can be found in the main repository.

## License

This project is open-source and free to use for educational purposes.
