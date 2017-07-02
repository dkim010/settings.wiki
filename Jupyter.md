* Configurations
  * `$ jupyter notebook --generate-config`
    * `~/.jupyter/jupyter_notebook_config.py`
```python
c.Notebook.ip = '*'
c.NotebookApp.notebook_dir = '...'
c.NotebookApp.open_browser = False
c.NotebookApp.password = 'sha1:...'
c.NotebookApp.port = ...
```

* Extensions
  * [jupyterthemes](https://github.com/dunovank/jupyter-themes)
    * `$ jt -t grade3 -fs 9 -f dejavu -cellw 1200 -lineh 120`
    * Screenshot
      * [[https://github.com/dkim010/settings/blob/master/images/jupyter-screenshot.jpg]]