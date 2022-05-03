Rancher: https://supernova-rancher.duckdns.org:32748/<br>
username: admin<br>
password: supernova@---<br>
***
Keycloak URL: https://supernova-keycloak.duckdns.org/auth/<br>
username: admin <br>
password: 5UNxkuPOWnalEg==<br>
***

Vault: https://supernova-keycloak.duckdns.org/ui/ <br>
Token: s.xH65c8Q9xv94smt66EJrnwP8 <br>

SSH_KEY: custos_ssh<br>
SSH_PASS: supernova---<br>

supernova_project4_custos_1 <br>
- Master Node <br>
sudo docker run -d --privileged --restart=unless-stopped --net=host -v /etc/kubernetes:/etc/kubernetes -v /var/run:/var/run rancher/rancher-agent:v2.5.5 --server https://js2-154-122.jetstream-cloud.org:30366 --token xp2jlm7qddpxl6m424p9f4c2c526xcvpfztnfpln7p6k4fk5bhjxrl --node-name master --address 149.165.155.170 --etcd --controlplane —worker

supernova_project4_custos_2 <br>
- Worker 1 <br>
sudo docker run -d --privileged --restart=unless-stopped --net=host -v /etc/kubernetes:/etc/kubernetes -v /var/run:/var/run rancher/rancher-agent:v2.5.5 --server https://js2-154-122.jetstream-cloud.org:30366 --token xp2jlm7qddpxl6m424p9f4c2c526xcvpfztnfpln7p6k4fk5bhjxrl --node-name worker1 --address 149.165.154.80 —worker

supernova_project4_custos_3 <br>
- worker 2 <br>
sudo docker run -d --privileged --restart=unless-stopped --net=host -v /etc/kubernetes:/etc/kubernetes -v /var/run:/var/run rancher/rancher-agent:v2.5.5 --server https://js2-154-122.jetstream-cloud.org:30366 --token xp2jlm7qddpxl6m424p9f4c2c526xcvpfztnfpln7p6k4fk5bhjxrl --node-name worker2 --address 149.165.153.3 --worker
