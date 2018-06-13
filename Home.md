Welcome to the predict_future_sales wiki!

1. add below lines in ~/.bashrc

kpython(){
  docker run -v $PWD:/tmp/working -w=/tmp/working --rm -it kaggle/python python "$@"
}
ikpython() {
  docker run -v $PWD:/tmp/working -w=/tmp/working --rm -it kaggle/python ipython
}
kdocker() {
  docker run -itd --name kaggle-docker -v $PWD:/tmp/working -w=/tmp/working -p 50500:50500 kaggle/python
}
kjupyter() {
  docker exec kaggle-docker jupyter notebook --no-browser --ip="0.0.0.0" --notebook-dir=/tmp/working --port=50500 --allow-root
}
kbash() {
  docker exec -it kaggle-docker /bin/bash
}

2. apply .bashrc or relogin
. ~/.bashrc

3. run docker images 
# > kdocker

4. execute jupyter notebook
# > kjupyter