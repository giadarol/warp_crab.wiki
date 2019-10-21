```
cd /home/giadarol/Desktop/20191021_full_test_warp
 1997  wget https://repo.anaconda.com/miniconda/Miniconda2-latest-MacOSX-x86_64.sh
 1998  pwd
 1999  bash https://repo.anaconda.com/miniconda/Miniconda2-latest-MacOSX-x86_64.sh
 2000  bash Miniconda2-latest-MacOSX-x86_64.sh 
 2001  bash https://repo.anaconda.com/miniconda/https://repo.anaconda.com/miniconda/Miniconda2-latest-Linux-x86_64.sh
 2002  bash https://repo.anaconda.com/miniconda/Miniconda2-latest-Linux-x86_64.sh
 2003  wget https://repo.anaconda.com/miniconda/Miniconda2-latest-Linux-x86_64.sh
 2004  bash Miniconda2-latest-Linux-x86_64.sh 
 2005  . miniconda2/bin/activate 
 2006  pip install numpy scipy matplotlib ipython cython h5py
 2007  pip install forthon
 2008  pip install picmistandard
 2009  git clone https://github.com/giadarol/warp
 2010  cd warp
 2011  ls
 2012  cd pywarp90/
 2013  ls
 2014  make install
 2015  cd warp_crab
 2016  cd ../../
 2017  git clone https://github.com/giadarol/warp_crab
 2018  cd warp
 2019  cd ..
 2020  cd warp_crab/
 2021  ls
 2022  python par_LHC_dipole
 2023  python par_LHC_dipole.py 
 2024  pip uninstall matplotlib
 2025  pip install matplotlib=2.0.2
 2026  pip install matplotlib==2.0.2
 2027  python par_LHC_dipole.py 
 2028  pip install mpi4py
 2029  python par_LHC_dipole.py 
 2030  cd ..
 2031  cp -r ../20191017_Warp/posinst/ .
 2032  cd posinst/
 2033  ls
 2034  cd pywrapper/
 2035  make installpy
 2036  cd ..
 2037  make installpy
 2038  cd ../warp/pywarp90/
 2039  make install
 2040  cd ..
 2041  cd warp_test/
 2042  ls
 2043  cd ..
 2044  cd warp_crab/
 2045  python par_LHC_dipole.py 
 2046  mkdir images2
 2047  python par_LHC_dipole.py 
 2048  cd ..
 2049  git clone https://github.com/pycomplete/PyECLOUD
 2050  git clone https://github.com/pycomplete/PyPIC
 2051  which python
 2052  cd PyECLOUD
 2053  ./setup_pyecloud 
 2054  cd ..
 2055  cd PyPIC
 2056  mzke
 2057  make
 2058  cd ..
 2059  ls
 2060  cd warp_crab/
 2061  python par_LHC_dipole.py 
 2062  export PYTHONPATH=../
 2063  python par_LHC_dipole_pyecloud.py 
 2064  cd ..
 2065  cd warp
 2066  git checkout SecondariesPyECLOUD 
 2067  cd ..
 2068  cd warp/pywarp90/
 2069  make install
 2070  cd ..
 2071  cd warp_crab/
 2072  python par_LHC_dipole_pyecloud.py 
```
