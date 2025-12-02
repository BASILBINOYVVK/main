Student Grades Manager

This C++ program provides a streamlined solution for entering, processing, and organizing student grade information. It efficiently manages exam and homework results through dynamic data structures and follows modern object-oriented design principles, including a proper Rule of Three implementation. Users can select whether the final grade is computed using homework average or median, and the system allows for both file-based data import and random data generation. Results are presented in clean, readable tables that can be sorted by either name or surname, making the application practical for academic environments and large student groups. The source code is written with flexibility and maintainability in mind, ensuring smooth future improvements.

Key Capabilities:

Flexible homework score storage using std::vector

Final grade calculation based on user preference (average or median)

Options for random score generation or file loading

Neatly formatted output with sorting functionality

Rule of Three fully applied in the Person class

Clear, maintainable, and extendable codebase

Final Grade Formula:

Final Grade = 0.4 × (Homework Average or Median) + 0.6 × Exam Score