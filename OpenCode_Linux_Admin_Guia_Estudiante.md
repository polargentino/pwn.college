# 📚 Guía Completa: OpenCode para Convertirte en Experto Administrador Linux

> **Nivel:** High School / Bachillerato Técnico  
> **Duración estimada:** 12-16 semanas (auto-guiado)  
> **Autor:** Tu asistente de IA + OpenCode  
> **Fecha:** Diciembre 2026

---

## 🎯 Índice

1. [¿Qué es OpenCode?](#1-qué-es-opencode)
2. [¿Por qué OpenCode te hace mejor SysAdmin Linux?](#2-por-qué-opencode-te-hace-mejor-sysadmin-linux)
3. [Configuración inicial: API Key de Nemotron](#3-configuración-inicial-api-key-de-nemotron)
4. [Ruta de ejercicios: De 0 a Experto](#4-ruta-de-ejercicios-de-0-a-experto)
5. [Proyecto Final Integrador](#5-proyecto-final-integrador)
6. [Rúbrica de Evaluación](#6-rúbrica-de-evaluación)
7. [Recursos Adicionales](#7-recursos-adicionales)

---

## 1. ¿Qué es OpenCode? 🤖

### Definición Sencilla
**OpenCode** es un **agente de código abierto** que vive en tu terminal. Piensa en él como un **compañero de programación experto** que:
- Entiende tu código base completo
- Ejecuta comandos reales en tu sistema
- Escribe, edita y refactoriza archivos
- Te explica conceptos mientras trabaja
- Aprende de tus preferencias

### Analogía Escolar
| Concepto Escolar | Equivalente en OpenCode |
|-----------------|------------------------|
| Profesor particular | Asistente IA que sabe Linux, redes, scripting, contenedores |
| Laboratorio de prácticas | Tu terminal real (¡rompe cosas de verdad!) |
| Tareas para casa | Ejercicios progresivos que construyes tú |
| Examen final | Proyecto integrador real |

### ¿Cómo funciona internamente?
```
┌─────────────────────────────────────────────────────────┐
│                    TU TERMINAL                          │
├─────────────────────────────────────────────────────────┤
│  OpenCode (agente)                                      │
│  ├── Lee archivos  ──► Entiende tu proyecto            │
│  ├── Ejecuta comandos  ──► ls, grep, systemctl, docker │
│  ├── Edita código  ──► write, edit, patch              │
│  └── Piensa en voz alta  ──► Te explica su razonamiento│
├─────────────────────────────────────────────────────────┤
│  Modelo LLM (Nemotron 3 Ultra / Claude / GPT / Local)  │
│  └── Recibe contexto → Genera acciones → Devuelve resultado │
└─────────────────────────────────────────────────────────┘
```

### Diferencia clave con ChatGPT/Claude Web
| Chat Web | OpenCode |
|----------|----------|
| Solo texto | **Ejecuta comandos reales** |
| Sin contexto de tu proyecto | **Lee todo tu filesystem** |
| No toca archivos | **Crea, edita, borra archivos** |
| Sesión efímera | **Persiste entre sesiones** |

---

## 2. ¿Por qué OpenCode te hace mejor SysAdmin Linux? 🐧

### Habilidades que desarrolla (mapa curricular)

```
┌────────────────────────────────────────────────────────────────┐
│              COMPETENCIAS SYSADMIN LINUX                        │
├──────────────────┬──────────────────┬──────────────────────────┤
│ FUNDAMENTOS      │ INTERMEDIO       │ AVANZADO/EXPERTO         │
├──────────────────┼──────────────────┼──────────────────────────┤
│ • Navegación FS  │ • Systemd        │ • Kubernetes             │
│ • Permisos/ACLs  │ • Redes (ip, ss) │ • Service Mesh           │
│ • Procesos       │ • Firewall       │ • Observabilidad         │
│ • Paquetes       │ • Logs (journal) │ • GitOps/ArgoCD          │
│ • Bash scripting │ • Contenedores   │ • eBPF/BCC               │
│ • SSH/Keys       │ • CI/CD básico   │ • Kernel tuning          │
│ • Vim/Nano       │ • Ansible básico │ • Ha/Clustering          │
└──────────────────┴──────────────────┴──────────────────────────┘
```

### Cómo OpenCode acelera tu aprendizaje

| Método Tradicional | Con OpenCode |
|-------------------|--------------|
| Lees tutorial → Pruebas → Te atascas → Buscas en Google | **Pides a OpenCode → Te explica + te da código que funciona** |
| Copias scripts sin entender | **OpenCode te obliga a leer el código que genera** |
| Aprendes comandos sueltos | **Conectas conceptos: "¿Por qué systemd y no cron?"** |
| Practicas en VM aislada | **Practicas en TU máquina real (con snapshots)** |
| Dudas → Foros → Esperas | **Dudas → Preguntas a OpenCode → Respuesta inmediata** |

### Filosofía de Aprendizaje: "Aprende Haciendo + Entiende Por Qué"

> **Regla de oro:** *Nunca copies código que no entiendas. Pídele a OpenCode que te lo explique línea por línea.*

---

## 3. Configuración Inicial: API Key de Nemotron 🔑

### 3.1 ¿Qué necesitas?
- Cuenta en [NVIDIA NGC](https://ngc.nvidia.com/) (gratis)
- API Key personal (nvapi-...)
- OpenCode instalado (`curl -fsSL https://opencode.ai/install | bash`)

### 3.2 Paso a paso: Conectar Nemotron 3 Ultra

#### Opción A: Configuración por archivo (Recomendada - Persistente)

```bash
# 1. Abre tu config global
nano ~/.config/opencode/opencode.json
```

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "nvidia/nvidia/nemotron-3-ultra-550b-a55b",
  "providers": {
    "nvidia": {
      "name": "NVIDIA",
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "https://integrate.api.nvidia.com/v1",
        "apiKey": "nvapi-TU_API_KEY_AQUI"
      },
      "models": {
        "nvidia/nemotron-3-ultra-550b-a55b": {
          "name": "Nemotron 3 Ultra 550B",
          "compatibility": {
            "reasoningField": "reasoning_content",
            "maxTokensField": "max_tokens"
          },
          "body": {
            "chat_template_kwargs": {
              "enable_thinking": true
            }
          },
          "limit": {
            "output": 16384
          }
        }
      }
    }
  }
}
```

> ⚠️ **Seguridad:** Nunca subas tu API key a GitHub. Usa variables de entorno en producción:
> ```json
> "apiKey": "{env:NVIDIA_API_KEY}"
> ```
> Y exporta: `export NVIDIA_API_KEY="nvapi-..."` en tu `.bashrc` o `.zshrc`.

#### Opción B: CLI Interactiva (Rápida)

```bash
opencode connect
# Selecciona "Custom" o "OpenAI Compatible"
# Base URL: https://integrate.api.nvidia.com/v1
# API Key: tu nvapi-...
# Modelo: nvidia/nemotron-3-ultra-550b-a55b
```

### 3.3 Verificar que funciona

```bash
# En terminal nueva (para que cargue el config)
opencode run --model nvidia/nvidia/nemotron-3-ultra-550b-a55b \
  "Escribe 'Hola desde Nemotron 3 Ultra' y explica qué eres en 2 líneas"
```

**Salida esperada:**
```
> build · nvidia/nemotron-3-ultra-550b-a55b
Hola desde Nemotron 3 Ultra. Soy un modelo de lenguaje de NVIDIA 
optimizado para razonamiento complejo y generación de código.
```

### 3.4 Cambiar modelo en sesión activa

```bash
# Dentro de OpenCode TUI:
/models
# Selecciona: nvidia/nvidia/nemotron-3-ultra-550b-a55b
```

---

## 4. Ruta de Ejercicios: De 0 a Experto 📈

### Metodología
- **Cada nivel** = 1-2 semanas (10-15 hrs/semana)
- **Entregable:** Script/archivo/config funcional + `README.md` explicando decisiones
- **Validación:** OpenCode revisa tu código y te da feedback
- **Progreso:** Marca ✅ cuando completes cada ejercicio

---

### 🟢 NIVEL 0: FUNDAMENTOS TERMINAL + OPENCODE (Semana 1-2)

#### Objetivo: Dominar la terminal y usar OpenCode como herramienta diaria

| # | Ejercicio | Descripción | Validación OpenCode |
|---|-----------|-------------|---------------------|
| 0.1 | **Setup completo** | Instala OpenCode, configura Nemotron, crea alias `oc=opencode` | `oc --version` |
| 0.2 | **Navegación ninja** | `cd`, `ls -la`, `tree`, `find`, `fd`, `ripgrep` - busca 10 archivos en `/etc` | `oc run "enséñame 5 trucos de find que no conocia"` |
| 0.3 | **Permisos y owners** | `chmod`, `chown`, `umask`, ACLs (`setfacl`), sticky bit - crea estructura de carpetas con permisos escalonados | `oc run "audita los permisos de mi home y sugiere mejoras"` |
| 0.4 | **Procesos y systemd** | `ps`, `top`/`htop`/`btop`, `systemctl`, `journalctl` - crea un servicio systemd simple | `oc run "crea un servicio systemd que ejecute un script cada 5 min"` |
| 0.5 | **Paquetes y repos** | `apt`/`dnf`/`pacman`, `apt-cache`, `dpkg`, añadir repos, pinning | `oc run "lista paquetes instalados manualmente vs dependencias"` |
| 0.6 | **Editor en terminal** | `vim`/`nvim` básico O `micro`/`nano` - edita 5 archivos de config reales | `oc run "configura mi vim/nvim para desarrollo Linux"` |
| 0.7 | **OpenCode diario** | Usa `oc run` para 10 tareas reales: buscar logs, limpiar cache, ver puertos | `oc run "resume qué hice hoy con 3 comandos útiles"` |

#### ✅ Checkpoint Nivel 0
- [ ] Terminal fluida (sin mouse)
- [ ] OpenCode configurado y probado
- [ ] 7 ejercicios completados con README
- [ ] Entiendes: stdin/stdout/stderr, pipes, redirección

---

### 🔵 NIVEL 1: SCRIPTING BASH + AUTOMATIZACIÓN (Semana 3-4)

#### Objetivo: Escribir scripts robustos, idempotentes y mantenibles

| # | Ejercicio | Descripción | Validación OpenCode |
|---|-----------|-------------|---------------------|
| 1.1 | **Hello World robusto** | Script con `set -euo pipefail`, logging, ayuda, validación args | `oc run "revisa mi script y añade shellcheck suggestions"` |
| 1.2 | **Backup automatizado** | `rsync` + `cron` + rotación logs + notificación email/telegram | `oc run "hazlo idempotente y añade dry-run mode"` |
| 1.3 | **User management** | Script que crea usuarios: home, shell, grupos, SSH keys, sudoers | `oc run "añade validación: usuario existe, grupos válidos, key formato"` |
| 1.4 | **Health check servidor** | CPU, RAM, disco, carga, servicios críticos → JSON + alertas | `oc run "conviértelo en daemon systemd con timer"` |
| 1.5 | **Log parser** | `awk`/`sed`/`jq` - extrae métricas de `/var/log/nginx/access.log` | `oc run "optimiza el awk para 10M líneas < 2 seg"` |
| 1.6 | **Dotfiles manager** | Stow/GNU Stow + script bootstrap para nueva máquina | `oc run "añade detección de distro y gestor de paquetes"` |
| 1.7 | **Proyecto: Server Provisioner** | Script completo que deja un VPS listo: user, ssh, firewall, docker, monitoring | `oc run "review completo: seguridad, idempotencia, logging"` |

#### ✅ Checkpoint Nivel 1
- [ ] 7 scripts en `~/scripts/` con tests
- [ ] Shellcheck limpio en todos
- [ ] Usas functions, arrays, case, getopts
- [ ] Entiendes: subshells, heredoc, traps, signals

---

### 🟡 NIVEL 2: REDES, FIREWALL, SSH HARDENING (Semana 5-6)

#### Objetivo: Dominar la conectividad y seguridad perimetral

| # | Ejercicio | Descripción | Validación OpenCode |
|---|-----------|-------------|---------------------|
| 2.1 | **Red fundamentals** | `ip`, `ss`, `netstat`, `nmcli`, `nftables`/`iptables` - diagrama tu red | `oc run "genera diagrama mermaid de mis interfaces y rutas"` |
| 2.2 | **SSH Hardening Pro** | `sshd_config`: keys only, port knocking, fail2ban, 2FA, banner | `oc run "audita mi sshd_config con CIS benchmark"` |
| 2.3 | **Firewall nftables** | Reglas: default deny, allowlists, rate limiting, logging, NAT | `oc run "convierte mis reglas iptables legacy a nftables"` |
| 2.4 | **VPN WireGuard** | Server + clients, split tunnel, DNS, kill switch, QR codes | `oc run "añade rotación automática de claves cada 90 días"` |
| 2.5 | **DNS & TLS** | `bind`/`unbound` local, `certbot`/Let's Encrypt, renovación auto | `oc run "configura DNS over TLS + DoH en mi unbound"` |
| 2.6 | **Monitoring red** | `prometheus-node-exporter`, `blackbox-exporter`, alertas | `oc run "crea reglas de alerta: latencia > 100ms, packet loss > 1%"` |
| 2.7 | **Proyecto: Bastion Host** | Servidor salto: SSH cert auth, audit log, session recording, MFA | `oc run "review arquitectura: single point of failure?"` |

#### ✅ Checkpoint Nivel 2
- [ ] nftables ruleset completo en `/etc/nftables.conf`
- [ ] SSH con certificado (no password, no key sola)
- [ ] WireGuard funcional con 3 peers
- [ ] Entiendes: TCP/IP, subnetting, MTU, conntrack

---

### 🟠 NIVEL 3: CONTENEDORES + ORQUESTACIÓN BÁSICA (Semana 7-8)

#### Objetivo: Docker/Podman + Docker Compose + Intro Kubernetes

| # | Ejercicio | Descripción | Validación OpenCode |
|---|-----------|-------------|---------------------|
| 3.1 | **Dockerfile expert** | Multi-stage, distroless, non-root, SBOM, cosign signing | `oc run "optimiza mi Dockerfile: size < 50MB, 0 vulnerabilidades"` |
| 3.2 | **Podman rootless** | Migra tus containers a Podman, systemd units, quadlet | `oc run "genera .service files para todos mis containers"` |
| 3.3 | **Compose production** | `docker-compose.yml` + `.env` + overrides + healthchecks + secrets | `oc run "añade watchtower para auto-update seguro"` |
| 3.4 | **Registry privada** | Harbor / Gitea / Nexus + cosign + Trivy scanning en CI | `oc run "configura policy: solo imágenes firmadas y escaneadas"` |
| 3.5 | **Kubernetes local** | `kind`/`k3d`/`minikube` - deploy app completa: ingress, cert-manager, PVC | `oc run "escribe manifests K8s para mi compose actual"` |
| 3.6 | **Helm charts** | Crea chart propio: values, templates, helpers, tests, deps | `oc run "añade schema validation y documentation auto"` |
| 3.7 | **Proyecto: Platform Stack** | GitLab/Gitea + Drone/Woodpecker + Registry + Monitoring en k3s | `oc run "documenta arquitectura: diagramas, flujos, runbooks"` |

#### ✅ Checkpoint Nivel 3
- [ ] 3 imágenes propias en registry firmadas
- [ ] Cluster k3s con 5+ workloads
- [ ] Helm chart publicable
- [ ] Entiendes: OCI, CRI, CNI, CSI, Pod lifecycle

---

### 🔴 NIVEL 4: AUTOMATIZACIÓN AVANZADA + IaC (Semana 9-10)

#### Objetivo: Ansible, Terraform, GitOps, Policy as Code

| # | Ejercicio | Descripción | Validación OpenCode |
|---|-----------|-------------|---------------------|
| 4.1 | **Ansible collections** | Roles modulares, dynamic inventory, vault, molecule testing | `oc run "convierte mis playbooks a collection publicable"` |
| 4.2 | **Terraform provider** | Provisiona VPS (Hetzner/DO/AWS), DNS, firewall, k3s | `oc run "añade tests con terratest para mi módulo vps"` |
| 4.3 | **GitOps ArgoCD** | App of apps, sync waves, health checks, rollback automático | `oc run "configura progressive delivery: canary + analysis"` |
| 4.4 | **Policy as Code** | `OPA/Gatekeeper` / `Kyverno` - policies: no latest, resources, labels | `oc run "escribe 10 policies para mi cluster"` |
| 4.5 | **Secrets management** | `SOPS` + `age` + `SealedSecrets` / `Vault` + `External Secrets` | `oc run "rota todos mis secrets sin downtime"` |
| 4.6 | **CI/CD Pipeline** | Woodpecker/GitHub Actions/GitLab CI: build, test, scan, deploy | `oc run "añade: dependabot, renovate, sbom generation"` |
| 4.7 | **Proyecto: Infra as Product** | Repo único: Terraform → Ansible → ArgoCD → Monitoring → Docs | `oc run "review: ¿es reproducible? ¿auditable? ¿escalable?"` |

#### ✅ Checkpoint Nivel 4
- [ ] Terraform state remoto + locking
- [ ] ArgoCD gestionando 10+ apps
- [ ] 15+ policies Kyverno/OPA
- [ ] Pipeline: commit → prod < 15 min

---

### 🟣 NIVEL 5: OBSERVABILIDAD + SRE (Semana 11-12)

#### Objetivo: Métricas, Logs, Trazas, SLI/SLO, Incident Response

| # | Ejercicio | Descripción | Validación OpenCode |
|---|-----------|-------------|---------------------|
| 5.1 | **Prometheus + Grafana** | ServiceMonitors, rules, dashboards as code (Jsonnet/Grafonnet) | `oc run "crea dashboard golden signals para cada servicio"` |
| 5.2 | **Loki + Promtail** | Labels estructurados, pipeline parsing, retention, querys LogQL | `oc run "correlaciona logs + métricas + trazas en un panel"` |
| 5.3 | **Tempo/Jaeger** | Instrumenta app Go/Python/Node, sampling, trace-to-logs | `oc run "añade exemplars: métrica → traza directa"` |
| 5.4 | **SLI/SLO/SLA** | Define 5 SLIs, calcula error budget, alertas burn rate | `oc run "genera reporte mensual automático de SLOs"` |
| 5.5 | **Alerting inteligente** | Alertmanager: inhibition, grouping, routing, silencing, webhook | `oc run "elimina alert fatigue: solo alertas accionables"` |
| 5.6 | **Chaos Engineering** | `LitmusChaos` / `Chaos Mesh` - experimentos: pod kill, latency, disk fill | `oc run "diseña game day: 4 escenarios, runbook cada uno"` |
| 5.7 | **Proyecto: Observability Stack** | Stack completo + runbooks + postmortems template + on-call rotation | `oc run "simula incidente: detection → diagnosis → resolution"` |

#### ✅ Checkpoint Nivel 5
- [ ] Dashboards as code (versionados)
- [ ] 10 SLIs con SLOs definidos
- [ ] 3 Game Days ejecutados
- [ ] MTTR < 30 min en simulacros

---

### ⚫ NIVEL 6: EXPERTO - ESPECIALIZACIÓN (Semana 13-16+)

#### Elige TU camino (mínimo 2 especializaciones)

| Camino | Ejercicios Clave | Validación OpenCode |
|--------|------------------|---------------------|
| **Platform Engineer** | Backstage, Crossplane, Cluster API, Operator SDK (Kubebuilder) | `oc run "crea operator para mi CRD custom"` |
| **Security Engineer** | Falco, eBPF (bpftrace/BCC), Trivy, Cosign, Kyverno, SPIFFE | `oc run "escribe regla Falco para detectar container escape"` |
| **Performance Engineer** | `perf`, `eBPF`, flamegraphs, kernel tuning, netem, DPDK | `oc run "optimiza latency p99 de mi stack: target < 5ms"` |
| **Data/ML Engineer** | Kafka, Flink, ClickHouse, Airflow, MLflow, Kubeflow, Ray | `oc run "deploy Kubeflow pipeline con GPU sharing"` |
| **Edge/IoT** | k3s/k0s, KubeEdge, Akri, MQTT, OPC-UA, device provisioning | `oc run "gestiona 1000 dispositivos edge con GitOps"` |

#### Proyecto Final Experto (Obligatorio)
> **Entregable:** Sistema completo documentado, testeado, monitorizado, con runbooks
> - **Alcance:** Resuelve un problema real (tu lab, un cliente imaginario, open source)
> - **Tech:** Mínimo 3 especializaciones
> - **Docs:** Arquitectura, Decisiones (ADR), Runbooks, Postmortems
> - **Demo:** 30 min presentación + Q&A

---

## 5. Proyecto Final Integrador 🏗️

### "LabSysAdmin: Tu Laboratorio Personal Como Servicio"

#### Contexto
Eres SysAdmin de una startup que da laboratorios Linux a estudiantes. Necesitas:
- Aprovisionar VMs bajo demanda (API + Web)
- Aislamiento total entre estudiantes
- Limpieza automática tras expiración
- Métricas de uso y facturación
- Acceso: SSH web (ttyweb), VNC, RDP
- Plantillas: Ubuntu, Kali, Arch, Windows (nested virt)

#### Arquitectura Objetivo
```
┌─────────────────────────────────────────────────────────────────┐
│                        USUARIO ESTUDIANTE                        │
└──────────────────────────┬──────────────────────────────────────┘
                           │ HTTPS/WS
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                    API GATEWAY (Traefik/NGINX)                   │
│  Auth (OIDC) │ Rate Limit │ TLS Term │ Router                    │
└──────────────────────────┬──────────────────────────────────────┘
                           │
           ┌───────────────┼───────────────┐
           ▼               ▼               ▼
    ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
    │ CONTROL     │ │ COMPUTE     │ │ STORAGE     │
    │ PLANE       │ │ NODES       │ │ (Ceph/MinIO)│
    │             │ │             │ │             │
    │ • API (Go)  │ │ • k3s       │ │ • Volumes   │
    │ • Scheduler │ │ • libvirt   │ │ • Backups   │
    │ • DB (SQLite│ │ • GPU pass  │ │ • Templates │
    │   /Postgres)│ │   through   │ │             │
    └─────────────┘ └─────────────┘ └─────────────┘
```

#### Fases (usa OpenCode en TODAS)

| Fase | Entregable | Tiempo | OpenCode Prompts Clave |
|------|------------|--------|------------------------|
| 1. **Infra Base** | Terraform + Ansible → 3 nodos k3s + Ceph | 2 sem | `"genera terraform para 3 VPS hetzner con k3s + ceph"` |
| 2. **API Core** | Go API: CRUD labs, auth, websockets SSH | 3 sem | `"escribe handler Go para crear VM libvirt con cloud-init"` |
| 3. **Scheduler** | Cola + affinity + GPU sharing + quotas | 2 sem | `"diseña algoritmo de bin-packing para VMs heterogéneas"` |
| 4. **Frontend** | React + ttyweb + noVNC + dashboard métricas | 2 sem | `"crea componente React para terminal web con xterm.js"` |
| 5. **Observabilidad** | Stack completo + SLIs + alertas + runbooks | 1 sem | `"configura alertas: VM stuck > 10min, disk > 80%, cpu steal > 20%"` |
| 6. **Hardening** | Network policies, seccomp, SELinux, image signing | 1 sem | `"audita superficie de ataque: ¿qué pasa si un student es root?"` |
| 7. **Documentación** | ADRs, API docs (OpenAPI), runbooks, video demo | 1 sem | `"genera OpenAPI spec desde mi código Go + ejemplos curl"` |

#### Criterios de Aprobación (Demo Day)
- [ ] Crea lab en < 60 seg
- [ ] 50 labs concurrentes sin degradación
- [ ] Limpieza automática verificada
- [ ] 0 vulnerabilidades críticas (Trivy/Gosec)
- [ ] Documentación completa (README + ADR + Runbooks)
- [ ] Código: tests > 80%, lint limpio, conventional commits

---

## 6. Rúbrica de Evaluación 📊

### Por Nivel (Auto-evaluación + OpenCode Review)

| Nivel | Criterios Técnicos (70%) | Criterios Blandos (30%) | Peso |
|-------|-------------------------|------------------------|------|
| 0 | Terminal fluida, OpenCode configurado, 7 ejercicios | Curiosidad, documenta dudas | 5% |
| 1 | Scripts robustos, shellcheck 0, tests, idempotencia | Explica decisiones, versión semántica | 10% |
| 2 | nftables, SSH certs, WireGuard, DNS/TLS | Diagramas de red, threat modeling | 15% |
| 3 | Dockerfiles <50MB, k3s 5+ workloads, Helm chart | Trade-offs documentados, security first | 20% |
| 4 | Terraform + ArgoCD + Policies + Secrets + CI/CD | ADRs, postmortems, runbooks accionables | 25% |
| 5 | SLIs/SLOs, dashboards as code, chaos engineering | Incident response, blameless culture | 15% |
| 6 | Especialización + Proyecto Final Integrador | Mentorea a otros, contribuye open source | 10% |

### Cómo usar OpenCode para auto-evaluarte

```bash
# Después de cada ejercicio:
oc run "revisa mi ejercicio X.Y contra la rúbrica: dame score 1-5 y 3 mejoras concretas"

# Antes de checkpoint:
oc run "audita mi carpeta nivel-X: ¿qué falta para pasar al siguiente nivel?"

# Proyecto final:
oc run "simula code review senior: arquitectura, seguridad, mantenibilidad, escalabilidad"
```

---

## 7. Recursos Adicionales 📖

### Documentación Oficial
- [OpenCode Docs](https://opencode.ai/docs/) - Config, providers, agents, commands
- [OpenCode Providers](https://opencode.ai/docs/providers) - Conectar cualquier LLM
- [Models.dev](https://models.dev) - Catálogo de modelos y precios

### Libros Recomendados (Gratis/Accesibles)
| Tema | Libro | Link |
|------|-------|------|
| Linux Fundamentals | *The Linux Command Line* (William Shotts) | [linuxcommand.org](http://linuxcommand.org/tlcl.php) |
| Bash Avanzado | *Bash Guide* (Greg Wooledge) | [mywiki.wooledge.org/BashGuide](https://mywiki.wooledge.org/BashGuide) |
| Systemd | *Systemd for Administrators* (Lennart Poettering) | [0pointer.net/blog/projects/systemd.html](https://0pointer.net/blog/projects/systemd.html) |
| Redes Linux | *Linux Network Administrator's Guide* | [tldp.org/LDP/nag2/](https://tldp.org/LDP/nag2/) |
| Contenedores | *Container Security* (Liz Rice) | [oreilly.com](https://www.oreilly.com/library/view/container-security/9781492056690/) |
| Kubernetes | *Kubernetes the Hard Way* (Kelsey Hightower) | [github.com/kelseyhightower/kubernetes-the-hard-way](https://github.com/kelseyhightower/kubernetes-the-hard-way) |
| SRE | *Site Reliability Engineering* (Google) | [sre.google/books/](https://sre.google/books/) |
| Observabilidad | *Observability Engineering* (Charity Majors et al.) | [oreilly.com](https://www.oreilly.com/library/view/observability-engineering/9781492076438/) |

### Comunidades y Práctica
- **OpenCode Discord:** `discord.gg/opencode`
- **Linux Journey:** [linuxjourney.com](https://linuxjourney.com/) (interactivo)
- **OverTheWire Bandit:** [overthewire.org/wargames/bandit/](https://overthewire.org/wargames/bandit/) (CTF Linux)
- **HackerRank Linux Shell:** [hackerrank.com/domains/shell](https://www.hackerrank.com/domains/shell)
- **KodeKloud:** [kodekloud.com](https://kodekloud.com/) (labs Kubernetes)
- **Strigo/LabEx:** Labs guiados con terminal real

### Certificaciones Objetivo (Roadmap)
```
┌─────────────────────────────────────────────────────────────┐
│                    CERTIFICACIONES LINUX                      │
├──────────────────┬──────────────────┬────────────────────────┤
│ ENTRY            │ ASSOCIATE        │ PROFESSIONAL           │
├──────────────────┼──────────────────┼────────────────────────┤
│ LPI Linux Essentials    │ RHCSA (EX200)     │ RHCE (EX294)         │
│ CompTIA Linux+          │ LFCS              │ CKAD (CNCF)          │
│                         │ CKA (CNCF)        │ CKS (CNCF)           │
│                         │                   │ HashiCorp Terraform  │
└──────────────────┴──────────────────┴────────────────────────┘
```
> **Tip:** Cada nivel de esta guía cubre ~70% de los objetivos del examen correspondiente.

---

## 🎓 Hoja de Ruta Personal (Completa y firma)

```
┌─────────────────────────────────────────────────────────────────┐
│           MI COMPROMISO DE APRENDIZAJE                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Nombre: _________________________________________________     │
│  Fecha inicio: ___________________________________________     │
│  Objetivo fecha fin: _____________________________________     │
│                                                                 │
│  Mi especialización elegida: _____________________________     │
│                                                                 │
│  Horas/semana comprometidas: _______                           │
│                                                                 │
│  Mi "Accountability Partner": _____________________________    │
│                                                                 │
│  Firma: _________________________   Fecha: _________________   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 💡 Consejos Pro de OpenCode para tu Viaje

```bash
# 1. Crea agents especializados (.opencode/agent/)
#    Ej: linux-admin, security-auditor, k8s-architect, performance-tuner

# 2. Usa commands para tareas repetitivas (.opencode/command/)
#    Ej: /new-script, /audit-ssh, /deploy-stack, /incident-report

# 3. Referencias vivas (.opencode/reference/)
#    Apunta a: /etc/nftables.conf, docker-compose.yml, values.yaml

# 4. Skills propias (.opencode/skill/)
#    Empaqueta tu conocimiento: hardening, provisioning, debugging

# 5. Mantén un diario de aprendizaje
oc run "añade entrada a mi LEARNING_LOG.md: qué hice, qué falló, qué aprendí"
```

---

### 🚀 ¡Empieza AHORA!

```bash
# 1. Abre OpenCode
opencode

# 2. Pide tu primer ejercicio
> "Empezamos Nivel 0. Dame el ejercicio 0.1 con criterios de aceptación 
   y cuando termine, valídame con shellcheck y sugerencias de mejora."

# 3. ¡A construir tu carrera de SysAdmin Experto!
```

---

> **"La mejor manera de predecir el futuro es implementarlo."** — *Alan Kay, adaptado para SysAdmins*
>
> **Tu terminal. Tu código. Tu carrera. OpenCode te acompaña.**

---

*Documento generado con ❤️ usando OpenCode + Nemotron 3 Ultra*  
*Versión 1.0 — Diciembre 2026 — Licencia: CC BY-SA 4.0*