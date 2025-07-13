Components:


| Hostname  | IP | 
| ------------- | ------------- |
| lab-haprx-01  | 10.1.7.20/24  |
| lab-haprx-02  | 10.1.7.21/24 |
| lab-haprx-03  | 10.1.7.22/24  |

Config:


apt-get update
apt-get install -y haproxy keepalived
systemctl enable haproxy keepalived
sed -i 's/^ENABLED=.*/ENABLED=1/' /etc/default/haproxy #disable debians default haproxy config

nano /etc/keepalived/keepalived.conf

    vrrp_instance VI_1 {
    interface eno1           # adjust to your NIC name
    virtual_router_id 51
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass ChangeMeNow
    }

    virtual_ipaddress {
        10.1.7.10/24 dev eno1
    }

    state BACKUP             # MASTER only on the highest-priority node
    priority 120             # haprx-01
    nopreempt                # master holds VIP until it fails

    track_process {
        haproxy
    }
    }

