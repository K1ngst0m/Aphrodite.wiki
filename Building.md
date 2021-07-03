# Building

- Ensure that all dependencies above are set up correctly
- Clone repository and create build directory
  ```shell
  $ cd Aphrodite
  $ mkdir build && cd build
  ```
- Build with CMake
  - Runtime Lib only
  ```shell
  $ cmake ../ && cmake --build . --target Aphrodite-Runtime #-jx
  ```
  - Runtime Lib && Editor
  ```shell
  $ cmake ../ && cmake --build . -- target Aphrodite-Editor #-jx
  ```