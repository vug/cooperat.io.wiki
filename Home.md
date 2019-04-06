- file:///C:/Users/veliu/Documents/repos/cooperat-io/client.html

Command to list the nicknames of players:

```
cat main.log | sed -rn "s/.*, (\w+) .*/\1/p" | sort | uniq | less
```

# Installation on server

```
# connect to my server from desktop/laptop
ssh ugur_ec2
# Update package list
sudo apt update
sudo apt install software-properties-common
# Add repository from where to pull Python 3.7 binary
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt update

# Install Python 3.7
sudo apt install python3.7 python3.7-venv
# now `python3.7` should run Python3.
# Create Python virtual environment for the project
mkdir ~/envs  # if not exists
python3.7 -m venv ~/envs/cooperatio
source ~/envs/cooperatio/bin/activate
# test existence of pip in new environment
which pip  # returned `/home/ubuntu/envs/cooperatio/bin/pip`
sudo pip3 install --upgrade pip
# install the only requirement
sudo pip install websockets  # I shouldn't have to need `sudo` here >:(

cd ~
git clone https://github.com/vug/cooperat.io.git
cd cooperat.io
source ~/envs/cooperatio/bin/activate
python server.py
```

# Nginx stuff

```
# Create/Edit conf
sudo vim /etc/nginx/sites-available/cooperatio
# Create soft link (once)
sudo ln -s /etc/nginx/sites-available/cooperatio /etc/nginx/sites-enabled/cooperatio
# test conf
sudo nginx -t
# restart nginx 
sudo systemctl restart nginx
```

# Documentation
- [asyncio — Asynchronous I/O — Python 3\.7\.2 documentation](https://docs.python.org/3/library/asyncio.html)
- [Canvas API \- Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
- https://websockets.readthedocs.io

# To Read
Game Design
- [Game Design Patterns for Building Friendships \- YouTube](https://www.youtube.com/watch?v=voz6S7ryWC0&t=1s)
- [Making Your First Game: Minimum Viable Product \- Scope Small, Start Right \- Extra Credits \- YouTube](https://www.youtube.com/watch?v=UvCri1tqIxQ&t=5s)
WebSockets
- https://websockets.readthedocs.io/en/stable/intro.html#common-patterns
- [Debugging](https://websockets.readthedocs.io/en/stable/cheatsheet.html#debugging) Websockets via `logging`
  - Similarly, Debugging Asyncio via [Logging](https://docs.python.org/3/library/asyncio-dev.html#logging)
- [Socket Programming in Python \(Guide\) – Real Python](https://realpython.com/python-sockets/)
Async
- [Async IO in Python: A Complete Walkthrough – Real Python](https://realpython.com/async-io-python/)
- [A guide to asynchronous programming in Python with asyncio](https://medium.freecodecamp.org/a-guide-to-asynchronous-programming-in-python-with-asyncio-232e2afa44f6)
- [Async IO in Python: A Complete Walkthrough – Real Python](https://realpython.com/async-io-python/#the-asyncio-package-and-asyncawait)
- [Python & Async Simplified \- Aeracode](https://www.aeracode.org/2018/02/19/python-async-simplified/)
- [Speed Up Your Python Program With Concurrency – Real Python](https://realpython.com/python-concurrency/)
# Log
- [ghost game ideas \- Google Docs](https://docs.google.com/document/d/1pcrPPAYuagr_yE4qWUmNq_vzWkgZFTLN5CceGVt-Sj8/edit?ts=5c88810f#heading=h.lm4jmfli1p9j)
- [WebSocket proxying](http://nginx.org/en/docs/http/websocket.html)
- [How To Upgrade to Ubuntu 16\.04 LTS \| DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-upgrade-to-ubuntu-16-04-lts)
- [Yury Selivanov \- Asyncio in Python 3.7 and 3.8 \- YouTube](https://www.youtube.com/watch?v=ReXxO_azV-w)
- Upgrade main conda environment from 3.6 to 3.7: `conda install python=3.7`
  - [Python 3\.7 Package Build Out & Miniconda Release \- Anaconda](https://www.anaconda.com/python-3-7-package-build-out-miniconda-release/)
- [How to commit? · Issue \#375 · eamodio/vscode\-gitlens](https://github.com/eamodio/vscode-gitlens/issues/375) GitLens extension does not have commit. :-) Use default, included "Source Control" panel for commits.
- [Specific linters](https://code.visualstudio.com/docs/python/linting#_specific-linters) Find flake8 settings to increase line length limit.
- [black not producing flake8 compatible code · Issue \#113 · ambv/black](https://github.com/ambv/black/issues/113) black allows longer lines than flake8 expects.
- [Passing additional arguments to the connection handler](https://websockets.readthedocs.io/en/stable/cheatsheet.html#passing-additional-arguments-to-the-connection-handler) (original documentation)
  - [How to pass additional args to server function in Basic example file? · Issue \#271 · aaugustin/websockets](https://github.com/aaugustin/websockets/issues/271)
- [Python3, Using some shared state in 2 async methods \- Addshore](https://addshore.com/2018/06/python3-using-some-shared-state-in-2-async-methods/)