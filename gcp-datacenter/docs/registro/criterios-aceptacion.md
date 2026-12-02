# Matriz de criterios de aceptación y metas medibles

Una fila por cada criterio de aceptación y cada meta medible de la especificación del reto. Estado al 2026-12-01.
Evidencia: los registros de esta carpeta, los ADR y los runbooks. Los números de línea son de la versión de esta rama.

- **Cumplido**: hay una ejecución registrada que lo demuestra.
- **Parcial**: hay evidencia, pero cubre menos de lo que pide el criterio o queda un riesgo aceptado.
- **Pendiente**: no hay una ejecución registrada. Los pasos para producirla están más abajo.

## Criterios de aceptación

| # | Criterio | Estado | Evidencia | Brecha |
|---|---|---|---|---|
| C1 | Despliegue desde cero (etapas 0 a 5) en una organización de prueba, sin errores ni pasos manuales fuera de la etapa 0 | Parcial | [despliegue-2026-11-25.md L12-L26](despliegue-2026-11-25.md#L12): workflow `apply` [45728751975](https://github.com/roccolpz/reto_banorte/actions/runs/45728751975), todos los jobs en verde, puerta de QA con PR #10 | El destroy previo fue solo de `5-workloads` ([L7](despliegue-2026-11-25.md#L7)); el registro no dice que las etapas 0 a 4 se hayan recreado. La etapa 0 se aplica a mano, como permite la especificación |
| C2 | Un segundo `terraform plan` tras el apply reporta cero cambios en todas las etapas | Cumplido | [despliegue-2026-11-25.md L42-L46](despliegue-2026-11-25.md#L42): workflow `drift` [45734216348](https://github.com/roccolpz/reto_banorte/actions/runs/45734216348), 13 raíces con `No changes` | Ninguna |
| C3 | `terraform destroy` en dev elimina todos los recursos sin dejar huérfanos | Parcial | [despliegue-2026-11-25.md L5-L10](despliegue-2026-11-25.md#L5): destroy de `5-workloads` en dev (16 recursos), qa y prod sin errores ni huérfanos; [destroy-dev.md](../runbooks/destroy-dev.md) | No hay registro del destroy de dev completo (`5-workloads`, `4-projects` y `3-networks`) ni de la verificación de huérfanos en todo el entorno. Ver [destroy de dev](#p2-destroy-de-dev-sin-huérfanos) |
| C4 | El pipeline bloquea un PR que viola una política (por ejemplo, bucket público) | Cumplido | [despliegue-2026-11-25.md L63-L80](despliegue-2026-11-25.md#L63): PR #12, `ci` [45736156445](https://github.com/roccolpz/reto_banorte/actions/runs/45736156445), checkov y conftest fallan, estado `BLOCKED` | Ninguna. El PR #12 quedó cerrado sin fusionar, como se planeó |
| C5 | Una VM en prod alcanza un host on-premises por IP privada y resuelve su DNS | Cumplido | [despliegue-2026-11-25.md L48-L61](despliegue-2026-11-25.md#L48): `tests/e2e/connectivity.sh` con ping, HTTP y DNS `app.corp.acme.internal` en OK | El on-prem es una VPC simulada ([ADR 0005-e](../adr/0005-e-onprem-simulado-ha-vpn.md)), no un sitio físico |
| C6 | Security Command Center no muestra hallazgos críticos ni altos | Parcial | [scc-2026-11-24.md L35-L51](scc-2026-11-24.md#L35): 0 críticos y 9 altos (`GKE_SECURITY_BULLETIN`, `PATCH_UNAVAILABLE`), riesgo aceptado y documentado | La especificación pide cero altos; quedan 9 altos sin parche de Google. El auto-upgrade del canal `REGULAR` los cierra cuando exista el parche. Los documentos del equipo lo describen como "críticos o altos (o documentados)" ([scc L3](scc-2026-11-24.md#L3), [ADR 0001 L32](../adr/0001-alcance-entrega.md#L32)) |
| C7 | El simulacro de DR restaura Cloud SQL y una carga de GKE en us-east4 dentro del RTO | Cumplido | [simulacro-dr-2026-11-25.md L6-L37](simulacro-dr-2026-11-25.md#L6): promoción de Cloud SQL en 57 s, pod `hello` en `us-east4-a`, RTO de reloj 39 min (meta 4 h) | La "carga" fue una aplicación de ejemplo. La base se recreó después y se perdieron sus datos de demostración ([L49-L74](simulacro-dr-2026-11-25.md#L49)) |
| C8 | Cada módulo tiene README, ejemplo funcional y al menos una prueba automatizada | Cumplido | Los 16 módulos de [`modules/`](../../modules/) tienen `README.md`, `examples/` y `tests/*.tftest.hcl`; el job `module-tests` de `ci.yml` corre `terraform test` en cada PR ([tests/README.md L8-L13](../../tests/README.md#L8)) | El ejemplo se valida con `init` y `validate` ([validate-all.sh](../../scripts/validate-all.sh)), no se aplica. La integración real está en [Terratest](#p1-terratest-nocturno) y está pendiente |

## Metas medibles

| # | Meta | Estado | Evidencia | Brecha |
|---|---|---|---|---|
| G1 | Desplegar la plataforma completa desde cero en menos de 90 minutos con un solo pipeline | Parcial | [despliegue-2026-11-25.md L12-L26](despliegue-2026-11-25.md#L12): 45 min (00:26:31 a 01:11:48 UTC), incluida la espera de aprobaciones de `prod`; run [45728751975](https://github.com/roccolpz/reto_banorte/actions/runs/45728751975) | Misma brecha que C1: solo `5-workloads` partió de cero. `5-workloads` en los tres entornos tomó unos 12 min cada uno; el resto, menos de 1 min por raíz |
| G2 | Cero recursos creados manualmente en producción, verificado con Cloud Asset Inventory | Pendiente | Hay drift diario ([`drift.yml`](../../../.github/workflows/drift.yml), 12:00 UTC) y roles de solo lectura para humanos ([ADR 0009-g](../adr/0009-g-acceso-humano-y-break-glass.md)), pero ninguno consulta Cloud Asset Inventory | El drift solo ve lo que Terraform administra, no recursos creados fuera. Ver [Asset Inventory](#p3-recursos-manuales-en-prod-con-cloud-asset-inventory) |
| G3a | Disponibilidad de 99.9 % para cargas críticas | Parcial | Diseño: Cloud SQL en HA regional, MIG con autocuración, HA VPN con 2 túneles ([ADR 0015-j](../adr/0015-j-gke-y-vm.md)) | No hay medición de disponibilidad (el laboratorio dura días). En el laboratorio GKE es zonal (`regional = false`, [lab.tfvars](../../stages/5-workloads/envs/prod/lab.tfvars)) y Google da 99.5 % al plano de control zonal. El uptime check no se crea sin `uptime_check_host` ([ADR 0019-i](../adr/0019-i-desviaciones-cargas.md)) |
| G3b | RPO ≤ 15 min | Cumplido | [simulacro-dr-2026-11-25.md L10](simulacro-dr-2026-11-25.md#L10): `replica_lag` en 0 los 10 min previos a promover, RPO 0 s | Medido sin carga de escritura real |
| G3c | RTO ≤ 4 h | Cumplido | [simulacro-dr-2026-11-25.md L13-L16](simulacro-dr-2026-11-25.md#L13): 39 min de reloj; unos 2 min técnicos sin el defecto de firma de imágenes | Ninguna |
| G4 | Cumplir el CIS Google Cloud Foundations Benchmark sin hallazgos críticos en SCC | Cumplido | [scc-2026-11-24.md L13 y L37](scc-2026-11-24.md#L13): 0 críticos en las dos revisiones | No se guardó el reporte de cumplimiento CIS de SCC; la activación es nivel Standard ([bootstrap-first-apply.md L99-L102](../runbooks/bootstrap-first-apply.md#L99)). La imagen del MIG no tiene el perfil CIS ([ADR 0018-i](../adr/0018-i-imagen-endurecida-mig.md)) |

## Prueba adicional de la estrategia de pruebas

| Prueba | Estado | Evidencia | Brecha |
|---|---|---|---|
| Integración con Terratest, nocturna y antes de cada versión | Pendiente | [terratest.yml](../../../.github/workflows/terratest.yml) programado a las 06:00 UTC; el job `terratest-compile` de `ci.yml` solo compila las pruebas y valida los fixtures ([terratest.md L8](../runbooks/terratest.md#L8)) | No hay ejecución registrada. Hay 12 funciones `Test*` para 16 módulos: faltan `backup-dr`, `cloud-run`, `load-balancer` y `memorystore` (agregados después, [ADR 0023](../adr/0023-servicios-faltantes-y-desviaciones.md)). Ver [Terratest](#p1-terratest-nocturno) |

## Pendientes: pasos para producir la evidencia

Ninguno de estos pasos se ha ejecutado. Los comandos son los del repositorio o de `gcloud` y deben revisarse con
`--help` antes de la corrida. Al terminar, llena el "Resultado" de cada sección y cambia el estado en las tablas.

### P1. Terratest nocturno

Cierra: la fila de Terratest (y refuerza C8). Runbook completo: [terratest.md](../runbooks/terratest.md).

1. Comprueba que el entorno de pruebas existe (lo prepara `gcp-org-admins`, una vez):
   ```bash
   gh variable list --repo roccolpz/reto_banorte | grep -E 'TF_SA_TERRATEST|TEST_FOLDER_ID|TEST_BILLING_ACCOUNT|WIF_PROVIDER'
   ```
   Si faltan, sigue los pasos 1 a 4 de [terratest.md](../runbooks/terratest.md) (folder aparte, SA `sa-tf-terratest`,
   enlace a WIF, variables del repositorio).
2. Lanza todas las pruebas a mano (tardan entre 30 y 60 minutos; el workflow corta a las 3 horas):
   ```bash
   gh workflow run terratest.yml --repo roccolpz/reto_banorte --ref main
   gh run list --workflow=terratest.yml --repo roccolpz/reto_banorte --limit 1
   gh run watch <run-id> --repo roccolpz/reto_banorte
   ```
3. Guarda el resumen de pruebas:
   ```bash
   gh run view <run-id> --repo roccolpz/reto_banorte --log | grep -E '^(--- (PASS|FAIL|SKIP)|ok|FAIL|PASS)'
   ```
   Ninguna prueba debe salir en `SKIP`: eso significa que falta `TEST_PROJECT_ID`.
4. Confirma que no quedaron proyectos efímeros:
   ```bash
   gcloud projects list --filter="parent.id=<id-del-folder-de-pruebas> AND projectId:acme-tt-" --format='value(projectId)'
   ```
5. Espera una corrida programada (06:00 UTC) y anota su run id: demuestra el "nocturno".

Decisión pendiente: las pruebas de `backup-dr`, `cloud-run`, `load-balancer` y `memorystore` no existen. Agregarlas es
trabajo nuevo, no una corrida (runbook, sección 7).

#### Resultado

- Fecha y hora (UTC):
- Run id manual y enlace:
- Run id programado y enlace:
- Pruebas que pasan / fallan / omitidas:
- Proyectos efímeros restantes:
- Observaciones:

### P2. Destroy de dev sin huérfanos

Cierra: C3. Runbook: [destroy-dev.md](../runbooks/destroy-dev.md). Solo dev; nunca qa ni prod.

1. Antes, anota lo que existe. Con `compact_projects` el proyecto de dev aloja red, app y datos:
   ```bash
   gcloud projects list --filter='labels.env=dev' --format='value(projectId)'
   gcloud asset search-all-resources --scope=projects/<proyecto-dev> --format='value(assetType,name)' | sort > antes-dev.txt
   wc -l antes-dev.txt
   ```
2. Pausa el workflow `apply` y confirma que nadie aplica dev. Luego destruye en orden inverso, con los pasos del runbook:
   ```bash
   export TF_STATE_BUCKET=<bucket> TF_VAR_state_bucket=<bucket>
   for dir in 5-workloads 4-projects 3-networks; do
     cd gcp-datacenter/stages/$dir/envs/dev
     terraform init -backend-config="bucket=$TF_STATE_BUCKET"
     terraform plan -destroy -out=destroy.tfplan   # revisa que solo aparezca dev
     terraform apply destroy.tfplan
     cd -
   done
   ```
   No toques `3-networks/hub`, `2-security` ni `1-org`.
3. Verifica el estado vacío y los huérfanos:
   ```bash
   cd gcp-datacenter/stages/<etapa>/envs/dev && terraform state list   # sin salida, en las tres raíces
   gcloud projects list --filter='labels.env=dev AND lifecycleState=ACTIVE'   # sin filas
   gcloud asset search-all-resources --scope=projects/<proyecto-dev> --format='value(assetType,name)'   # sin recursos activos
   ```
   Un proyecto borrado queda 30 días en `DELETE_REQUESTED`. Las llaves KMS no se borran: quedan programadas para
   destrucción (viven en `2-security`, fuera de dev).
4. Anota todo recurso que siga en pie y no sea de `3-networks/hub`, `2-security` ni `1-org`. Cada uno es un huérfano.
5. Vuelve a crear dev con el workflow `apply` y comprueba un `plan` sin cambios.

#### Resultado

- Fecha y hora (UTC):
- Duración de cada destroy (5, 4, 3):
- Recursos antes / después:
- Huérfanos encontrados:
- Estado de Terraform vacío en las tres raíces (sí/no):
- Observaciones:

### P3. Recursos manuales en prod con Cloud Asset Inventory

Cierra: G2. No hay runbook; este es el procedimiento propuesto.

1. Prepara el acceso (lectura): API `cloudasset.googleapis.com` habilitada en un proyecto de consulta y el rol
   `roles/cloudasset.viewer` en la carpeta de prod para quien consulta.
   ```bash
   gcloud services enable cloudasset.googleapis.com --project <proyecto-de-consulta>
   PROD=$(terraform -chdir=gcp-datacenter/stages/1-org output -json folder_ids | jq -r .prod)   # folders/<id>
   ```
2. Inventario completo de la carpeta de prod:
   ```bash
   gcloud asset search-all-resources --scope=$PROD --format=json > prod-assets.json
   jq length prod-assets.json
   ```
3. Recursos sin la etiqueta que Terraform pone en todo (`managed_by = "terraform"`):
   ```bash
   gcloud asset search-all-resources --scope=$PROD --query='NOT labels.managed_by=terraform' \
     --format='table(assetType,name,labels)'
   ```
   Cada fila hay que clasificarla: recurso que no admite etiquetas (por ejemplo, reglas de firewall o IAM), recurso
   administrado por Google, o recurso manual.
4. Compara contra el estado de Terraform de las raíces de prod (`3-networks/envs/prod`, `4-projects/envs/prod`,
   `5-workloads/envs/prod`, `3-networks/hub`) y de las etapas comunes que afectan prod:
   ```bash
   cd gcp-datacenter/stages/5-workloads/envs/prod
   terraform init -backend-config="bucket=$TF_STATE_BUCKET"
   terraform state list > ../../../../../estado-5-workloads-prod.txt
   ```
   Cruza el nombre de cada recurso de `prod-assets.json` con el estado. Lo que no aparezca en ningún estado es
   candidato a manual.
5. Revisa quién escribió en prod: ninguna escritura debe venir de una persona.
   ```bash
   gcloud logging read \
     'logName:"cloudaudit.googleapis.com%2Factivity" AND NOT protoPayload.authenticationInfo.principalEmail:"gserviceaccount.com"' \
     --project <proyecto-prod> --freshness 30d --format='table(timestamp,protoPayload.authenticationInfo.principalEmail,protoPayload.methodName,protoPayload.resourceName)'
   ```
   Los eventos de agentes de servicio de Google y de `break_glass` hay que explicarlos uno por uno
   ([break-glass.md](../runbooks/break-glass.md)).
6. Confirma que el último `drift` está en verde ([drift-response.md](../runbooks/drift-response.md)).

Limitación: el paso 3 depende de las etiquetas y el paso 4 de que el nombre coincida; revisa a mano lo que quede.

#### Resultado

- Fecha y hora (UTC):
- Recursos en la carpeta de prod:
- Sin etiqueta `managed_by` y clasificación (sin etiqueta posible / de Google / manual):
- Recursos fuera del estado de Terraform:
- Escrituras de personas en 30 días:
- Run id del último `drift` en verde:
- Conclusión (cero manuales: sí/no):

## Concesiones de laboratorio

Lo que el laboratorio hace distinto de producción, por qué y qué cambiaría en producción.

| Concesión | Dónde | ADR o fuente que la justifica | Qué cambiaría en producción |
|---|---|---|---|
| `compact_projects = true`: un proyecto común y uno por entorno (red, app y datos juntos) | [1-org/lab.tfvars](../../stages/1-org/lab.tfvars) | Lo justifica la cuota de 5 proyectos de la cuenta de facturación, en [despliegue-org-prueba.md](../runbooks/despliegue-org-prueba.md) (sección 2). Su efecto en IAM y en la Shared VPC, en [ADR 0025](../adr/0025-revision-iam-y-hub-spoke.md) | `false`: proyectos de red, app y datos separados por entorno, con 14 proyectos en total |
| `regional = false` en prod: GKE zonal (primario y DR) | [5-workloads/envs/prod/lab.tfvars](../../stages/5-workloads/envs/prod/lab.tfvars) | Sin ADR. Lo justifica la cuota de 12 vCPU por proyecto, que no alcanza para dos clústeres regionales (comentario de `lab.tfvars`). El contrato pide regional en prod ([CONTRATO §8](../CONTRATO.md)) | Sin `lab.tfvars`: GKE regional (por defecto en prod) y cuotas de CPU subidas |
| VPC Service Controls en dry-run (`vpc_sc_enforce = false`) | [2-security](../../stages/2-security/variables.tf) | [ADR 0006-e](../adr/0006-e-vpc-sc-dry-run.md) | Aplicar por entorno (dev, qa, prod) tras al menos una semana de logs de dry-run sin violaciones legítimas |
| `audit_retention_locked = false`: la retención del bucket de auditoría no se bloquea | [1-org/lab.tfvars](../../stages/1-org/lab.tfvars) | [CONTRATO §8](../CONTRATO.md) y [bootstrap-first-apply.md](../runbooks/bootstrap-first-apply.md) (sección de retención). Sin ADR propio | `true` (irreversible): `AUDIT_RETENTION_LOCKED` sin definir en el pipeline, como pide la especificación (retención bloqueada) |
| `deletion_protection = false` en prod | [5-workloads/envs/prod/lab.tfvars](../../stages/5-workloads/envs/prod/lab.tfvars) | Sin ADR. Comentario de `lab.tfvars` (poder destruir prod y cuidar créditos) y [CONTRATO §8](../CONTRATO.md) | `true` (por defecto en prod) en GKE, Cloud SQL y Cloud Run; el bucket deja de tener `force_destroy` |
| MIG con la imagen pública Debian 12, sin el perfil CIS | [modules/compute-mig](../../modules/compute-mig/variables.tf), `image_family` en `null` | [ADR 0018-i](../adr/0018-i-imagen-endurecida-mig.md) | Pipeline de imágenes (Packer con CIS Level 1 o imagen de Marketplace) en un proyecto de imágenes de `common`, y `image_family` apuntando a esa familia |
| Filestore no se despliega | — | [ADR 0023](../adr/0023-servicios-faltantes-y-desviaciones.md) (1 TiB mínimo, unos 200 USD al mes) | Desplegar Filestore si hay cargas con archivos compartidos |
| Cloud IDS no se despliega | — | [ADR 0023](../adr/0023-servicios-faltantes-y-desviaciones.md) (más de 1,000 USD al mes) | Desplegar Cloud IDS en las redes de prod |
| Balanceador interno no se despliega | — | [ADR 0023](../adr/0023-servicios-faltantes-y-desviaciones.md) (sin consumidor interno) | Módulo aparte cuando exista una carga interna |
| Cloud Run sin egreso a la VPC (Direct VPC) | — | [ADR 0023](../adr/0023-servicios-faltantes-y-desviaciones.md) | Activarlo con la primera carga que use Cloud SQL o Redis desde Cloud Run |
| Cloud SQL sin asociar al plan de Backup and DR | [modules/backup-dr](../../modules/backup-dr/main.tf) (`sql_instances = {}`) | [ADR 0023](../adr/0023-servicios-faltantes-y-desviaciones.md) (bóveda de Google no respalda una instancia CMEK; proveedor `google` 6.x sin CMEK en la bóveda) | Subir el proveedor a 7.x, bóveda nueva con CMEK y asociar la instancia |
| Cloud Interconnect no se despliega; el on-prem es una VPC simulada | — | [ADR 0023](../adr/0023-servicios-faltantes-y-desviaciones.md) y [ADR 0005-e](../adr/0005-e-onprem-simulado-ha-vpn.md) | Interconnect opcional (fase posterior) y HA VPN hacia el sitio físico real |

Otras desviaciones relacionadas: SCC se activa a mano en nivel Standard ([ADR 0010-g](../adr/0010-g-scc-activacion-manual-y-notificaciones.md))
y el clúster GKE DR puede quedar sin CMEK en etcd si falta la llave `gke-dr` ([ADR 0019-i](../adr/0019-i-desviaciones-cargas.md)).
El costo de producción frente a esta configuración está en [costos.md](../costos.md).
