# Vagrant + Ansible HAProxy Lab

Ovaj projekat je kompletan lab setup sa 3 VM: Nginx web server, Apache web server i HAProxy load balancer, napravljen pomoću Vagrant-a i Ansible-a.

Cilj je automatizacija instalacije i konfiguracije web servera i load balancera, bez ručnog editovanja fajlova, koristeći role, template i Ansible playbook.


## Tehnologije i alati

- **Vagrant + VirtualBox** → VM management  
- **Ansible** → automatizacija instalacije i konfiguracije  
- **Nginx** → web server na web1  
- **Apache** → web server na web2  
- **HAProxy** → load balancer na lb1 sa round-robin između web1 i web2  
- **Template** → konfiguracija Nginx, Apache i HAProxy  

---

## Šta sam uradio

1. **Vagrant Setup**  
   - Kreirani VM sa 2 CPU i 4GB RAM  
   - NAT portovi i host-only mreža  

2. **Ansible Inventory**  
   - Definisani VM sa IP-ovima, portovima i privatnim ključevima  
   - Povezivanje bez ručnog unosa passworda  

3. **Nginx Role (web1)**  
   - Instalacija i pokretanje servisa  
   - Postavljanje custom default site iz template-a  

4. **Apache Role (web2)**  
   - Instalacija i pokretanje servisa  
   - Postavljanje custom index.html iz template-a  

5. **HAProxy Role (lb1)**  
   - Instalacija i konfiguracija iz template-a  
   - Restart servisa i enable pri boot-u  
   - Round-robin load balancing između web1 i web2  

6. **Automatizacija**  
   - Svi servisi konfigurisani i pokrenuti preko playbook-a  
   - Nema ručnog editovanja fajlova  

---

## Kako pokrenuti lab

1. **Podignite VM:**

```bash
cd vagrant-ansible-haproxy-lab/vagrant

vagrant up


2. **Pokrenite Ansible playbook:**

cd ../ansible
ansible-playbook playbooks/site.yml


3. **Testirajte servise:**

Web1 (Nginx)

vagrant ssh web1
curl http://127.0.0.1
curl http://192.168.56.11


Web2 (Apache)

vagrant ssh web2
curl http://127.0.0.1
curl http://192.168.56.12


Load Balancer (HAProxy)

vagrant ssh lb1
curl http://127.0.0.1    # round-robin između web1 i web2
curl http://192.168.56.10
