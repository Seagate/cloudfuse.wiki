# Linux
### 1. Install latest version of Go
Follow [this](https://go.dev/doc/install) installation from Go.

### 2. Clone the GitHub repository
```
git clone https://github.com/Seagate/cloudfuse/
cd cloudfuse
git checkout -b main origin/main
```
If you do not have git, install git via `sudo apt-get install git`

### 3. Install Dependencies
#### Ubuntu 18.04 / Ubuntu 20.04 / Ubuntu 22.04
```
sudo apt-get install libfuse-dev
```

### 4. Build
Run the build script located in the root folder of the repository.
#### Ubuntu 18.04 / Ubuntu 20.04 / Ubuntu 22.04
```
./build.sh
```
If you would also like to build the health monitor binary, run the following command
#### Ubuntu 18.04 / Ubuntu 20.04 / Ubuntu 22.04
```
./build.sh health
```

This should produce a binary called "cloudfuse" which you can run on the terminal.

# Windows
### 1. Install latest version of Go
Follow [this](https://go.dev/doc/install) installation from Go.

### 2. Clone the GitHub repository
Using git bash on Windows
```
git clone https://github.com/Seagate/cloudfuse/
cd cloudfuse
git checkout -b main origin/main
```
If you do not have git, install git from [here](https://gitforwindows.org/).

### 3. Install WinFSP
Follow [this](https://winfsp.dev/rel/) to install WinFSP.

### 4. Build
Run the build script located in the root folder of the repository using git bash.
```
./build.sh
```
If you would also like to build the health monitor binary, run the following command
```
./build.sh health
```

This should produce an executable called "cloudfuse.exe" which you can run on the terminal.