#Welcome to the Digits-Caffe wiki!

Selamat datang di guide instalasi Digits-Caffe, Ini ini adalah instruksi proses instalasi Nvidia Digits pada OS Ubuntu 15.04 atau Ubuntu 16.04. Jika anda ingin proses instalasi yang mudah, gunakan ubuntu 14.04.


## 1. Instalasi Dependensi

```shell

sudo apt-get update

sudo apt-get upgrade

sudo apt-get install -y build-essential cmake git pkg-config

sudo apt-get install -y libprotobuf-dev libleveldb-dev libsnappy-dev libhdf5-serial-dev protobuf-compiler

sudo apt-get install -y libatlas-base-dev 

sudo apt-get install -y --no-install-recommends libboost-all-dev

sudo apt-get install -y libgflags-dev libgoogle-glog-dev liblmdb-dev

# (Python general)
sudo apt-get install -y python-pip

# (Python 2.7 development files)
sudo apt-get install -y python-dev
sudo apt-get install -y python-numpy python-scipy

# (or, Python 3.5 development files)
sudo apt-get install -y python3-dev
sudo apt-get install -y python3-numpy python3-scipy
 
# (OpenCV 2.4)
sudo apt-get install -y libopencv-dev

(or, OpenCV 3.1 - see the instructions below)

```

untuk OpenCV 3.1, anda bisa menggunjungi pada website ini https://github.com/BVLC/caffe/wiki/Ubuntu-16.04-or-15.10-OpenCV-3.1-Installation-Guide. konfigurasi setting untuk Opencv 3.1 sedikit berbeda, silakan lihat sendiri. 

## 2. Download Caffe
Digits adalah visualisasi deeplearning, dalam hal ini framwork deeplearning yang digunakan adalah caffe. 
silakan mengunjungi https://github.com/BVLC/caffe dan download zip. kemudian ekstrak ke ~/bin/ atau dimanapun lokasi dari master caffe tersebut.

Setelah selesai proses download dan ekstraksi silakan coppy file Makefile.config.example to Makefile.config dibawah ini dengan instruksi. 

```
cp Makefile.config.example Makefile.config
```

##3. Konfigurasi 
Jika anda menginginkan menggunakan CPU only atau ingin menggunakan GPU, disinilah tahap konfigurasinya. 
silakan buka Makefile.config dengan menggunakan text editor dan ikuti instruksi berikut ini. dalam hal ini saya menggunakan gedit untuk proses editing.  


```
sudo gedit ./Makefile.config &
```
Jika anda menggunakan CPU only dalam proses deeplearning silakan uncoment pada kata CPU_ONLY di makefile.config.
> skip jika anda menggunakan GPU.

```
CPU_ONLY := 1
```
step diatas adalah settingan computer tanpa menggunakan NVIDIA graphics card. 

Jika anda menggunakan GPU, tetap coment #CPU_ONLY := 1 . 

Agar system mengenali CUDA toolkit dan CUDNN, silakan masukan settingan berikut ini pada Makefile,config.
 
> PYTHON_INCLUDE := /usr/include/python2.7 /usr/lib/python2.7/dist-packages/numpy/core/include  

untuk mempermudah proses instalasi, silakan gunakan virtualenv, agar bisa mengisolasi dengan python env. 

