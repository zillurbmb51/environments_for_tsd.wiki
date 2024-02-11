Welcome to the environments_for_tsd wiki!

#1. Creating jupyter notebook environment for p2521

`conda create -n python_jupyter_p2521 python=3.9.6 pandas=2.2.0 numpy=1.26.0 matplotlib scipy jupyter statsmodels numdifftools seaborn -c conda-forge`

`conda pack -n python_jupyter_p2521 -o python_jupyter_p2521.tar.gz`

#Upload the .tar.gz file to tsd p2521

`mkdir -p python_jupyter_p2521`

`tar -zxf python_jupyter_p2521.tar.gz -C python_jupyter_p2521`

`source python_jupyter_p2521/bin/activate`

`conda-unpack`

#To deactivate

`source deactivate`