# Mini SOC + NOC Home Lab

Laboratório de monitoramento com ferramentas gratuitas: o **Wazuh** (SIEM, lado SOC) detecta ataques simulados e o **Zabbix** (lado NOC) monitora a disponibilidade dos serviços. Tudo roda em 3 VMs no VirtualBox, numa rede isolada.

<img width="75%" height="770" alt="Estrutura" src="https://github.com/user-attachments/assets/7bfb1335-7246-4d24-8637-83f70bb4ac74" />


## O que este projeto demonstra

- Detecção de ataques simulados (brute force) com o Wazuh
- Resposta automática: bloqueio do IP do atacante (active response)
- Webhook com o Discord para comunicar ataques
- Relatórios de incidente com linha do tempo e evidências

## Ferramentas

| Ferramenta | Papel |
| --- | --- |
| Wazuh 4.14 | SIEM, detecção e resposta (SOC) |
| Zabbix 7.0 LTS | Monitoramento e disponibilidade (NOC) |
| VirtualBox | Virtualização |
| Hydra e curl | Geração dos ataques de teste |
| Ubuntu 24.04, Debian 13 e Amazon Linux 2023 | Sistemas das VMs |

## Arquitetura

| VM | Função | IP |
| --- | --- | --- |
| soc-wazuh | Wazuh (SIEM) | 192.168.56.10 |
| srv-alvo | Servidor-alvo com site nginx e Zabbix | 192.168.56.20 |
| atacante | Gera os ataques | 192.168.56.30 |

## Casos de uso
| 1 | Brute force SSH com bloqueio automático 
## Demonstração

<img width="855" height="721" alt="VM_ATACANTE" src="https://github.com/user-attachments/assets/c46d6c2f-09bc-4eb2-ac27-a731594d936c" />

<img width="1206" height="595" alt="WAZUH_ALERTAS" src="https://github.com/user-attachments/assets/b043cce6-6efd-4d80-b870-03acc8a0b1f4" />


## Zabbix conectado com o Wazuh

<img width="1289" height="597" alt="Zabbix_Wazuh" src="https://github.com/user-attachments/assets/b8d0cf27-f7d1-40ff-9f7d-9b8f89003b66" />


## O que aprendi

.Como reproduzir um ambiente mais realista, dentro do homelab, utilizando apenas ferramentas gratuitas, e de qualidade.
