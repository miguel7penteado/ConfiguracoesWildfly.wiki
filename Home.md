Welcome to the ConfiguracoesWildfly wiki!

# 0 - Infraestructure:

## 0.1 - Add 64 GB of Swap

fallocate -l 64G /mnt/64GB.swap
dd if=/dev/zero of=/mnt/64GB.swap bs=1024 count=67107840 
mkswap 64GB.swap 
swapon 64GB.swap 


