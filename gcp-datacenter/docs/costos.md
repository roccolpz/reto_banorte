# Costo mensual estimado de prod

Estimación del costo mensual de `5-workloads/envs/prod` y de lo compartido que usa (hub, VPN, registro). Se compara con
el rango de la especificación del reto: **1,550 a 2,900 USD al mes**. Es una estimación a mano, no una factura.

- Fecha de lectura de precios: 2026-12-01. Mes de 720 horas (como los ejemplos de Google).
- Precio **verificado**: leído de la página oficial de Google que se enlaza en la fila.
- Precio **sin verificar**: no se pudo leer de la página de Google (las tablas por región se cargan con JavaScript).
  Sale de la memoria del equipo sobre la lista de precios y debe revisarse con la
  [Calculadora de precios](https://cloud.google.com/products/calculator) antes de citarlo.
- Todo el uso (GiB, consultas, nodos) es un **supuesto** y está marcado así. Cámbialo con el uso real.
- Precios en USD de us-central1. Para us-east4 se supone el mismo precio (supuesto, sin verificar).
- Sin cotizar, igual que la especificación: salida a Internet, Security Command Center Premium, soporte.

## A. Configuración del laboratorio (como está desplegada)

Parámetros: [`lab.tfvars`](../stages/5-workloads/envs/prod/lab.tfvars) (`regional = false`, `deletion_protection = false`),
valores por defecto de prod en
[`modules/env/main.tf`](../stages/5-workloads/modules/env/main.tf): GKE `e2-standard-2` 1 a 3 nodos, Cloud SQL
`db-custom-2-7680` con HA y réplica en us-east4, disco de 10 GB, balanceador con Cloud Armor, Redis de 1 GB. Se supone que
cada pool corre en su mínimo (1 nodo por clúster).

| Ítem | Precio unitario (fuente, leído 2026-12-01) | Unidades al mes | Cálculo | USD/mes |
|---|---|---|---|---|
| HA VPN, 8 túneles (4 por región; incluye el lado on-prem simulado) | [0.05 USD/h por túnel](https://cloud.google.com/vpn/pricing) | 8 túneles × 720 h | 8 × 720 × 0.05 | 288.00 |
| Cloud Router | Sin cargo propio, sin verificar ([VPN](https://cloud.google.com/vpn/pricing)) | 4 routers | 0 | 0.00 |
| Cloud NAT, gateway us-central1 (2 VM: 1 nodo GKE + 1 MIG, 1 IP) | [0.0014 USD/VM-h + 0.005 USD/IP-h](https://cloud.google.com/nat/pricing) | 2 VM, 1 IP, 720 h | 0.0014 × 2 × 720 + 0.005 × 720 | 5.62 |
| Cloud NAT, gateway us-east4 (1 VM: nodo DR, 1 IP) | igual | 1 VM, 1 IP, 720 h | 0.0014 × 1 × 720 + 0.005 × 720 | 4.61 |
| Cloud NAT, datos procesados | [0.045 USD/GiB](https://cloud.google.com/nat/pricing) | 20 GiB (supuesto) | 20 × 0.045 | 0.90 |
| Balanceador global, regla de reenvío HTTPS | [0.025 USD/h (primeras 5 reglas)](https://cloud.google.com/vpc/network-pricing) | 1 regla × 720 h | 0.025 × 720 | 18.00 |
| Balanceador, datos procesados | [0.008 USD/GiB entrada y salida](https://cloud.google.com/vpc/network-pricing) | 10 GiB cada sentido (supuesto) | 20 × 0.008 | 0.16 |
| Cloud Armor, política | [0.006849315 USD/h](https://cloud.google.com/armor/pricing) | 1 × 720 h | 0.006849315 × 720 | 4.93 |
| Cloud Armor, reglas (4 WAF, Log4j y la regla por defecto) | [0.001369863 USD/h por regla](https://cloud.google.com/armor/pricing) | 6 × 720 h | 6 × 0.001369863 × 720 | 5.92 |
| Cloud Armor, solicitudes | [0.75 USD por millón](https://cloud.google.com/armor/pricing) | 0.1 millones (supuesto) | 0.1 × 0.75 | 0.08 |
| Cloud KMS, versiones de llave activas (5 llaves de prod + 1 de Binary Authorization) | [0.06 USD por versión al mes](https://cloud.google.com/kms/pricing) | 6 llaves × 2 versiones (supuesto: rotación de 90 días) | 12 × 0.06 | 0.72 |
| Cloud Logging, logs de red (flujos de VPC) | [0.25 USD/GiB](https://cloud.google.com/stackdriver/pricing) | 10 GiB (supuesto) | 10 × 0.25 | 2.50 |
| Cloud Logging, auditoría | [0.50 USD/GiB tras 50 GiB gratis por proyecto](https://cloud.google.com/stackdriver/pricing) | 5 GiB (supuesto) | dentro de lo gratis | 0.00 |
| Bucket de auditoría (Cloud Storage) | 0.02 USD/GiB-mes, sin verificar | 10 GiB (supuesto) | 10 × 0.02 | 0.20 |
| Cloud Monitoring, alertas (GKE, SQL, lag de réplica, VPN) | [0.35 USD por referencia de métrica](https://cloud.google.com/stackdriver/pricing) | 4 políticas × 1 referencia (supuesto) | 4 × 0.35 | 1.40 |
| Cloud DNS, zonas privadas | [0.20 USD por zona](https://cloud.google.com/dns/pricing) | 8 zonas (supuesto) | 8 × 0.20 | 1.60 |
| GKE, tarifa de clústeres (primario y DR, zonales) | [0.10 USD/h por clúster](https://cloud.google.com/kubernetes-engine/pricing) | 2 × 720 h | 2 × 0.10 × 720 | 144.00 |
| GKE, nodos `e2-standard-2` | 0.067006 USD/h, **sin verificar** | 2 nodos × 720 h | 2 × 0.067006 × 720 | 96.49 |
| GKE, discos de nodo (20 GB balanceado) | [0.10 USD/GB-mes](https://cloud.google.com/compute/disks-image-pricing) | 2 × 20 GB | 40 × 0.10 | 3.95 |
| Cloud SQL primaria HA, vCPU | [0.0826 USD/h por vCPU](https://cloud.google.com/sql/pricing) | 2 vCPU × 720 h | 2 × 0.0826 × 720 | 118.94 |
| Cloud SQL primaria HA, memoria | [0.014 USD/GiB-h](https://cloud.google.com/sql/pricing) | 7.5 GiB × 720 h | 7.5 × 0.014 × 720 | 75.60 |
| Cloud SQL primaria HA, disco SSD | [0.000465753 USD/GiB-h](https://cloud.google.com/sql/pricing) | 10 GB × 720 h | 10 × 0.000465753 × 720 | 3.35 |
| Cloud SQL réplica us-east4 (zonal), vCPU | [0.0413 USD/h por vCPU](https://cloud.google.com/sql/pricing) | 2 vCPU × 720 h | 2 × 0.0413 × 720 | 59.47 |
| Cloud SQL réplica, memoria | [0.007 USD/GiB-h](https://cloud.google.com/sql/pricing) | 7.5 GiB × 720 h | 7.5 × 0.007 × 720 | 37.80 |
| Cloud SQL réplica, disco SSD | [0.000232877 USD/GiB-h](https://cloud.google.com/sql/pricing) | 10 GB × 720 h | 10 × 0.000232877 × 720 | 1.68 |
| Cloud SQL, respaldos automáticos | [0.000109589 USD/GiB-h](https://cloud.google.com/sql/pricing) | Base casi vacía (supuesto) | despreciable | 0.00 |
| Memorystore Redis `BASIC` 1 GB | [0.049 USD/GiB-h (M1 Basic)](https://cloud.google.com/memorystore/docs/redis/pricing) | 1 GiB × 720 h | 0.049 × 720 | 35.28 |
| MIG, 1 VM `e2-micro` | 0.008376 USD/h, **sin verificar** | 1 × 720 h | 0.008376 × 720 | 6.03 |
| MIG, disco de 10 GB estándar | 0.04 USD/GB-mes, **sin verificar** | 10 GB | 10 × 0.04 | 0.40 |
| Cloud Storage, bucket dual-region de datos | **sin verificar** | Casi vacío (supuesto) | despreciable | 0.00 |
| Backup and DR, bóveda y plan | [Por GiB respaldado](https://cloud.google.com/backup-disaster-recovery/pricing) | 0 GiB: el plan no está asociado a Cloud SQL ([ADR 0023](adr/0023-servicios-faltantes-y-desviaciones.md)) | 0 | 0.00 |
| Cloud Run (escala a cero) | [Por uso](https://cloud.google.com/run/pricing) | Sin tráfico sostenido (supuesto) | dentro de lo gratis | 0.00 |
| **Total bruto (a)** | | | | **917.63** |

- Crédito del nivel gratuito de GKE: [74.40 USD al mes por cuenta de facturación](https://cloud.google.com/kubernetes-engine/pricing),
  solo para clústeres zonales. Se aplica una vez a toda la cuenta (también hay clústeres en dev y qa), así que a prod le
  toca como máximo ese descuento: **843.23 USD** con el crédito completo.
- Dev y qa no están en este total.
- El lado on-prem simulado de la VPN (4 de los 8 túneles, 144 USD) no existiría con un sitio físico.

## B. Configuración de producción (como la describe el reto)

Cambios frente al laboratorio, todos desde [`terraform.tfvars.example`](../stages/5-workloads/envs/prod/terraform.tfvars.example)
y la especificación: GKE regional (`regional = true`), nodos `e2-standard-4`, Cloud SQL de 4 vCPU, 16 GB y 500 GB SSD con
HA y réplica DR, 5 TB en Cloud Storage y Backup and DR asociado a Cloud SQL. Los tamaños son los de la especificación;
no son los del código de hoy.

| Ítem | Precio unitario (fuente, leído 2026-12-01) | Unidades al mes | Cálculo | USD/mes |
|---|---|---|---|---|
| HA VPN, 4 túneles (2 por región, solo el lado GCP) | [0.05 USD/h por túnel](https://cloud.google.com/vpn/pricing) | 4 × 720 h | 4 × 720 × 0.05 | 144.00 |
| Cloud NAT (2 gateways y 20 GiB, como en A) | [Ver A](https://cloud.google.com/nat/pricing) | igual que A | igual que A | 11.12 |
| Balanceador global y Cloud Armor (igual que A) | [Ver A](https://cloud.google.com/armor/pricing) | igual que A | 18.16 + 10.93 | 29.09 |
| Cloud KMS | [0.06 USD por versión](https://cloud.google.com/kms/pricing) | igual que A | 12 × 0.06 | 0.72 |
| Logging, bucket de auditoría, alertas y DNS | [Ver A](https://cloud.google.com/stackdriver/pricing) | igual que A, volumen moderado (supuesto) | 2.50 + 0.20 + 1.40 + 1.60 | 5.70 |
| GKE, tarifa de 2 clústeres regionales (sin crédito gratuito) | [0.10 USD/h por clúster](https://cloud.google.com/kubernetes-engine/pricing) | 2 × 720 h | 2 × 0.10 × 720 | 144.00 |
| GKE primario, 3 nodos `e2-standard-4` (como el reto) | 0.134012 USD/h, **sin verificar** | 3 × 720 h | 3 × 0.134012 × 720 | 289.47 |
| GKE DR en espera, 3 nodos `e2-standard-2` | 0.067006 USD/h, **sin verificar** | 3 × 720 h (supuesto) | 3 × 0.067006 × 720 | 144.73 |
| GKE, discos de nodo (6 × 20 GB) | [0.10 USD/GB-mes](https://cloud.google.com/compute/disks-image-pricing) | 120 GB | 120 × 0.10 | 11.84 |
| Cloud SQL primaria HA, vCPU | [0.0826 USD/h](https://cloud.google.com/sql/pricing) | 4 × 720 h | 4 × 0.0826 × 720 | 237.89 |
| Cloud SQL primaria HA, memoria | [0.014 USD/GiB-h](https://cloud.google.com/sql/pricing) | 16 GiB × 720 h | 16 × 0.014 × 720 | 161.28 |
| Cloud SQL primaria HA, disco SSD | [0.000465753 USD/GiB-h](https://cloud.google.com/sql/pricing) | 500 GB × 720 h | 500 × 0.000465753 × 720 | 167.67 |
| Cloud SQL réplica DR, vCPU | [0.0413 USD/h](https://cloud.google.com/sql/pricing) | 4 × 720 h | 4 × 0.0413 × 720 | 118.94 |
| Cloud SQL réplica DR, memoria | [0.007 USD/GiB-h](https://cloud.google.com/sql/pricing) | 16 GiB × 720 h | 16 × 0.007 × 720 | 80.64 |
| Cloud SQL réplica DR, disco SSD | [0.000232877 USD/GiB-h](https://cloud.google.com/sql/pricing) | 500 GB × 720 h | 500 × 0.000232877 × 720 | 83.84 |
| Memorystore Redis `BASIC` 1 GB | [0.049 USD/GiB-h](https://cloud.google.com/memorystore/docs/redis/pricing) | 1 × 720 h | 0.049 × 720 | 35.28 |
| MIG, 1 VM `e2-micro` y disco | **sin verificar** | como en A | 6.03 + 0.40 | 6.43 |
| Cloud Storage, 5 TB dual-region | 0.036 USD/GB-mes, **sin verificar** | 5,120 GB (supuesto del reto) | 5,120 × 0.036 | 184.32 |
| Backup and DR de Cloud SQL, gestión | [0.000068493 USD/GiB-h](https://cloud.google.com/backup-disaster-recovery/pricing) | 750 GiB respaldados (supuesto: 1.5 × la base) | 750 × 0.000068493 × 720 | 36.99 |
| Backup and DR, almacenamiento en bóveda | [0.000061644 USD/GiB-h](https://cloud.google.com/backup-disaster-recovery/pricing) | 750 GiB (supuesto) | 750 × 0.000061644 × 720 | 33.29 |
| Cloud Run (escala a cero) | [Por uso](https://cloud.google.com/run/pricing) | igual que A | 0 | 0.00 |
| **Total (b)** | | | | **1,927.23** |

Los respaldos de Backup and DR hoy **no** están asociados a Cloud SQL (ADR 0023), así que esa parte solo existe en (b).
El Cloud SQL del código de hoy es de 2 vCPU y 7.5 GB; el de la especificación, de 4 vCPU y 16 GB.

## Comparación con el reto

| Componente del reto | Rango del reto (USD) | Esta estimación (b) |
|---|---|---|
| HA VPN y Cloud Router | 100 a 200 | 144 |
| Cloud NAT y balanceador con Cloud Armor | 100 a 300 | 40 |
| GKE regional | 400 a 700 | 590 (con clúster DR; 367 sin el DR) |
| Cloud SQL con HA | 700 a 1,000 | 851 (con réplica DR; 567 sin ella) |
| Almacenamiento y respaldos | 150 a 400 | 254 |
| Logging, Monitoring y SCC | 100 a 300 | 6 (SCC en nivel Standard, sin costo) |
| Memorystore, MIG, KMS | no aparece | 42 |
| **Total prod** | **1,550 a 2,900** | **1,927** |

- (b) cae dentro del rango, en el tercio bajo. Está por debajo en Cloud NAT, balanceador y logging porque el volumen
  supuesto es pequeño.
- El laboratorio (a) cuesta **918 USD** al mes con todo encendido: menos que (b) por clústeres zonales, Cloud SQL chico
  y sin datos ni respaldos, aunque paga la VPN del lado on-prem simulado.
- Con el tráfico y los logs reales la cifra sube. Salida a Internet y SCC Premium (mínimo
  [15,000 USD al año](https://cloud.google.com/security-command-center/pricing)) van aparte.

## Qué crece más rápido y cómo se limita

- **Lo que más crece con el uso**: el disco de Cloud SQL. `disk_autoresize` no tiene límite en
  [`modules/cloud-sql`](../modules/cloud-sql/main.tf) y cada GB se paga en la primaria HA (0.34 USD), en la réplica DR
  (0.17 USD) y en los respaldos (0.08 USD): unos 0.59 USD por GB al mes. Le sigue el autoescalado de GKE: cada nodo
  `e2-standard-2` extra son unos 48 USD al mes (supuesto de precio, sin verificar).
- **Control que existe hoy**: el presupuesto mensual de 6,000 MXN (unos 300 USD) en
  [`0-bootstrap/budget.tf`](../stages/0-bootstrap/budget.tf), con alertas por correo al 50, 90 y 100 % del gasto real
  y al 100 % pronosticado, sin contar créditos ([ADR 0023](adr/0023-servicios-faltantes-y-desviaciones.md)).
  Es una **alerta, no un tope**: GCP no detiene el gasto al llegar al límite.
- **Qué implica el laboratorio**: con 918 USD al mes, prod solo en el laboratorio llega al 100 % del presupuesto en unos
  10 días de uso continuo (300 / 918 × 30). Por eso el laboratorio se destruye fuera de las demostraciones
  ([destroy-dev](runbooks/destroy-dev.md)) y corre con créditos.
- **Tope real recomendado para producción** (no existe hoy): límites `max_count` en `gke_node_pools`, un
  `disk_autoresize_limit` en Cloud SQL y una acción automática ligada a la alerta del presupuesto. Infracost en cada PR
  ya muestra el costo del cambio si se define `INFRACOST_API_KEY` (ADR 0023).

## Supuestos que cambian la cifra

| Supuesto | Valor usado | Si cambia |
|---|---|---|
| Horas al mes | 720 | 730 sube todo 1.4 % |
| Nodos GKE en el laboratorio | 1 por clúster (mínimo del autoescalador) | cada nodo más suma 48 USD |
| Nodos GKE en producción | 3 + 3 (DR en espera) | el reto solo cuenta el clúster primario |
| Datos en Cloud Storage | 5 TB (del reto) | 1 TB menos resta 36 USD |
| Respaldos en bóveda | 750 GiB | lineal: 0.09 USD por GiB al mes |
| Tráfico por NAT, balanceador y logs | 20, 20 y 10 GiB | bajo; sube lineal |
| Precio de us-east4 | igual al de us-central1 | la réplica y el clúster DR pueden costar más |
| SCC | Standard, sin costo ([runbook de bootstrap](runbooks/bootstrap-first-apply.md)) | Premium suma al menos 1,250 USD al mes |
