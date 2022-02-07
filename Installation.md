- Jupyter supports python3-pip

- So to install might need to use `python3 -m pip install jupyterlab`

- If bash says `bash: jupyter: command not found` after installing using python3-pip, then need to update the PATH variable. Use the following code.

    `export PATH=$PATH:~/.local/bin`

- _This will only work for the current sessions. For it to work for future sessions add the above command at the end of `~/.bashrc`_

Ref:-https://stackoverflow.com/questions/35313876/after-installing-with-pip-jupyter-command-not-found