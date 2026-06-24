# Rubik's Cube Solver

An optimized C++ Rubik's Cube Solver implementing multiple cube representation models and search algorithms. The solver utilizes **Korf's Algorithm** (Iterative Deepening A* with pattern databases) to solve scrambled cubes optimally in seconds.

---

## 🛠️ Prerequisites & Required Tools

To build and run this project, you need the following tools installed on your system:

1. **C++ Compiler**
   * A compiler supporting **C++14** or higher (e.g., GCC/g++ `6.3.0` or newer, Clang, or MSVC).
2. **CMake**
   * Version **3.20** or higher is required to generate the build files.

---

## 📂 Project Structure

* **`Model/`** - Contains different representations of the Rubik's Cube:
  * `RubiksCube3dArray.cpp` - Intuitive $3\times3\times3$ character array representation (easy for debugging).
  * `RubiksCube1dArray.cpp` - Flattened $1\text{D}$ array representation.
  * `RubiksCubeBitboard.cpp` - Highly optimized representation using 64-bit integers (`uint64_t`) and bitwise operations for ultra-fast rotations.
* **`Solver/`** - Implementations of search algorithms:
  * `BFSSolver.h` - Breadth-First Search (guarantees shortest path, memory-intensive).
  * `DFSSolver.h` - Depth-First Search.
  * `IDDFSSolver.h` - Iterative Deepening DFS (guarantees shortest path, memory-efficient).
  * `IDAstarSolver.h` - Iterative Deepening A* (IDA*) using heuristics from pattern databases to prune search paths.
* **`PatternDatabases/`** - Custom database structures to support IDA* heuristic estimates:
  * `CornerPatternDatabase.cpp` - Stores moves required to solve the 8 corners from any state.
  * `NibbleArray.cpp` - Custom 4-bit packed array to reduce the database memory footprint by 50% (~44MB).
  * `PermutationIndexer.h` - Maps permutations of cube states to unique indices using Lehmer codes.
  * `CornerDBMaker.cpp` - Utility to generate the corner database via BFS.
* **`Databases/`** - Stores the precomputed database file (`cornerDepth5V1.txt`).

---

## 🚀 Building the Project

The project uses CMake for building. Follow these commands from the root directory of the project:

### 1. Configure the Build (Release Mode)
Generate the build files using CMake. It is critical to build in **Release mode** to enable full compiler optimizations, making the solver run up to 100x faster:

```powershell
cmake -B build -DCMAKE_BUILD_TYPE=Release -G "MinGW Makefiles"
```
*(If you are using Visual Studio on Windows instead of MinGW, you can omit `-G "MinGW Makefiles"`).*

### 2. Compile the Executable
Build the project using the configured directory:

```powershell
cmake --build build
```

---

## 🏃 Running the Solver

Once compiled successfully, run the executable:

```powershell
.\build\rubiks_cube_solver.exe
```

### What to Expect in the Output:
The program will randomly scramble a Rubik's Cube with 13 moves, display the layout, load the pattern database, and solve the cube:

1. **Scramble Moves:** The random sequence of moves performed to shuffle the cube.
2. **Layouts:** Planar face representation of the cube before and after solving.
3. **Solution Moves:** The optimal sequence of moves calculated by the solver to solve the cube.

---

## 💡 Regenerating the Database

The project includes a precomputed corner pattern database (`cornerDepth5V1.txt`) inside the `Databases/` folder. If you ever delete this file, you can regenerate it by uncommenting the following lines in `main.cpp`:

```cpp
// Code to create Corner Database
CornerDBMaker dbMaker(fileName, 0x99);
dbMaker.bfsAndStore();
```
*Note: Generating the database from scratch takes about 5 to 15 minutes. Once generated, loading it takes less than 0.5 seconds.*