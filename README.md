# Loader Project

This project is a modern C++ loader implementing common loading techniques.

## Features
- Easy to use
- Support for C++17
- Examples of loading different data formats

## Requirements
- Visual Studio 2022
- CMake 3.18+

## Building
1. Clone the repository
2. Navigate to the project folder
3. Run `cmake .`
4. Open the generated .sln file in Visual Studio and build the project.

## Usage
```cpp
#include "loader.h"

int main() {
    Loader loader;
    loader.load("data.txt");
    return 0;
}
```
