# Code Safe

Code Safe is a small Windows desktop app about basic security. I built it to practise connecting **x86 Assembly (MASM)** with **C++**. The C++ side draws the window and handles the buttons, and the Assembly side does the actual logic.

## What it can do

- **Login screen** before you reach the dashboard
- **Encrypt and decrypt** text with a Caesar cipher (shift key 1 to 25, letters and digits)
- **Password checker** that calls a password strong if it has 8+ characters and at least 3 of these: uppercase, lowercase, digits, symbols
- **Secret code generator** for random 4 digit codes
- **Mini quiz** with 3 questions, 10 points each
- **Activity log** saved to `log.txt`

Demo login: `admin` / `1234`

## Files

| File | What is inside |
|------|----------------|
| `main.cpp` | Win32 GUI, events and file logging |
| `codesafe.asm` | Cipher, password check, code generator and quiz |

## How to run it

You need Windows, Visual Studio with the C++ workload, and the [Irvine32 library](http://asmirvine.com/).

1. Create an empty C++ project and add both source files.
2. Right click the project, open **Build Dependencies > Build Customizations** and tick **masm**.
3. Set the platform to **x86** (it will not build as x64).
4. Add your Irvine folder (usually `C:\Irvine`) to the MASM include paths and the linker library directories.
5. Add `Irvine32.lib` under **Linker > Input**.
6. Build and run.

## What I learned

- Calling Assembly procedures from C++ using the C calling convention
- Working with strings, loops and lookup tables at a low level
- Building a GUI with the plain Win32 API

## Note

This is a learning project. The Caesar cipher and hard coded login are not safe for real data, and `log.txt` stores the text you encrypt or decrypt.
