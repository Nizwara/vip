☘ SUPPORT OS ☘  
  
➽ Debian 10/11 (recommended)   
➽ Ubuntu 20.04   

⚡️ INSTALASI ⚡️     

❏ STEP 1 :    
```
apt-get update && apt-get upgrade -y && apt dist-upgrade -y && update-grub
```

❏ STEP 2 :    
```
apt install curl jq wget screen build-essential -y && reboot
```

❏ STEP 3:    
➽ Pastikan anda sudah login sebagai root :    
```
apt install tmux -y && wget -O setup.sh https://raw.githubusercontent.com/Nizwara/vip/main/setup.sh && chmod +x setup.sh && tmux new-session -d -s killer './setup.sh' && tmux attach -t killer
```
OR
```
apt install -y bzip2 gzip coreutils screen curl && wget https://raw.githubusercontent.com/Nizwara/vip/main/setup.sh && chmod +x setup.sh && ./setup.sh
```

❏ STEP 4 :     
➽ If during the installation connection was lost, login to the vps again and run the command ☞shell
```
tmux attach -t killer
```
OR
```
tmux attach-session -t xn
```

