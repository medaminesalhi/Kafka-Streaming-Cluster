# Kafka Streaming Cluster — deployment guide

## Requirements and scope
Use the existing Vagrantfile in `infrastructure/vagrant/` with Ubuntu 22.04 and machines `kafka-1` (192.168.56.31), `kafka-2` (.32), `kafka-3` (.33). The host runs Ansible; no Ansible install is needed on the VMs. This archive intentionally does not replace your Vagrantfile or contain generated SSH private keys. Extract at the repository root. Run the commands from the indicated directories. If you changed the Vagrant path, IPs, names, user or SSH setup, update the inventory before running. Existing unrelated Kafka installations are not supported. This is a fresh private-network lab, not a production-secured deployment. Internet access from each VM is required (apt, Apache archive and PyPI). The same host is a shared failure domain.

## Start and validate
```bash
cd ~/Documents/kafka-cluster/infrastructure/vagrant
vagrant status
vagrant ssh-config
cd ../../ansible
ansible --version
ansible-inventory --graph
ansible kafka_cluster -m ping
ansible kafka_cluster -b -m command -a 'id -u'
ansible-playbook playbooks/deploy.yml --syntax-check
ansible-playbook playbooks/deploy.yml
ansible-playbook playbooks/validate.yml
```
If Ansible is not installed, on the Linux host: `sudo apt update && sudo apt install -y ansible unzip`. Ansible core 2.13+ recommended. SSH uses trust-on-first-use (`accept-new`); verify host fingerprints in a real environment. If VMs are recreated, verify their identities before clearing old known_hosts entries. No SSH keys are included in the ZIP.

## Roles
| Role | Responsibility |
|---|---|
| common | apt prerequisites and cluster name resolution |
| java | OpenJDK 17 runtime |
| kafka_install | system account, checksum-verified Kafka binary, persistent directories |
| zookeeper | unique myid, shared ensemble config, systemd and voting readiness |
| kafka | unique broker.id, listener config, replication settings, systemd |
| kafka_topics | wait for all three brokers, create INGTopic if absent, verify full ISR |
| jupyter | Python venv, pinned top-level dependencies, notebook and local systemd service |

Playbooks use linear execution across the three nodes: all ZooKeeper members must be started before waiting for quorum; starting one and waiting before the others would deadlock. Handler changes can restart several members simultaneously; this is not a rolling upgrade workflow. Re-running on unchanged configuration is intended to be safe, but changes to broker or ZooKeeper config can interrupt service. An existing topic with incompatible partition/replica settings is not destructively changed. The deployed notebook is not overwritten on re-runs.

## Access Jupyter
From your host:
```bash
cd ~/Documents/kafka-cluster/infrastructure/vagrant
vagrant ssh kafka-1 -- -N -L 8888:127.0.0.1:8888
```
Keep this terminal open. In a second terminal in the same Vagrant directory:
```bash
vagrant ssh kafka-1 -c '/home/vagrant/kafka-streaming/.venv/bin/jupyter server list'
```
Open `http://127.0.0.1:8888` and supply the printed token (do not publish it). If no token is shown, check `sudo journalctl -u jupyter -n 50 --no-pager` inside kafka-1. Open `kafka_streaming.ipynb` and run all cells. Interrupt the last cell to stop the demonstration. If host port 8888 is in use, tunnel `-L 8889:127.0.0.1:8888` and open host port 8889.

## Inspect Kafka
Inside kafka-1 (`vagrant ssh kafka-1`):
```bash
sudo systemctl status zookeeper kafka jupyter --no-pager
/opt/kafka/bin/kafka-topics.sh --version
/opt/kafka/bin/kafka-topics.sh --bootstrap-server 192.168.56.31:9092 --describe --topic INGTopic
/opt/kafka/bin/kafka-broker-api-versions.sh --bootstrap-server 192.168.56.31:9092
printf srvr | nc -w 3 192.168.56.31 2181
printf srvr | nc -w 3 192.168.56.32 2181
printf srvr | nc -w 3 192.168.56.33 2181
```
Expect three brokers, 3 partitions, replication factor 3, 3 ISR members per partition, one ZooKeeper leader and two followers. Actual leader IDs may differ.

