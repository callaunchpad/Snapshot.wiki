1. Go to CSUA, get your login and password.
2. Do any setup/config to make login easy.

Now

1. `ssh -A` to CSUA and pull the GitHub repo.
2. `jupyter notebook --no-browser --port 8888`
3. On your local computer, do `ssh -N -L 8888:localhost:8888 yourlogin@latte.csua.berkeley.edu`
4. Open localhost:8888 in browser
5. Run code with gpu!