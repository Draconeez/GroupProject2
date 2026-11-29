# GroupProject2
The Second Group Project

To compile:
g++ -std=c++17 -Iinclude src/*.cpp -o groupProj2

To run with default data:
./groupProj2

To run with test data:
./groupProj2 testdata

# Repo Link
https://github.com/Draconeez/GroupProject2

# Project Members
- Aryn
- Will
- KC

# Smart Campus Navigation and Facility Analytics System

This program loads campus buildings, walkways, facilities, and academic
departments from pipe-delimited text files and provides an 18-option
interactive menu to:
- View all facilities in file order, look up facilities by ID using a custom
  separate-chaining hash table, search by name or category, and generate a
  facility category report.
- View the campus building graph, vertex counts and degrees, BFS reachable
  buildings, BFS shortest paths, and a graph connectivity report.
- Manage and traverse the academic department general tree (add, search,
  hierarchy, preorder, postorder, level-order, and department statistics).

GroupProject2/
|-- include/             Header files (Facility.h, HashTable.h, CampusGraph.h, DepartmentNode.h, DepartmentTree.h)
|-- src/                 Source files (main.cpp, Facility.cpp, HashTable.cpp, CampusGraph.cpp, DepartmentTree.cpp)
|-- data/                Instructor-provided starter input files (unchanged)
|-- testdata/            Custom test files for collisions and edge cases
|-- README.md            Build/run instructions and layout
|-- CONTRIBUTIONS.txt    Team member module ownership and shared work
|-- design_document.txt  Architecture, hash function, collision strategy, graph, and tree design
|-- test_results.txt     Final test cases and results
|-- .gitignore           Excludes compiled binaries and object files