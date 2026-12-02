# ADR 0025: revisión de mínimo privilegio y hub-and-spoke

- Estado: aceptada
- Fecha: 2026-12-02

## Contexto

Una revisión interna del IAM y del hub-and-spoke señaló rutas de escalación y huecos de diseño. Se contrastó cada
punto con el código. Este ADR registra cuáles se corrigen y cuáles se aceptan, con su motivo.

## Decisión

Se corrige:

- **WIF de dev y qa limitado a main.** Las SA de etapa de dev y qa aceptaban cualquier token del repositorio. Una
  rama con un workflow modificado podía aplicar en dev o qa sin PR, y `4-projects-<env>` tiene `projectIamAdmin`
  sobre su carpeta. El proveedor agrega `attribute.main` (`ref == refs/heads/main`) y esas SA solo se impersonan con
  él. La SA de plan sigue aceptando tokens de PR. Las de prod y las comunes ya exigían `prod_main` (ADR 0021-k).
- **Tres org policies más:**
  - `iam.automaticIamGrantsForDefaultServiceAccounts`: la SA default de Compute deja de recibir Editor.
  - `iam.disableServiceAccountKeyUpload`: complementa `disableServiceAccountKeyCreation`.
  - `compute.requireOsLogin`: las VM ya lo activaban por metadata.

Se acepta y se documenta:

- **La SA de plan lee todo el estado y corre desde PRs** (ADR 0008-g). El plan de PR necesita leer todas las etapas.
  - Los forks no obtienen token.
  - Solo quien tiene escritura en el repositorio puede abrir un PR desde una rama.
  - Sacar los secretos del estado (valores ephemeral o write-only) o separar una SA de plan por entorno queda como
    mejora.
- **`organizationAdmin` en 1-org.** 1-org administra el IAM de la organización, así que necesita `setIamPolicy`
  ahí. La mitigan dos cosas:
  - su SA solo se impersona desde el environment `prod` sobre main, con aprobación humana;
  - sus cambios pasan por PR con dos aprobaciones.

  `storage.admin` y `pubsub.admin` van a nivel organización porque el proyecto common y su carpeta los crea la
  propia 1-org: 0-bootstrap no tiene dónde otorgarlos más abajo.
- **Roles de carpeta que alcanzan el net-host.** En el diseño completo, el net-host vive en la carpeta del entorno.
  Por eso `compute.securityAdmin` de 5-workloads y `projectIamAdmin` de 4-projects también aplican a la red. En el
  laboratorio (`compact_projects = true`), red, app y datos son el mismo proyecto, así que la separación entre la
  etapa 3 y las etapas 4 y 5 no existe por diseño, y la Shared VPC es nominal. Para el diseño completo, la mejora
  es otorgar esos roles por proyecto (app y data) o mover el net-host a una subcarpeta.
- **`xpnAdmin` en 3-networks y en 4-projects.** No es duplicado:
  - 3-networks habilita el proyecto host;
  - 4-projects adjunta los proyectos de servicio y da IAM sobre las subredes.
- **`iam.allowedPolicyMemberDomains` apagada en el laboratorio.** Los integrantes usan cuentas de Gmail, fuera del
  dominio de la organización. Activarla con el customer ID les quitaría el acceso.
- **`compute.restrictVpnPeerIPs` no se aplica.** El on-prem es una VPC simulada con HA VPN (ADR 0005-e), y sus IPs
  públicas las asigna GCP al crear el gateway.
- **Salida descentralizada y sin inspección.**
  - Cada spoke tiene su Cloud NAT (ADR 0001).
  - El hub enruta (NCC STAR) y no inspecciona: no hay Cloud NGFW, NVA ni Secure Web Proxy.
  - El egress de las VPC queda en allow por defecto.
  - El firewall del on-prem simulado acepta `10.0.0.0/8`.

  En un despliegue bancario real, la salida debería pasar por el hub con inspección (Cloud NGFW Enterprise o Secure
  Web Proxy), con reglas de egress por entorno. Su costo y alcance quedan fuera de esta entrega.
- **Cloud SQL y Memorystore no son alcanzables desde on-prem.** Usan peering de PSA, y NCC no transita peerings sin
  un producer VPC spoke. La entrega no pide ese acceso. Si se pidiera, se agrega el spoke de productor.
- **`devops` y `developers` con los mismos roles de lectura** (ADR 0009-g). En GCP ninguno escribe. Se diferencian en
  el repositorio: `gcp-devops` es code owner de las etapas 4 y 5 y aprueba sus PR (ADR 0017-j); `developers`, no.
- **Break-glass con membresía de grupo y no Privileged Access Manager**, como ya decidió ADR 0009-g.
- **WIF valida el nombre del repositorio y no `repository_id`.** Renombrar o transferir el repositorio requiere
  ser administrador, y obliga a actualizar `github_repository` de todos modos.

## Consecuencias

- Un workflow lanzado desde otra rama ya no puede impersonar las SA de etapa de dev y qa.
- El cambio de WIF requiere aplicar 0-bootstrap a mano, igual que su primer apply.
- Las org policies nuevas solo afectan a proyectos y VM nuevos o a cambios futuros. Las VM actuales ya usan OS Login.
