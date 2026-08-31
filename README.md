# Print Natural Numbers

A simple C++ program to print natural numbers from 1 to 10 using a `while` loop and `printf`.

## Code

```cpp
#include <cstdio>

int main() {
    int i = 1;
    while (i <= 10) {
        printf("%d\n", i);
        i++;
    }

    return 0;
}
```

## How to Compile & Run

### 1. Compile
```bash
g++ -std=c++17 main.cpp -o main
```

### 2. Run
```bash
./main
```

## Output
```text
1
2
3
4
5
6
7
8
9
10
```