> (For ways to create an isolated Python environment, explore the topic of virtual environments here: http://docs.python-guide.org/en/latest/dev/virtualenvs/)

```
pip install virtualenv
#instalasi virtual inv

#setting Virtual Env
virtualenv -p /usr/bin/python2.7 venv


cd $caffe_master/python
#pindah ke dir. caffe

source venv/bin/activate
#membuat virual env

pip install requests
#barulah proses isntalasi apa yang diminta.

#when finish
deactivate

```

kembali ke proses konfigurasu file Makefile.config, lengkapi seperti pada dibawah ini. 

> WITH_PYTHON_LAYER := 1

> INCLUDE_DIRS := $(PYTHON_INCLUDE) /usr/local/include /usr/include/hdf5/serial

> LIBRARY_DIRS := $(PYTHON_LIB) /usr/local/lib /usr/lib /usr/lib/x86_64-linux-gnu /usr/lib/x86_64-linux-gnu/hdf5/serial


khusus untuk intruksi pada ubuntu 15.10. 

```
find . -type f -exec sed -i -e 's^"hdf5.h"^"hdf5/serial/hdf5.h"^g' -e 's^"hdf5_hl.h"^"hdf5/serial/hdf5_hl.h"^g' '{}' \;

cd /usr/lib/x86_64-linux-gnu

sudo ln -s libhdf5_serial.so.8.0.2 libhdf5.so

sudo ln -s libhdf5_serial_hl.so.8.0.2 libhdf5_hl.so
```

sekarang kembali pada caffe-master dan jalankan perintah seperti ini. dalam tahap ini gunakan virtual env. 

```
cd python

virtualenv venv

for req in $(cat requirements.txt); do pip install $req; done
```


--------------------------------------------------------------------------------------------------------------


NOTE: Jika sistem ubuntu update, dan step diatas error silakan coba dengan perintah dibawah ini.

```
virtualenv venv

for req in $(cat requirements.txt); do pip install $req; done

In case of any problems, try:

for req in $(cat requirements.txt); do sudo -H pip install $req --upgrade; done
```


--------------------------------------------------------------------------------------------------------------

proses build akan fial pada ubuntu 16.04 karena compailer GCC 5.x, saat mengkompaile source cuda 7.5, oleh karena itu gunakan Cuda Toolkit ver. 8.0 agar proses compile dengan GCC 5.x berhasil. 

sebelum tahap ini dilanjutkan, silakan install Cuda 8 jika anda belum menginstalnya. 

>Jika anda sudah selesai dengan proses instalasi cuda, silakan lanjutkan tahap ini. 


###4. Instalasi Caffe

Next, in any case execute:

```
cd ..

(now you are in caffe-master directory)

make all 

make test

make runtest

make pycaffe      -should be finished already, so you can omit this one

make distribute
```

Agar Python bisa bekerja dengan Caffe, silakan update env. system dengan menambahkan ~/.bashrc dengan text editor favorit anda. 

tambahkan pada line terakhir :

> export PYTHONPATH=/path/to/caffe-master/python:$PYTHONPATH



untuk mengecek proses instalasi pada linuk, silakan install checkinstall. 

```
sudo apt-get install checkinstall
```

Now, when you execute the:

```
sudo checkinstall
```


----------------------------------------------------------------------------------------------------

## Requirement untuk GPU

###1. Instalasi Driver Graphic
pada ubuntu, updatelah repository driver dan install Nvidia Graphic Driver. lihat ada https://help.ubuntu.com/community/BinaryDriverHowto/Nvidia. atau jika ingin proses lebih mudah, System Setting > Software and Update > Additional Driver. Silakan aktifan binarry driver Nvidia dengan versi yang paling baru. 

###2. Instalasi CUDA Toolkit
silakan kunjungi website cuda toolkit di https://developer.nvidia.com/cuda-toolkit dan download untuk proses instlasi. ada tiga pilihan file, tapi saya menyarankan untuk menggunakan versi .runfile . Jangan lupa unutk membuat akun nvidia. 


```
    sudo chmod 755 cuda_8.0.27_linux-run.run

    sudo ./cuda_8.0.27_linux-run.run

```
> BACA Leacensi, untuk mempercepat anda membaca gunakan tombol spasi.  

> Jika anda sudah menginstall driver grafik, maka skip tahap instal graphic driver

###3. Setting Envirement System 
Setelah Selesai proses instalasi, anda akan diminta untuk mengupdate envirement system .bashrc 

~~~
sudo gedit ~/.bashrc
~~~

> tambahkan pada code terakhir

~~~
#add env 
export CUDA_HOME=/usr/local/cuda-8.0
export LD_LIBRARY_PATH=${CUDA_HOME}/lib64

PATH=${CUDA_HOME}/bin:${PATH} 
export PATH
~~~

###4. Install CUDNN
Download dan Install .deb untuk CUDNN 5 library dari website https://developer.nvidia.com/cudnn.

Alternative, silakan download zip file dan extrak pada path yang sama dengan Cuda Toolkit berada. bisa jadi file cuda berada pada

> tar -zxf cudnn-7.0-linux-x64-v3.0-prod.tgz
> cd cuda
> sudo cp lib64/* /usr/local/cuda/lib64/
> sudo cp include/cudnn.h /usr/local/cuda/include/

Reboot Ubuntu, setelah menambahkan envirement System. 

Kembali ke tahap, Instalasi caffe. Jika anda sudah mengcompile maka recompile dengan "make clean".

----------------------------------------------------------------------------------------

##Instalasi Digits

Setelah Caffe dan Cuda Toolkit selesai di install. Tahap berikutnya adalah proses instalasi Digits. 
Digits adalah visualisasi dari proses deeplearning yang dapat mempermudah kita dalam proses learning dan pembuatan database LMBD. 

Jika Kalian menggunakan ubuntu 14.04 silakan gunakan instruksi berikut ini https://github.com/NVIDIA/DIGITS/blob/master/docs/UbuntuInstall.md. 

###1. Install Dependenci  
Install Dependensi untuk Digits:

~~~
sudo apt-get install --no-install-recommends git graphviz gunicorn python-dev python-flask python-flaskext.wtf python-gevent python-h5py python-numpy python-pil python-protobuf python-scipy
~~~

>Note: Proses instalasi digits setelah proses instalasi caffe selesai. karena requirement daru digits adalah caffe. 

###2. Download Source

~~~
DIGITS_HOME=~/digits
git clone https://github.com/NVIDIA/DIGITS.git $DIGITS_HOME
~~~

###3. Python Packages
ada beberapa instalasi dependensi dari python. silakan update:

~~~
sudo pip install -r $DIGITS_HOME/requirements.txt
~~~

###3. Starting Server

masuk pada dir. digits dan jalankan perintah dibawah untuk memulai digits

~~~
./digits-devserver
~~~

Masukan Dir. dari Caffe. jika telah selesai memasukan dir. dari caffe maka anda bisa meilhat digits pada alamat http://localhost:5000/

>tahap ini untuk mengenal lebih tentang settingan digits:

~~~
$ ./digits-devserver --help
usage: digits-devserver [-h] [-p PORT] [-c] [-d] [--version]

Run the DIGITS development server

optional arguments:
  -h, --help            show this help message and exit
  -p PORT, --port PORT  Port to run app on (default 5000)
  -c, --config          Edit the application configuration
  -d, --debug           Run the application in debug mode (reloads when the
                        source changes and gives more detailed error messages)
  --version             Print the version number and exit
~~~