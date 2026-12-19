
## Build Isaac Sim

https://github.com/isaac-sim/IsaacSim

```bash
# Register GCC 13 and GCC 11 with update-alternatives
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-13 130 --slave /usr/bin/g++ g++ /usr/bin/g++-13
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-11 110 --slave /usr/bin/g++ g++ /usr/bin/g++-11

# Switch the default to GCC 11
sudo update-alternatives --set gcc /usr/bin/gcc-11

# Use Python 3.12—specifically, let packman use its own bundled Python 3.12.13 (3.12.13-nv6-manylinux_2_35-x86_64) while building from source, rather than an active Conda/venv or system Python.
deactivate
unset PYTHONHOME PYTHONPATH LD_LIBRARY_PATH LD_PRELOAD
./build.sh

# Reset default gcc-13
sudo update-alternatives --set gcc /usr/bin/gcc-13

# Build pip packages
./repo.sh python_package --create
./repo.sh comment_archive_deps
./repo.sh python_package --wheel

# install wheel
source .venv/bin/activate
# opencv-python-headless-noffmpeg only has an empty placeholder (0.0.0a0), while the actual wheel (4.14.0.94rc4) is hosted on [https://pypi.nvidia.com](https://pypi.nvidia.com)
pip install isaacsim/_build/packages/dist/*.whl --extra-index-url https://pypi.nvidia.com
```


## Run Isaac Sim

```bash
cd _build/linux-x86_64/release
./isaac-sim.sh
```