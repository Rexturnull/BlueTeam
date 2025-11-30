Wazuh
===
🔙 [HOME](../../HOME.md)
> https://ithelp.ithome.com.tw/articles/10320865

# Introduction
Wazuh 是一個開源的資安資訊和事件管理平台，幫助組織監控和保護系統免受各種威脅。


# Installation 
## Install Wazuh
> https://documentation.wazuh.com/current/deployment-options/docker/wazuh-container.html
```bash
sudo -s
git clone https://github.com/wazuh/wazuh-docker.git -b v4.5.0

cd wazuh-docker/single-node/
# Generate Certificate
docker-compose -f generate-indexer-certs.yml run --rm generator

docker-compose up -d

# docker check
docker ps -a
docker-compose logs
docker logs single-node_wazuh.manager_1

# Web
Enter https://
# Default Password
admin:SecretPassword
```
```
9200 port elasticsearch
```
## Install Agent
```bash
# 點選 add agent 填入相關的參數
curl -so wazuh-agent.deb https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.5.0-1_amd64.deb && sudo WAZUH_MANAGER='192.168.101.139' WAZUH_AGENT_GROUP='default' dpkg -i ./wazuh-agent.deb
```
```bash
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent

# agent端與wazuh相關的設定都會在目錄/var/ossec底下
```