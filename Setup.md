- Ensure that all dependencies above are set up correctly

- Clone repository and create build directory
  ```shell
  $ git clone https://github.com/npchitman/Aphrodite
  $ cd Aphrodite/scripts
  $ chmod +x setup.sh && ./setup.sh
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