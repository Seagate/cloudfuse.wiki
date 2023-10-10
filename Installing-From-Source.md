# Install from Source on Linux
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
If you would also like to build the health monitor binary, run the following command
```
./build.sh health
```
#### Ubuntu 18.04 / Ubuntu 20.04 / Ubuntu 22.04
```
./build.sh
```