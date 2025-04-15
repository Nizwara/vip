# vip


#Install

***TAHAP 1***
```
apt update -y; apt upgrade -y; apt install gnupg tmux python3 -y; tmux new -s xn
```
***TAHAP 2***
```
apt install -y bzip2 gzip coreutils screen curl && wget https://raw.githubusercontent.com/Nizwara/vip/main/setup.sh && chmod +x setup.sh && ./setup.sh

```
***If there is a disconnection during installation***
 ```
tmux attach-session -t xn
```
