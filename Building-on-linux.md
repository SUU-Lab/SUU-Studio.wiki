# Pre-requisites

```sh
$ [sudo] apt-get install git
$ [sudo] apt-get install build-essential autoconf libtool pkg-config
$ [sudo] apt-get install cmake
$ [sudo] apt-get install libx11-dev
```

# Clone the repository
Before building, you need to clone the SUU-Studio github repository. Use following commands to clone the SUU-Studio repository.

```sh
$ git clone https://github.com/SUU-Lab/SUU-Studio.git
```

# Build and install dependencies
After clone, build and install third-party libaries and tools for SUU-Studio's dependencies. Use following commands to build and install the third-party components.

Give `setup-linux.sh` execute permission. Then, run `setup-linux.sh`.
```sh
$ cd SUU-Studio
$ chmod +x setup-linux.sh
$ ./setup-linux.sh
```
