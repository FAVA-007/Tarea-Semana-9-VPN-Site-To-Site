# VPN IPsec Site-to-Site en FortiGate (SITEA <-> SITEB)

## Introducción
Este repositorio documenta la implementación de una VPN Site-to-Site basada en IPsec entre dos firewalls FortiGate, utilizando IKEv1 en modo interfaz.

La arquitectura IPsec se divide en dos fases:

- Fase 1 (ISAKMP / IKE SA): establece el canal seguro inicial, autentica peers y negocia parámetros criptográficos.
- Fase 2 (IPsec SA): crea las asociaciones de seguridad para el tráfico de datos entre redes internas, definiendo subredes protegidas y propuestas de cifrado.

En este laboratorio, el túnel permite la comunicación entre las LAN de SITEA y SITEB a través de sus interfaces WAN.

## Topología
Referencia visual de la topología:

![Topología VPN](topologia%20PR%206.png)

### Segmentación de red
- SITE A (LAN): `192.168.11.64/26`
- SITE B (LAN): `192.168.11.128/26`

### Enlace WAN y túnel
- SITEA: interfaz WAN `port2`
- SITEB: interfaz WAN `port1`
- Tipo de túnel: IPsec Site-to-Site (interfaz)
- Objetivo: cursar tráfico LAN-to-LAN por el túnel VPN IPsec

## Configuración de los Gateways
Los siguientes scripts automatizan la creación de:

- Fase 1 (IKE / ISAKMP)
- Fase 2 (IPsec SA)
- Rutas estáticas hacia red remota
- Políticas de firewall para permitir tráfico entre sitios

### SITEA.conf
```bash
config system interface
    edit "port2"
        set mode static
        set ip 10.0.0.1 255.255.255.252
        set allowaccess ping
    next
    edit "port3"
        set mode static
        set ip 192.168.11.65 255.255.255.192
        set allowaccess ping
    next
end

config vpn ipsec phase1-interface
    edit "VPN-SITE"
        set interface "port2"
        set ike-version 1
        set proposal des-sha256
        set remote-gw 10.0.0.5
        set psksecret Cisco123
    next
end

config vpn ipsec phase2-interface
    edit "VPN-P2"
        set phase1name "VPN-SITE"
        set proposal des-sha256
        set src-subnet 192.168.11.64 255.255.255.192
        set dst-subnet 192.168.11.128 255.255.255.192
        set auto-negotiate enable
    next
end

config router static
    edit 1
        set dst 0.0.0.0 0.0.0.0
        set gateway 10.0.0.2
        set device "port2"
    next
    edit 2
        set dst 192.168.11.128 255.255.255.192
        set device "VPN-SITE"
    next
end

config firewall policy
    edit 1
        set name "VPN_TRAFFIC_A_TO_B"
        set srcintf "port3"
        set dstintf "VPN-SITE"
        set srcaddr "all"
        set dstaddr "all"
        set action accept
        set schedule "always"
        set service "ALL"
    next
    edit 2
        set name "VPN_TRAFFIC_B_TO_A"
        set srcintf "VPN-SITE"
        set dstintf "port3"
        set srcaddr "all"
        set dstaddr "all"
        set action accept
        set schedule "always"
        set service "ALL"
    next
end
```

### SITEB.conf
```bash
config system interface
    edit "port1"
        set mode static
        set ip 10.0.0.5 255.255.255.252
        set allowaccess ping
    next
    edit "port3"
        set mode static
        set ip 192.168.11.129 255.255.255.192
        set allowaccess ping
    next
end

config vpn ipsec phase1-interface
    edit "VPN-SITE"
        set interface "port1"
        set ike-version 1
        set proposal des-sha256
        set remote-gw 10.0.0.1
        set psksecret Cisco123
    next
end

config vpn ipsec phase2-interface
    edit "VPN-P2"
        set phase1name "VPN-SITE"
        set proposal des-sha256
        set src-subnet 192.168.11.128 255.255.255.192
        set dst-subnet 192.168.11.64 255.255.255.192
        set auto-negotiate enable
    next
end

config router static
    edit 1
        set dst 0.0.0.0 0.0.0.0
        set gateway 10.0.0.6
        set device "port1"
    next
    edit 2
        set dst 192.168.11.64 255.255.255.192
        set device "VPN-SITE"
    next
end

config firewall policy
    edit 1
        set name "VPN_TRAFFIC_B_TO_A"
        set srcintf "port3"
        set dstintf "VPN-SITE"
        set srcaddr "all"
        set dstaddr "all"
        set action accept
        set schedule "always"
        set service "ALL"
    next
    edit 2
        set name "VPN_TRAFFIC_A_TO_B"
        set srcintf "VPN-SITE"
        set dstintf "port3"
        set srcaddr "all"
        set dstaddr "all"
        set action accept
        set schedule "always"
        set service "ALL"
    next
end
```

## Pruebas de Conectividad (Galería)
### 1) Estado del túnel IPsec
Comando de verificación:

```bash
get vpn ipsec tunnel summary
```

Resultado esperado: túnel `UP` y SAs activas.

Evidencia:

![Estado del túnel](1.png)

### 2) Tabla de enrutamiento
Validar existencia de ruta estática hacia la red remota mediante interfaz VPN.

Comando sugerido:

```bash
get router info routing-table all
```

Evidencia:

![Tabla de rutas](2.png)

### 3) IKE Gateway / Security Associations
Verificar negociación y asociaciones IKE/IPsec establecidas.

Comando sugerido:

```bash
diagnose vpn ike gateway list
```

Evidencia:

![IKE Gateway](3.png)

### 4) Trace Route extremo a extremo
Prueba desde host de SITEA (`192.168.11.70`) al destino en SITEB para confirmar tránsito por túnel.

Comando (Windows):

```powershell
tracert <IP_DESTINO_SITEB>
```

Evidencia:

![Trace Route](tracert%20route.png)

## Guía de Mitigación y Buenas Prácticas
1. Migrar de IKEv1 a IKEv2.
   IKEv2 mejora eficiencia, negociación y estabilidad ante cambios de red.

2. Habilitar PFS (Perfect Forward Secrecy) en fase 2.
   Aísla claves por sesión y reduce impacto ante compromiso de claves previas.

3. Endurecer cifrado.
   Reemplazar DES por AES-256 y usar algoritmos de integridad robustos.

4. Fortalecer autenticación.
   Usar PSK compleja o certificados digitales en entornos productivos.

5. Aplicar principio de mínimo privilegio.
   Restringir políticas de firewall a subredes y servicios estrictamente necesarios.

## Instrucciones de Git
Ejecuta estos comandos desde la carpeta del proyecto.

### A) Inicializar repositorio (si aún no existe)
```bash
git init
git branch -M main
```

### B) Configurar remoto (si aún no está definido)
```bash
git remote add origin https://github.com/FAVA-007/Tarea-Semana-9-VPN-Site-To-Site.git
```

Si `origin` ya existe, actualízalo:

```bash
git remote set-url origin https://github.com/FAVA-007/Tarea-Semana-9-VPN-Site-To-Site.git
```

### C) Añadir scripts y evidencias
```bash
git add README.md
git add "SITEA script.txt" "SITEB script.txt"
git add *.png
```

### D) Commit profesional
```bash
git commit -m "docs(vpn): documenta implementacion IPsec site-to-site FortiGate con evidencias y hardening"
```

### E) Push a main
```bash
git push -u origin main
```

## Resultado esperado
Con esta documentación y evidencias, el repositorio queda listo para revisión técnica, auditoría académica y reproducción controlada de la VPN Site-to-Site en FortiGate.
