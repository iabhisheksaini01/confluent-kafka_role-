# Secure Confluent Kafka (KRaft + SSL) Ansible Role

This Ansible role automates the deployment of a **Production-Ready, Highly Available, and Secure Confluent Kafka Cluster** using KRaft (without ZooKeeper) and fully automated SSL/TLS encryption.

## 🚀 Features

- **KRaft Mode:** Deploys Kafka without ZooKeeper.
- **Automated SSL/TLS:** Automatically generates a CA, broker certificates, and JKS keystores/truststores.
- **Zero Trust Security:** The CA private key never leaves Node 1. CSRs are sent to Node 1 for signing, and only public certificates are returned.
- **Self-Healing:** Automatically regenerates JKS files if certificates expire or rotate.
- **Day-2 Operations Ready:** Safely handles adding new nodes (distributed UUID consensus) and survives complete node failures.
- **High-Load Resiliency:** Configures `LimitNOFILE=100000` in systemd to prevent production crashes.

---

## 🧠 How It Works (The Execution Flow)

1. **Prerequisites:** Installs Java (`openjdk-17-jdk`) and creates a dedicated, locked-down `kafka` system user (`nologin`).
2. **Installation:** Downloads the Confluent tarball, extracts it to `/opt`, and creates an idempotent symlink (`/opt/confluent`).
3. **KRaft Formatting:** 
   - Checks if the cluster is already formatted by looking for `meta.properties` across all nodes.
   - If it's a fresh install, Node 1 generates a new `cluster_id`.
   - If expanding (Day-2), it reads the existing `cluster_id` from surviving nodes and shares it to the new nodes.
   - Formats the disk storage safely.
4. **SSL Lifecycle:**
   - **Node 1** generates a Certificate Authority (CA) private key and public certificate.
   - All other nodes generate their own private keys and CSRs (Certificate Signing Requests).
   - CSRs are sent to Node 1. Node 1 signs them and sends the signed `.crt` back.
   - Every node packages its key and signed cert into a `.p12` file, then converts it into a `.jks` keystore and truststore.
5. **Configuration:** Renders `server.properties` and `client.properties` with strict `0640` permissions to protect passwords.
6. **Service Start:** Creates a `systemd` service with high open-file limits and starts the Kafka cluster.

---

## 🛠️ How to Run & Customization

### 1. Update Inventory (`hosts` file)
Ensure your inventory file has a `kafka` group. The IP addresses are required for Kafka's advertised listeners.

```ini
[kafka]
node1 ansible_host=10.0.0.1
node2 ansible_host=10.0.0.2
node3 ansible_host=10.0.0.3
```

### 2. Configure Variables (`roles/kafka_ssl/defaults/main.yml`)
Before running in production, you **MUST** change the default passwords. You can override these using Ansible Vault or `extra-vars`.

**Variables to change:**
- `kafka_ssl_keystore_password`: (Default: `changeit`) -> Change this!
- `kafka_ssl_truststore_password`: (Default: `changeit`) -> Change this!
- `kafka_ssl_key_password`: (Default: `changeit`) -> Change this!
- `confluent_version`: (Default: `8.2.0`)

### 3. Run the Playbook
```bash
ansible-playbook -i hosts playbook.yml
```

---

## ⚠️ Important Points to Keep in Mind (Day-2 Operations)

### 1. Adding a New Node (Scaling)
To add `node4`, simply add it to your `hosts` file and re-run the playbook. 
- **Do not manually generate a cluster ID.** The script will automatically read the existing ID from Node 1-3 and format Node 4 correctly so it joins the existing cluster.

### 2. Node 1 Disaster Recovery
Node 1 acts as the Certificate Authority (CA). 
- If Node 1's hardware completely fails and its disk is lost, the CA private key is gone.
- **What will happen?** The playbook will generate a NEW CA on the replacement Node 1. It will automatically re-sign the certificates for Node 2 and Node 3 using the new CA, rebuild their JKS files, and perform a rolling restart. The cluster will self-heal.
- **Recommendation:** Back up `/opt/confluent/ssl/ca/ca.key` from Node 1 to a secure vault if you want to avoid regenerating the CA during a disaster.

### 3. Local CLI Access (Testing)
Because the cluster enforces SSL, you cannot use plain `kafka-topics` commands. The role automatically generates a `client.properties` file for you.

To test the cluster from any node, use:
```bash
/opt/confluent/bin/kafka-topics \
  --bootstrap-server localhost:9093 \
  --command-config /opt/confluent/etc/kafka/client.properties \
  --list
```

### 4. Idempotency
This role is 100% idempotent. You can run it as many times as you want. It will only make changes if a configuration template changes or if a certificate is manually deleted/expired. If everything is up-to-date, it will simply report `OK`.
