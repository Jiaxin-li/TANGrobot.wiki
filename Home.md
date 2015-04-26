Welcome to the TANGrobot wiki!
# Compiling
Download and install Ubuntu (in this case 14.04 LTS) and install its latest package updates:

   $sudo apt-get update
   $sudo apt-get upgrade
   $sudo apt-get dist-upgrade

   $sudo apt-get install dkms
  
Install development packages for sources:

   $sudo apt-get install build-essential cmake git
   
Install development packages for hesperia sources:

   $sudo apt-get install libcv-dev libhighgui-dev freeglut3 libqt4-dev libqwt5-qt4-dev libqwt5-qt4 libqt4-opengl-dev freeglut3-dev qt4-dev-tools libboost-dev libopencv-photo-dev libopencv-contrib-dev
   
Install development packages for host-tools sources:

   $sudo apt-get install libusb-dev
   
Install development packages for DataStructureGenerator sources:

   $sudo apt-get install ant openjdk-7-jdk
   
Clean up installation:

   $sudo apt-get clean
   $sudo apt-get autoremove
  
Create the target directory /opt/odv and make it writeable:

   $sudo mkdir /opt/odv
   $sudo chown YOUR_USER:YOUR_GROUP /opt/odv
  
Note: YOUR_USER:YOUR_GROUP are the same as your Ubuntu user-name.
Clone the OpenDaVINCI git repository:

   $git clone https://github.com/Jiaxin-li/TANGrobot.git
  
Change your source folder and create a build directory:

   $cd OpenDaVINCI-msv && ./generateDataStructures.sh && mkdir build
  
Use cmake to create the build scripts for your build folder:

   $cd build && cmake -D CMAKE_INSTALL_PREFIX=/opt/odv ..
  
Hereby, /opt/odv is the final install folder. By using cmake, you can also generate the necessary project description files for your favorite IDE (like Eclipse CDT, Visual Studio, ...).
Build the OpenDaVINCI sources:

   $make all
  
Run the tests for OpenDaVINCI (Attention! That takes a couple of minutes!):

   $make test
  
Install the binaries, libraries, and header files to /opt/odv:

   $make install

# Running
manually