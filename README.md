# CS-330
A repo for the final requirement of CS 330

CS-330 Computational Graphics and Visualization

This repository has my 3D scene ZIP folder and my Design Decisions document. The scene is an abacus on a concrete floor with a notebook and pencil next to it, built
in C++ and OpenGL.

How do I approach designing software?

This project helped me get better at breaking a real object down into simple shapes. I started with a 2D image, asked what basic shapes made it up, and built the 
scene one piece at a time. I followed the milestones in order: shapes first, then camera controls, textures, and lighting. Once the abacus worked, I felt the scene 
looked empty, so I added a notebook and a pencil. I can use this approach in future work by starting with the simplest version, getting it working, and then adding 
more.

How do I approach developing programs?

I learned to keep render code short by moving repeated work into functions, like loading textures, setting up materials, and setting up lights. I also used loops 
for the rods and beads instead of copying code. Iteration was a big part of it. I ran the program after each change, and that's how I caught problems like the
orthographic view only showing the top half of the abacus and one side of the abacus being too dark. Fixing those taught me to test early and change one thing at a
time. My approach changed from writing a lot and hoping it worked to building in small steps.

How can computer science help me in reaching my goals?

Computational graphics gave me a better understanding of how 3D objects, cameras, and lights work together. For school, that will help me with more advanced courses
and with projects that need visuals. For my career, I want to build an educational website, and the skills from this course, like working with visuals, user
controls, and organized code, could help me make learning tools that are easier to use. Working on this project also made me more comfortable with debugging and
reading error messages, which helps in any programming job.
