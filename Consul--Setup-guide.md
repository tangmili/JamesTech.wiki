# consul安装指南
==================
## 假设
consul server安装节点(3个):
10.28.13.34, 10.28.13.24, 10.26.232.174

consul client安装节点(1个):
10.28.13.88

web-ui安装节点(1个):
10.28.13.5

## 安装步骤
1. 下载以及安装(linux 64bit) 
```shell
    wget -c https://releases.hashicorp.com/consul/0.7.5/consul_0.7.5_linux_amd64.zip
    wget -c https://releases.hashicorp.com/consul/0.9.3/consul_0.9.3_linux_amd64.zip
    wget -c https://releases.hashicorp.com/consul/1.0.0/consul_1.0.0_darwin_amd64.zip
    wget -c https://releases.hashicorp.com/consul/1.0.0/consul_1.0.0_linux_amd64.zip
   
    unzip consul_0.7.5_linux_amd64.zip -d /usr/local/bin

    rm -f consul_0.7.5_linux_amd64.zip
```
  
2. 创建用户和目录(server)
```shell
    adduser consul
    mkdir -p /etc/consul.d/server
    mkdir /var/consul
    chown consul:consul /var/consul
```

3. 创建用户和目录(client)
```shell
   adduser consul
   mkdir -p /etc/consul.d/client
   mkdir /var/consul
   chown consul:consul /var/consul
```
4. 创建配置(server)
   文件名: /etc/consul.d/server/config.json
   文件内容:
```json
	{
  		"bind_addr": "10.28.13.34",
  		"server": true,
  		"datacenter": "dc1",
  		"data_dir": "/var/consul",
  		"encrypt": "WSDpaeYExCrQTKe+sXr7Tw==",
  		"log_level": "INFO",
  		"enable_syslog": true,
  		"bootstrap_expect": 3,
  		"rejoin_after_leave": true,
  		"retry_interval": "10s",
  		"retry_join": [
    		"10.28.13.34",
    		"10.28.13.24",
    		"10.26.232.174"
  		]
	}
```
   注意:

 
***
a) bind_addr - replace with the server's own address 
  
 b) encrypt - "consul keygen" 生成, 在所有consul server/client上必须一致

5. 创建配置(Client)
   文件名: /etc/consul.d/client/config.json
   文件内容:
```json
	{
  		"bind_addr": "10.28.13.88",
  		"datacenter": "dc1",
  		"data_dir": "/var/consul",
  		"encrypt": "WSDpaeYExCrQTKe+sXr7Tw==",
  		"log_level": "INFO",
  		"enable_syslog": true,
  		"enable_debug": false,
  		"server": false,
  		"rejoin_after_leave": true,
  		"retry_join": [
   			"10.28.13.34",
    		"10.28.13.24",
    		"10.26.232.174"
  		]
	}
```
   注意:

   a) bind_addr - replace with the client's own address 

   b) encrypt - "consul keygen" 生成, 在所有consul server/client上必须一致

6. 服务启动(server)
```json
  su consul
  consul agent -config-dir /etc/consul.d/server
```
7. 服务启动(client)
```json
  su consul
  consul agent -config-dir /etc/consul.d/client
```
8. web-ui
```json
  su consul
  consul agent -ui -config-dir /etc/consul.d/client
```