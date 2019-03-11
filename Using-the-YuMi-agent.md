The YuMi agent requires the following Python packages:
- `PyKDL`
- `urdf-parser-py`

PyKDL must be installed in a non-standard way so that it's compatible with Python 3:

```bash
git clone git@github.com:orocos/orocos_kinematics_dynamics.git
cd orocos_kinematics_dynamics

cd orocos_kdl
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
make -j4
sudo make install

cd ../../python_orocos_kdl
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release -DPYTHON_VERSION=3 ..
make -j4

cp PyKDL.so /path/to/your_env/lib/python3.6/site-packages
```