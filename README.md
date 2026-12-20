# `bits/stdc++.h` for macOS

Enable `#include <bits/stdc++.h>` on macOS using the native Apple Clang compiler, without installing GCC or switching your existing development environment.

![Platform](https://img.shields.io/badge/Platform-macOS-black?logo=apple)
![Compiler](https://img.shields.io/badge/Compiler-Clang-blue)
![Language](https://img.shields.io/badge/Language-C++-00599C?logo=cplusplus)
![Shell](https://img.shields.io/badge/Script-Bash-4EAA25?logo=gnubash)

## The Problem

If you are a competitive programmer using macOS, you have probably encountered the following error:

```text
fatal error: 'bits/stdc++.h' file not found
```

The `bits/stdc++.h` header is a non-standard convenience header provided by GCC's libstdc++ library. macOS uses Apple Clang with libc++, which does not provide this header by default.

This repository solves that problem by creating a compatibility header inside the active macOS SDK, allowing you to use your existing competitive programming templates with Apple Clang.

## Features

- Automatic detection of the active macOS SDK.
- No separate GCC installation required.
- No changes to VS Code compiler configurations required when using the active SDK.
- Includes commonly used C++ standard library headers.
- Conditional header inclusion from C++98 through C++23.
- Uses `__has_include` for newer headers to improve compatibility across SDK versions.
- Compatible in principle with both Apple Silicon and Intel-based Macs.
- Simple, repeatable installation.

## Benefits for Competitive Programming

Competitive programmers frequently use:

```cpp
#include <bits/stdc++.h>
using namespace std;
```

Instead of manually including individual headers:

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <map>
#include <set>
#include <queue>
#include <stack>
#include <numeric>
#include <cmath>
```

This setup allows you to:

- Reuse your existing competitive programming templates.
- Reduce repetitive header declarations.
- Maintain consistent code between your local environment and GCC-based online judges.
- Practice problems from Codeforces, CodeChef, LeetCode and other platforms.
- Continue using the native macOS compiler and development tools.

## Prerequisites

- macOS
- Xcode Command Line Tools
- Administrator privileges

To install Xcode Command Line Tools, open Terminal and run:

```bash
xcode-select --install
```

Verify your compiler installation:

```bash
clang++ --version
```

## Installation

### Step 1: Clone the repository

Open Terminal and run:

```bash
git clone https://github.com/CSS270208/all-header-setup-for-clang-compiler.git
```

### Step 2: Navigate to the repository

```bash
cd all-header-setup-for-clang-compiler
```

### Step 3: Make the script executable

```bash
chmod +x setup_stdcpp.sh
```

### Step 4: Run the script

```bash
./setup_stdcpp.sh
```

Enter your macOS administrator password when prompted.

Your password will not appear on the screen while typing. This is normal Terminal behaviour.

Upon successful installation, you should see:

```text
stdc++.h created successfully!

Keep this script, as you may need to run it again after a macOS update.

Made by: Chandra Shekhar Singhal
```

## Verify Installation

Create a file named `test.cpp`:

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    vector<int> v = {5, 3, 1, 4, 2};

    sort(v.begin(), v.end());

    for (int x : v)
        cout << x << " ";

    cout << endl;
    return 0;
}
```

Compile the program:

```bash
clang++ -std=c++17 test.cpp -o test
```

Run the executable:

```bash
./test
```

Expected output:

```text
1 2 3 4 5
```

If the program compiles and produces the expected output, the installation is successful.

## How It Works

The script performs the following operations:

1. Verifies that the operating system is macOS.
2. Detects the active macOS SDK using `xcrun`.
3. Validates the SDK include directory.
4. Creates a `bits` directory inside the SDK include directory.
5. Generates a custom `stdc++.h` compatibility header.
6. Conditionally includes standard library headers based on the selected C++ standard and header availability.

The generated header is installed at:

```text
<macOS SDK>/usr/include/bits/stdc++.h
```

To locate your active SDK, run:

```bash
xcrun --sdk macosx --show-sdk-path
```

## Troubleshooting

### Permission denied while executing the script

```bash
chmod +x setup_stdcpp.sh
```

### Xcode Command Line Tools not found

```bash
xcode-select --install
```

### Header not found after a macOS or Xcode update

System and SDK updates may replace the modified SDK directory.

Simply run the installation script again:

```bash
./setup_stdcpp.sh
```

## Important Notes

- This script modifies the active macOS SDK and requires administrator privileges.
- Running the script again overwrites the previously installed `bits/stdc++.h` header.
- This is a compatibility header, not an exact copy of GCC's implementation.
- Installing this header does not add GCC-specific extensions such as Policy-Based Data Structures (PBDS).
- Including numerous headers can increase compilation time.
- For production-grade C++ projects, explicitly including the required standard headers is recommended.

## Contributing

Contributions, bug reports and compatibility improvements are welcome.

If you encounter an issue, please include your macOS version, compiler version and the relevant error message when opening a GitHub issue.

## Author

**Chandra Shekhar Singhal**

Computer Science and Engineering · IIIT Nagpur

[GitHub](https://github.com/CSS270208) · [LinkedIn](https://www.linkedin.com/in/css270208/)

---

If this repository helped simplify your competitive programming setup, consider giving it a star.
