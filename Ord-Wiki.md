#### error: Manual upgrade required. Expected file format version 109, but file is version 107
[mac ord index issue](https://github.com/casey/ord/issues/1623#issuecomment-1452599236)

## bitcoind
- ord一次会消耗多个bitcoind的进程，即使改了bitcoin的rpc连接数也没用
- bitcoind在外网连接时需要配置`rpcbind=0.0.0.0`否则会连接不上，在配置`rpcallowip`就可以了

## file sync
`rsync -avz --progress /data/elrs/  /dat/elrs`
## ord
`tmux attach -t ssh`
### regtest
regtest: nohup ./ord_exe -r --index-sats --data-dir /mnt/disks/MOUNT_DIR/ord server --http-port 7003 &
### testnet
ord_exe -t --index-sats --data-dir /data/ord/data --cookie-file ~/.bitcoin/.cookie server --http-port 7003
### mainet
ord_exe --index-sats --data-dir /data/ord/data --cookie-file /data/ord/.cookie --height-limit 784430 server  --http-port 7003

ord_exe --data-dir /data/ord/data --cookie-file /data/ord/.cookie server --http-port 7003

rm /data/ord/data/index.redb

## teaweb
teaweb start
### regtest
mongod -f /home/cjf/mongodb/mongod.conf
### mainnet
mongod -f /etc/mongod.conf

```
processManagement:
--
  fork: true
net:
  bindIp: localhost
  port: 27017
storage:
  dbPath: /var/lib/mongo
systemLog:
  destination: file
  path: "/var/log/mongodb/mongod.log"
  logAppend: true
journal:
  enabled: true
```

### [bidcoin core download page!](https://bitcoincore.org/en/download/)
[teaweb](https://teaos.cn/) used for reverse proxy: bitcoind rpc port **80**
## regtest docker build
### docker:
```
sudo snap install docker
sudo docker run hello-world
```
### [electrs indexing](https://github.com/Blockstream/electrs):
electrs在首次index compacting的时候需要很大的内存(64g)及两倍的磁盘容量，并且中间可能会把bitcoind卡死。必须使用SSD,indexing时间约为3h。
```
cargo build -r --target x86_64-unknown-linux-musl --config target.x86_64-unknown-linux-musl.linker=\"x86_64-unknown-linux-musl-gcc\"
cd /home/cjf
nohup ./electrs -vvvv   --network regtest --cookie 'btc:AaAC6QHHktRkQuXBWWlkfyOGQX4SoY_M1XtkqB5uPrs=' --jsonrpc-import &
electrs -vvvv --cookie 'btc:AaAC6QHHktRkQuXBWWlkfyOGQX4SoY_M1XtkqB5uPrs=' --db-dir /data/elrs/db --jsonrpc-import 
```
> src/rest.rs
CHAIN_TXS_PER_PAGE MAX_MEMPOOL_TXS changed to 10000

```
teaweb reverse proxy
rpc: http://34.96.255.124:3002/blocks/1
```

### [mempool explorer](https://github.com/mempool/mempool) + electrs backend:
[docker内部连接宿主机的localhost](https://bobcares.com/blog/connect-to-localhost-from-within-a-docker-container/)
```
cd ~/mempool/docker
sudo docker-compose up -d
```
replace rpc port in docker-compose.yml
> Notice: acturelly the "BACKEND": "electrum" config should be used
first time db error: `rm ~/mempool/docker/mysql/data/*`

### full [blockstream_explorer](https://github.com/blockstream/esplora/blob/master/API.md):
```
sudo docker pull blockstream/esplora
sudo docker run -p 50001:50001 -p 8094:80 \
           --volume $PWD/data_bitcoin_regtest:/data \
           --rm -i -t blockstream/esplora \
           bash -c "/srv/explorer/run.sh bitcoin-regtest explorer"
```