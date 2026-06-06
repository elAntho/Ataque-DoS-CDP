# 🛡️ Ataque DoS mediante CDP (CDP Flooding)

**Autor:** Anthony | **Matrícula:** 2025-1335 | **Práctica #:** [P2]
🎥 **Demostración en Video:** https://youtu.be/cZDdNu8gmmE

---

## 📌 Objetivo del Laboratorio
Demostrar cómo un protocolo de capa 2 sin autenticación puede ser abusado para causar una Denegación de Servicio en un dispositivo Cisco.

## 💻 Funcionamiento del Script
* **Objetivo:** Inyectar paquetes CDP falsos constantemente en la red con información aleatoria.
* **Parámetros usados:** `interface='ens3'`, `RandMAC()`, cadenas aleatorias para DeviceID y PortID.
* **Funcionamiento:** El script construye la cabecera Ethernet, LLC y SNAP correspondientes a CDP, inyectando cadenas aleatorias para forzar al switch a procesar vecinos inexistentes.

## 🚨 Impacto (Verificación Antes)
Al ejecutar en el switch el comando `show cdp neighbors`, verás que la tabla se empieza a llenar de basura y el uso de CPU sube notoriamente si ejecutas `show processes cpu`.

---

## 🔒 Contra-medidas (Mitigación)
CDP no debería estar hablando hacia las máquinas finales (puertos de acceso), solo entre equipos de infraestructura de red.

**Configuración en el Switch Cisco:**
```text
enable
configure terminal
interface range Ethernet0/0 - 2
 no cdp enable
exit
```

## ✅ Verificación Después
Tras aplicar la mitigación, al ejecutar en el switch `show cdp neighbors`, la tabla se mantendrá limpia y solo mostrará el router si está conectado en otro puerto confiable.