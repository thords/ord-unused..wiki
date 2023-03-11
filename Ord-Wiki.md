#### error: Manual upgrade required. Expected file format version 109, but file is version 107
[mac ord index issue](https://github.com/casey/ord/issues/1623#issuecomment-1452599236)
### [bidcoin core download page!](https://bitcoincore.org/en/download/)
[teaweb](https://teaos.cn/) used for reverse proxy: bitcoind rpc port **80**
## regtest docker build
docker:
```
sudo snap install docker
sudo docker run hello-world
```
MEMPOOL_BACKEND:
```
sudo docker pull blockstream/esplora
sudo docker run -p 50001:50001 -p 8094:80 \
           --volume $PWD/data_bitcoin_regtest:/data \
           --rm -i -t blockstream/esplora \
           bash -c "/srv/explorer/run.sh bitcoin-regtest explorer"
```