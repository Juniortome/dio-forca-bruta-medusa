# dio-forca-bruta-medusa
# Simulação de Brute Force e Password Spraying com Kali Linux e Medusa

Projeto prático desenvolvido para o desafio da DIO, focado em auditoria de autenticação em ambiente isolado e proposição de medidas de mitigação.

## Ambiente e Topologia de Rede
* **Máquina Atacante:** Kali Linux (VirtualBox)
* **Máquina Alvo:** Metasploitable 2 (`192.168.56.101`)
* **Rede:** *Host-Only Adapter* (rede privada isolada entre as VMs)
* **Ferramentas:** Nmap, Medusa, `enum4linux`, `smbclient` e DVWA

## 1. Descoberta de Serviços (Nmap)
```bash
nmap -sV -p 21,80,139,445 192.168.56.101

