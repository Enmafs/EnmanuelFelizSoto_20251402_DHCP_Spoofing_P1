# DHCP Spoofing — Rogue DHCP Server
**Estudiante:** Enmanuel Feliz Soto | **Matrícula:** 20251402
**Institución:** ITLA | **Curso:** Seguridad en Redes | **Práctica:** P1

## 📹 Video Demostración
🔗 [▶ DHCP Spoofing Attack — Ver en YouTube](https://youtu.be/-5pqvlcbpdM)
🔗 [Playlist completa NetSec](https://www.youtube.com/playlist?list=PLn9wGcsdOtleB6unDjCUvq4LdJYgd4TTj)

## 🎯 Objetivo del Laboratorio
Demostrar DHCP Spoofing levantando un servidor DHCP falso que responde antes que el legítimo.

## 🎯 Objetivo del Script
Responder solicitudes DHCP con gateway y DNS maliciosos para redirigir el tráfico de clientes.

## 🗺️ Topología
![Topología](https://raw.githubusercontent.com/Enmafs/EnmanuelFelizSoto_20251402_VTP_Attack_P2/main/topologia.png)

| Dispositivo | Rol | IP |
|-------------|-----|----|
| R1-CORE | DHCP Server legítimo | 14.2.0.1 |
| Docker atacante | Rogue DHCP Server | 14.2.0.10/25 |

**Entorno:** PNetLab — Cisco IOL + Docker | **Base IP:** Matrícula 20251402 → 14.2.0.0

## ⚙️ Requisitos
```bash
pip install scapy
sudo python3 EnmanuelFelizSoto_20251402_DHCP_Spoofing_P1.py
```

## 📋 Parámetros
| Parámetro | Descripción | Default |
|-----------|-------------|---------|
| `-i / --iface` | Interfaz | `eth0` |
| `--server-ip` | IP rogue server | `192.168.1.50` |
| `--gateway` | Gateway malicioso | `192.168.1.50` |
| `--dns` | DNS malicioso | `192.168.1.50` |
| `--pool` | Rango de IPs | `...100-...200` |
| `--lease-time` | Lease en segundos | `3600` |

## 🔧 Uso
```bash
sudo python3 EnmanuelFelizSoto_20251402_DHCP_Spoofing_P1.py \
  -i eth1 --server-ip 14.2.0.10 --gateway 14.2.0.10 \
  --dns 14.2.0.10 --pool 14.2.0.60-14.2.0.100
```

## 🛡️ Contramedida
```
SW(config)# ip dhcp snooping
SW(config)# ip dhcp snooping vlan 10,20,30
SW(config-if)# ip dhcp snooping trust
SW(config-if)# ip dhcp snooping limit rate 15
```

> ⚠️ Solo para uso en laboratorio controlado con contrato de ética firmado.
