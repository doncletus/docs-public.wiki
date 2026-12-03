# User configurations

## Set `bash` as default prompt
At the end of your `~/.bash_profile` file add:
```bash
/bin/bash
```
Run a new prompt with `bash` or restart your prompt.

## Settings for `vi`
Edit the vi config file (`~/.vimrc`) and paste the following:
```
colorscheme morning

set tabstop     =4
set softtabstop =4
set shiftwidth  =4
set expandtab

filetype indent on
filetype plugin indent on
```

## Create Python virtual environment
Create a virtual environment in your home (call it ".venv"). It must be python 3.8 otherwise you get issues with the installation of Pillow
```
virtualenv -p /usr/bin/python3.8 ~/.venv 
# Activate it and double-check
source ~/.venv/bin/activate
echo $VIRTUAL_ENV
```