## Smoke test (two terminals inside kafka-1)
Consumer:
```bash
/opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server 192.168.56.31:9092,192.168.56.32:9092,192.168.56.33:9092 --topic INGTopic
```
Producer (type `42` and press Enter):
```bash
/opt/kafka/bin/kafka-console-producer.sh --bootstrap-server 192.168.56.31:9092,192.168.56.32:9092,192.168.56.33:9092 --topic INGTopic --producer-property acks=all
```
Wait for consumer startup before sending; confirm receipt. Ctrl+C to exit both. Plain text test records are ignored by the notebook.

## Failure demonstration
Run the notebook. In another host terminal, stop only broker 2: `vagrant ssh kafka-2 -c 'sudo systemctl stop kafka'`. Observe the chart, then describe the topic using kafka-1: ISR should eventually shrink to two and leaders should be reassigned as needed. Recover: `vagrant ssh kafka-2 -c 'sudo systemctl start kafka'`. Wait for full ISR, then run `ansible-playbook playbooks/validate.yml` from ansible/. The validation expects a fully healthy cluster, so it is intentionally not a degraded-state test. To test both coordination and broker failure, halt kafka-2 only after full recovery, observe, then `vagrant up kafka-2`. Do not halt kafka-1 during the notebook demo because it hosts Jupyter. Never stop a second node during a one-failure availability test unless intentionally demonstrating loss of quorum.

## Troubleshooting
- SSH unreachable: `vagrant status`, `vagrant ssh-config`, inspect key paths and IPs.
- apt lock: let other package operations finish, then rerun; avoid deleting lock files.
- Download slow: Apache archive downloads on each VM. Check internet and disk space; package is not embedded in ZIP.
- ZooKeeper failure: `sudo journalctl -u zookeeper -n 100 --no-pager`; compare `/var/lib/zookeeper/myid` and `/etc/kafka/zookeeper.properties` on each node. Ports 2181/2888/3888.
- Kafka failure: `sudo journalctl -u kafka -n 100 --no-pager`; verify ZooKeeper quorum, `broker.id`, `advertised.listeners`, and `/var/lib/kafka` permissions.
- Jupyter failure: `sudo journalctl -u jupyter -n 100 --no-pager`; `free -h`; verify venv packages and port.
- Do not delete Kafka or ZooKeeper data to fix a service blindly; this destroys state.

## Paths and security
`/opt/kafka` is a symlink to the versioned release. `/etc/kafka` contains generated configs, `/var/lib/kafka` stores events, `/var/lib/zookeeper` stores coordination state, `/var/log/kafka` stores application logs. Jupyter runs as vagrant and binds loopback; Kafka/ZooKeeper use plaintext on the private lab network. No TLS, SASL, ACLs, monitoring, rolling upgrade or physical-host HA is provided. Topic retention is 24 hours for the lab. JVM heaps are intentionally small (Kafka 512 MiB, ZooKeeper 256 MiB); monitor RAM and disk. The Python pins are top-level only, not a full transitive lock. Changing Kafka version requires updating the checksum too.

## Git hygiene
Ignore `.vagrant/`, `*.retry`, `.venv/`, `.ipynb_checkpoints/`, and private keys. Never commit Jupyter tokens or SSH private keys.

## Official references
- https://archive.apache.org/dist/kafka/3.9.2/
- https://archive.apache.org/dist/kafka/3.9.2/kafka_2.13-3.9.2.tgz.sha512
- https://kafka.apache.org/39/operations/kafka-configuration/
- https://kafka.apache.org/39/getting-started/quickstart/
- https://docs.ansible.com/
