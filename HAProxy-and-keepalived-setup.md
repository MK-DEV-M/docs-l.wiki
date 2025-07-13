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
    state MASTER             # state BACKUP on other nodes
    interface eth0           
    virtual_router_id 51
    priority 100             # lower on the other nodes
    advert_int 1
    nopreempt                

    authentication {
        auth_type PASS
        auth_pass ChgMeNow    
    }

    virtual_ipaddress {
        10.1.7.10/24          
    }

    track_process {
        haproxy               # leave only if haproxy is running
    }
    }


systemctl restart keepalived
