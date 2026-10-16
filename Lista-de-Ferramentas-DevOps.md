<html>
<body>
<!--StartFragment--><html><head></head><body><p>Ferramentas livres usadas na trilha CI/CD/DevOps do <strong>kpi-academico</strong> (etapas 0 a 7), agrupadas pela fase do ciclo DevOps em que aparecem. Para cada uma: o que ela faz <strong>neste projeto</strong>, a etapa em que entrou e o link para a documentação oficial.</p>
<blockquote>
<p>As versões são <strong>fixas</strong> no próprio repositório: estação de trabalho em <code>infra/ansible/estacao-devops.yml</code>, charts em <code>infra/tofu/variables.tf</code>, provedores em <code>infra/tofu/.terraform.lock.hcl</code>, Actions fixadas por SHA nos workflows e dependências Python no <code>uv.lock</code>.</p>
</blockquote>
<p><strong>Sumário:</strong> <a href="https://claude.ai/chat/e2888f88-9217-4b0b-9fb9-bf3929b3ab7e#1-esta%C3%A7%C3%A3o-de-trabalho">Estação de trabalho</a> · <a href="https://claude.ai/chat/e2888f88-9217-4b0b-9fb9-bf3929b3ab7e#2-planejamento-e-colabora%C3%A7%C3%A3o">Planejamento e colaboração</a> · <a href="https://claude.ai/chat/e2888f88-9217-4b0b-9fb9-bf3929b3ab7e#3-aplica%C3%A7%C3%A3o-stack-do-kpi-academico">Aplicação</a> · <a href="https://claude.ai/chat/e2888f88-9217-4b0b-9fb9-bf3929b3ab7e#4-c%C3%B3digo-e-qualidade">Código e qualidade</a> · <a href="https://claude.ai/chat/e2888f88-9217-4b0b-9fb9-bf3929b3ab7e#5-integra%C3%A7%C3%A3o-cont%C3%ADnua-e-automa%C3%A7%C3%A3o">Integração contínua</a> · <a href="https://claude.ai/chat/e2888f88-9217-4b0b-9fb9-bf3929b3ab7e#6-seguran%C3%A7a-devsecops">DevSecOps</a> · <a href="https://claude.ai/chat/e2888f88-9217-4b0b-9fb9-bf3929b3ab7e#7-empacotamento-e-cadeia-de-suprimentos">Empacotamento e cadeia de suprimentos</a> · <a href="https://claude.ai/chat/e2888f88-9217-4b0b-9fb9-bf3929b3ab7e#8-infraestrutura-como-c%C3%B3digo-e-kubernetes">Infraestrutura como código</a> · <a href="https://claude.ai/chat/e2888f88-9217-4b0b-9fb9-bf3929b3ab7e#9-gitops-e-entrega-cont%C3%ADnua">GitOps e entrega</a> · <a href="https://claude.ai/chat/e2888f88-9217-4b0b-9fb9-bf3929b3ab7e#10-observabilidade-e-resili%C3%AAncia-j%C3%A1-instaladas">Observabilidade e resiliência</a> · <a href="https://claude.ai/chat/e2888f88-9217-4b0b-9fb9-bf3929b3ab7e#11-pr%C3%B3ximas-etapas-8-a-10">Próximas etapas</a></p>
<hr>
<h2>1. Estação de trabalho</h2>

Ferramenta | Para que serve na trilha | Etapa | Documentação
-- | -- | -- | --
WSL2 (Ubuntu) | Ambiente Linux dentro do Windows, onde roda toda a trilha (Makefile, Docker, k3d, Ansible). | 0 | learn.microsoft.com/windows/wsl
Docker Desktop | Motor de containers no Windows, integrado ao WSL. Nunca instale outro Docker dentro do Ubuntu. | 0 | docs.docker.com/desktop
Git | Controle de versão de código, infraestrutura, políticas e segredos criptografados. | 0 | git-scm.com/doc
GNU Make | Atalhos padronizados (make teste, make cluster, make segredos-aplicar…). | 0 | gnu.org/software/make/manual
uv | Gerencia o Python, as dependências travadas (uv.lock) e ferramentas avulsas (uvx). | 0 | docs.astral.sh/uv
GitHub CLI (gh) | PRs, issues, execuções do Actions e verificação de atestações pelo terminal. Instale pelo repositório oficial (2.49+). | 0, 5 | cli.github.com/manual
Ansible | Prepara a estação de forma idempotente, com versões fixas (make estacao). | 0, 6 | docs.ansible.com


<hr>
<p><em>Mantenha esta página atualizada a cada etapa. Ao adotar uma ferramenta nova, registre o que ela faz <strong>neste projeto</strong>, não só o que ela é.</em></p></body></html><!--EndFragment-->
</body>
</html>Ferramentas livres usadas na trilha CI/CD/DevOps do **kpi-academico** (etapas 0 a 7), agrupadas pela fase do ciclo DevOps em que aparecem. Para cada uma: o que ela faz **neste projeto**, a etapa em que entrou e o link para a documentação oficial.

> As versões são **fixas** no próprio repositório: estação de trabalho em `infra/ansible/estacao-devops.yml`, charts em `infra/tofu/variables.tf`, provedores em `infra/tofu/.terraform.lock.hcl`, Actions fixadas por SHA nos workflows e dependências Python no `uv.lock`.

**Sumário:** [[Estação de trabalho](https://claude.ai/chat/e2888f88-9217-4b0b-9fb9-bf3929b3ab7e#1-esta%C3%A7%C3%A3o-de-trabalho)](#1-estação-de-trabalho) · [[Planejamento e colaboração](https://claude.ai/chat/e2888f88-9217-4b0b-9fb9-bf3929b3ab7e#2-planejamento-e-colabora%C3%A7%C3%A3o)](#2-planejamento-e-colaboração) · [[Aplicação](https://claude.ai/chat/e2888f88-9217-4b0b-9fb9-bf3929b3ab7e#3-aplica%C3%A7%C3%A3o-stack-do-kpi-academico)](#3-aplicação-stack-do-kpi-academico) · [[Código e qualidade](https://claude.ai/chat/e2888f88-9217-4b0b-9fb9-bf3929b3ab7e#4-c%C3%B3digo-e-qualidade)](#4-código-e-qualidade) · [[Integração contínua](https://claude.ai/chat/e2888f88-9217-4b0b-9fb9-bf3929b3ab7e#5-integra%C3%A7%C3%A3o-cont%C3%ADnua-e-automa%C3%A7%C3%A3o)](#5-integração-contínua-e-automação) · [[DevSecOps](https://claude.ai/chat/e2888f88-9217-4b0b-9fb9-bf3929b3ab7e#6-seguran%C3%A7a-devsecops)](#6-segurança-devsecops) · [[Empacotamento e cadeia de suprimentos](https://claude.ai/chat/e2888f88-9217-4b0b-9fb9-bf3929b3ab7e#7-empacotamento-e-cadeia-de-suprimentos)](#7-empacotamento-e-cadeia-de-suprimentos) · [[Infraestrutura como código](https://claude.ai/chat/e2888f88-9217-4b0b-9fb9-bf3929b3ab7e#8-infraestrutura-como-c%C3%B3digo-e-kubernetes)](#8-infraestrutura-como-código-e-kubernetes) · [[GitOps e entrega](https://claude.ai/chat/e2888f88-9217-4b0b-9fb9-bf3929b3ab7e#9-gitops-e-entrega-cont%C3%ADnua)](#9-gitops-e-entrega-contínua) · [[Observabilidade e resiliência](https://claude.ai/chat/e2888f88-9217-4b0b-9fb9-bf3929b3ab7e#10-observabilidade-e-resili%C3%AAncia-j%C3%A1-instaladas)](#10-observabilidade-e-resiliência-já-instaladas) · [[Próximas etapas](https://claude.ai/chat/e2888f88-9217-4b0b-9fb9-bf3929b3ab7e#11-pr%C3%B3ximas-etapas-8-a-10)](#11-próximas-etapas-8-a-10)

---

## 1. Estação de trabalho

| Ferramenta | Para que serve na trilha | Etapa | Documentação |
|---|---|---|---|
| **WSL2 (Ubuntu)** | Ambiente Linux dentro do Windows, onde roda toda a trilha (Makefile, Docker, k3d, Ansible). | 0 | [[learn.microsoft.com/windows/wsl](https://learn.microsoft.com/windows/wsl/)](https://learn.microsoft.com/windows/wsl/) |
| **Docker Desktop** | Motor de containers no Windows, integrado ao WSL. Nunca instale outro Docker dentro do Ubuntu. | 0 | [[docs.docker.com/desktop](https://docs.docker.com/desktop/)](https://docs.docker.com/desktop/) |
| **Git** | Controle de versão de código, infraestrutura, políticas e segredos criptografados. | 0 | [[git-scm.com/doc](https://git-scm.com/doc)](https://git-scm.com/doc) |
| **GNU Make** | Atalhos padronizados (`make teste`, `make cluster`, `make segredos-aplicar`…). | 0 | [[gnu.org/software/make/manual](https://www.gnu.org/software/make/manual/)](https://www.gnu.org/software/make/manual/) |
| **uv** | Gerencia o Python, as dependências travadas (`uv.lock`) e ferramentas avulsas (`uvx`). | 0 | [[docs.astral.sh/uv](https://docs.astral.sh/uv/)](https://docs.astral.sh/uv/) |
| **GitHub CLI (gh)** | PRs, issues, execuções do Actions e verificação de atestações pelo terminal. Instale pelo repositório oficial (2.49+). | 0, 5 | [[cli.github.com/manual](https://cli.github.com/manual/)](https://cli.github.com/manual/) |
| **Ansible** | Prepara a estação de forma idempotente, com versões fixas (`make estacao`). | 0, 6 | [[docs.ansible.com](https://docs.ansible.com/)](https://docs.ansible.com/) |

## 2. Planejamento e colaboração

| Ferramenta | Para que serve na trilha | Etapa | Documentação |
|---|---|---|---|
| **GitHub** (repositório, Issues, Pull Requests) | Fonte única da verdade e fluxo issue → branch → PR → merge. | 1 | [[docs.github.com](https://docs.github.com/)](https://docs.github.com/) |
| **GitHub Projects** | Quadro com uma issue por etapa da trilha (backlog → em andamento → concluído). | 1 | [[Projects](https://docs.github.com/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects)](https://docs.github.com/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects) |
| **[Rulesets](https://docs.github.com/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets)** | Protegem a `main`: PR obrigatório, checks obrigatórios, commits assinados, histórico linear, CodeQL. | 0 | [Rulesets](https://docs.github.com/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets) |
| **CODEOWNERS** | Define quem revisa cada parte do repositório. | 0 | [[Code owners](https://docs.github.com/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)](https://docs.github.com/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners) |
| **Assinatura de commits (SSH)** | Garante a autoria dos commits (selo *Verified*). | 0 | [[Commit signature verification](https://docs.github.com/authentication/managing-commit-signature-verification/about-commit-signature-verification)](https://docs.github.com/authentication/managing-commit-signature-verification/about-commit-signature-verification) |
| **Conventional Commits** | Padrão de mensagens (`feat:`, `fix:`…) que alimenta changelog e versão. | 1 | [[conventionalcommits.org](https://www.conventionalcommits.org/pt-br/v1.0.0/)](https://www.conventionalcommits.org/pt-br/v1.0.0/) |

## 3. Aplicação (stack do kpi-academico)

| Ferramenta | Para que serve na trilha | Etapa | Documentação |
|---|---|---|---|
| **Python** | Linguagem da API de indicadores. | 1 | [[docs.python.org](https://docs.python.org/3/)](https://docs.python.org/3/) |
| **FastAPI** | Framework da API REST, com documentação interativa em `/docs`. | 1 | [[fastapi.tiangolo.com](https://fastapi.tiangolo.com/)](https://fastapi.tiangolo.com/) |
| **Pydantic** | Validação de dados de entrada e configuração por variáveis de ambiente. | 1 | [[docs.pydantic.dev](https://docs.pydantic.dev/)](https://docs.pydantic.dev/) |
| **SQLAlchemy** | Acesso ao banco (ORM). | 1 | [[docs.sqlalchemy.org](https://docs.sqlalchemy.org/)](https://docs.sqlalchemy.org/) |
| **Alembic** | Migrações versionadas do banco, com teste de sincronia e de downgrade. | 2 | [[alembic.sqlalchemy.org](https://alembic.sqlalchemy.org/)](https://alembic.sqlalchemy.org/) |
| **PostgreSQL** | Banco de dados (compose, testes de integração e cluster). | 2, 4 | [[postgresql.org/docs](https://www.postgresql.org/docs/)](https://www.postgresql.org/docs/) |
| **OpenTelemetry** | Instrumentação de traces da API (visualizados no Tempo na etapa 9). | 1 | [[opentelemetry.io/docs](https://opentelemetry.io/docs/)](https://opentelemetry.io/docs/) |

## 4. Código e qualidade

| Ferramenta | Para que serve na trilha | Etapa | Documentação |
|---|---|---|---|
| **pre-commit** | Roda os verificadores a cada commit, antes de o código sair da máquina. | 1 | [[pre-commit.com](https://pre-commit.com/)](https://pre-commit.com/) |
| **Ruff** | Lint e formatação de Python, incluindo regras de segurança (bandit, ex.: S608). | 1 | [[docs.astral.sh/ruff](https://docs.astral.sh/ruff/)](https://docs.astral.sh/ruff/) |
| **conventional-pre-commit** | Recusa mensagens de commit fora do padrão Conventional Commits. | 1 | [[github.com/compilerla/conventional-pre-commit](https://github.com/compilerla/conventional-pre-commit)](https://github.com/compilerla/conventional-pre-commit) |
| **mypy** | Checagem estática de tipos em modo *strict*. | 2 | [[mypy.readthedocs.io](https://mypy.readthedocs.io/)](https://mypy.readthedocs.io/) |
| **pytest** | Testes unitários, de API e de migração. | 1, 2 | [[docs.pytest.org](https://docs.pytest.org/)](https://docs.pytest.org/) |
| **coverage.py** (pytest-cov) | Mede a cobertura e reprova abaixo de 85%. | 2 | [[coverage.readthedocs.io](https://coverage.readthedocs.io/)](https://coverage.readthedocs.io/) |
| **Testcontainers** | Sobe um PostgreSQL real nos testes de integração. | 2 | [[testcontainers-python.readthedocs.io](https://testcontainers-python.readthedocs.io/)](https://testcontainers-python.readthedocs.io/) |
| **actionlint** | Valida a sintaxe e os scripts dos workflows do GitHub Actions. | 1 | [[github.com/rhysd/actionlint](https://github.com/rhysd/actionlint)](https://github.com/rhysd/actionlint) |
| **SonarQube Cloud** *(opcional)* | Quality Gate de qualidade de código no PR (exige `SONAR_TOKEN`). | 2 | [[docs.sonarsource.com/sonarqube-cloud](https://docs.sonarsource.com/sonarqube-cloud/)](https://docs.sonarsource.com/sonarqube-cloud/) |

## 5. Integração contínua e automação

| Ferramenta | Para que serve na trilha | Etapa | Documentação |
|---|---|---|---|
| **GitHub Actions** | Executa CI, segurança, release, IaC e promoção a cada PR e merge. | 2 | [[docs.github.com/actions](https://docs.github.com/actions)](https://docs.github.com/actions) |
| **Harden-Runner** (StepSecurity) | Audita o tráfego de rede dos jobs do CI. | 2 | [[github.com/step-security/harden-runner](https://github.com/step-security/harden-runner)](https://github.com/step-security/harden-runner) |
| **release-please** | Gera versão semântica, CHANGELOG e GitHub Release a partir dos commits. | 5 | [[github.com/googleapis/release-please](https://github.com/googleapis/release-please)](https://github.com/googleapis/release-please) |
| **Dependabot** | Abre PRs de atualização de dependências, Actions e imagens (com regras de `ignore`). | 3 | [[docs.github.com/code-security/dependabot](https://docs.github.com/code-security/dependabot)](https://docs.github.com/code-security/dependabot) |
| **GitHub App** + `create-github-app-token` | Token de 1 hora que permite aos PRs automáticos dispararem o CI. | 5 | [[github.com/actions/create-github-app-token](https://github.com/actions/create-github-app-token)](https://github.com/actions/create-github-app-token) |
| **create-pull-request** | Abre os PRs de deploy (GitOps) com commits assinados. | 5, 7 | [[github.com/peter-evans/create-pull-request](https://github.com/peter-evans/create-pull-request)](https://github.com/peter-evans/create-pull-request) |
| **GitHub Environments** | Aprovação humana obrigatória antes de promover para produção. | 7 | [[Environments](https://docs.github.com/actions/managing-workflow-runs-and-deployments/managing-deployments/managing-environments-for-deployment)](https://docs.github.com/actions/managing-workflow-runs-and-deployments/managing-deployments/managing-environments-for-deployment) |

## 6. Segurança (DevSecOps)

| Ferramenta | Para que serve na trilha | Etapa | Documentação |
|---|---|---|---|
| **CodeQL** | Análise estática de segurança (SAST) do Python e dos workflows; bloqueia o merge em alertas altos. | 3 | [[codeql.github.com/docs](https://codeql.github.com/docs/)](https://codeql.github.com/docs/) |
| **Gitleaks** | Detecta segredos no código e no histórico do Git. | 1, 3 | [[github.com/gitleaks/gitleaks](https://github.com/gitleaks/gitleaks)](https://github.com/gitleaks/gitleaks) |
| **Secret scanning / Push protection** | Detecção de segredos e bloqueio de push no próprio GitHub. | 3 | [[Secret scanning](https://docs.github.com/code-security/secret-scanning)](https://docs.github.com/code-security/secret-scanning) |
| **pip-audit** | Procura CVEs nas dependências Python travadas (SCA). | 3 | [[github.com/pypa/pip-audit](https://github.com/pypa/pip-audit)](https://github.com/pypa/pip-audit) |
| **Dependency Review** | Bloqueia PRs que introduzem dependências vulneráveis ou licenças proibidas. | 3 | [[Dependency review](https://docs.github.com/code-security/supply-chain-security/understanding-your-software-supply-chain/about-dependency-review)](https://docs.github.com/code-security/supply-chain-security/understanding-your-software-supply-chain/about-dependency-review) |
| **Trivy** | Varre a imagem, o repositório e as configurações em busca de CVEs e erros. | 3, 4 | [[trivy.dev](https://trivy.dev/)](https://trivy.dev/) |
| **Checkov** | Verifica erros de segurança em Dockerfile, Kubernetes, OpenTofu e workflows. | 3 | [[checkov.io](https://www.checkov.io/)](https://www.checkov.io/) |
| **Hadolint** | Lint de boas práticas do Dockerfile. | 3 | [[github.com/hadolint/hadolint](https://github.com/hadolint/hadolint)](https://github.com/hadolint/hadolint) |
| **OpenSSF Scorecard** | Avalia as práticas de segurança do repositório (nota pública). | 3 | [[scorecard.dev](https://scorecard.dev/)](https://scorecard.dev/) |

## 7. Empacotamento e cadeia de suprimentos

| Ferramenta | Para que serve na trilha | Etapa | Documentação |
|---|---|---|---|
| **Docker** (Dockerfile multi-stage) | Imagem pequena, sem root e sem pip, com cache de camadas. | 4 | [[Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)](https://docs.docker.com/build/building/multi-stage/) |
| **Docker Buildx** | Build multiarquitetura (amd64 + arm64) com cache no Actions. | 4, 5 | [[docs.docker.com/build](https://docs.docker.com/build/)](https://docs.docker.com/build/) |
| **Docker Compose** | Ambiente local completo: PostgreSQL → migração → API. | 4 | [[docs.docker.com/compose](https://docs.docker.com/compose/)](https://docs.docker.com/compose/) |
| **GitHub Container Registry (GHCR)** | Registro público das imagens versionadas. | 5 | [[Container registry](https://docs.github.com/packages/working-with-a-github-packages-registry/working-with-the-container-registry)](https://docs.github.com/packages/working-with-a-github-packages-registry/working-with-the-container-registry) |
| **Syft** | Gera o SBOM (inventário de componentes) de cada imagem. | 5 | [[github.com/anchore/syft](https://github.com/anchore/syft)](https://github.com/anchore/syft) |
| **SPDX** | Formato padrão do SBOM anexado a cada release. | 5 | [[spdx.dev](https://spdx.dev/)](https://spdx.dev/) |
| **Cosign / Sigstore** | Assinatura *keyless* da imagem (OIDC, sem chave guardada) e verificação. | 5, 7 | [[docs.sigstore.dev/cosign](https://docs.sigstore.dev/cosign/)](https://docs.sigstore.dev/cosign/) |
| **Artifact Attestations** | Atestações de proveniência e de SBOM, verificáveis com `gh attestation verify`. | 5 | [[Artifact attestations](https://docs.github.com/actions/security-for-github-actions/using-artifact-attestations)](https://docs.github.com/actions/security-for-github-actions/using-artifact-attestations) |
| **SLSA** | Framework de proveniência da cadeia de suprimentos usado nas atestações. | 5 | [[slsa.dev](https://slsa.dev/)](https://slsa.dev/) |

## 8. Infraestrutura como código e Kubernetes

| Ferramenta | Para que serve na trilha | Etapa | Documentação |
|---|---|---|---|
| **Kubernetes / kubectl** | Plataforma de execução e seu cliente de linha de comando. | 6 | [[kubernetes.io/docs](https://kubernetes.io/docs/)](https://kubernetes.io/docs/) |
| **k3s** | Distribuição leve de Kubernetes usada pelos nós do cluster local. | 6 | [[docs.k3s.io](https://docs.k3s.io/)](https://docs.k3s.io/) |
| **k3d** | Cria o cluster k3s em containers Docker a partir de um arquivo (`infra/k3d/cluster.yaml`). | 6 | [[k3d.io](https://k3d.io/)](https://k3d.io/) |
| **OpenTofu** | IaC da plataforma: plano, aplicação, detecção de drift e recriação do zero. | 6 | [[opentofu.org/docs](https://opentofu.org/docs/)](https://opentofu.org/docs/) |
| **Helm** | Instala os componentes da plataforma via charts (acionado pelo OpenTofu). | 6 | [[helm.sh/docs](https://helm.sh/docs/)](https://helm.sh/docs/) |
| **TFLint** | Lint do código OpenTofu no CI. | 6 | [[github.com/terraform-linters/tflint](https://github.com/terraform-linters/tflint)](https://github.com/terraform-linters/tflint) |
| **Kustomize** | Base + overlays (dev/prod) dos manifestos da aplicação. | 7 | [[Kustomize](https://kubectl.docs.kubernetes.io/references/kustomize/)](https://kubectl.docs.kubernetes.io/references/kustomize/) |
| **kubeconform** | Valida os manifestos renderizados contra os schemas no CI. | 7 | [[github.com/yannh/kubeconform](https://github.com/yannh/kubeconform)](https://github.com/yannh/kubeconform) |
| **Traefik** | Ingress controller do k3s (`*.localhost:8080`). | 6 | [[doc.traefik.io/traefik](https://doc.traefik.io/traefik/)](https://doc.traefik.io/traefik/) |
| **Pod Security Standards** | Nível `restricted` nos namespaces da aplicação. | 6, 7 | [[Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)](https://kubernetes.io/docs/concepts/security/pod-security-standards/) |

## 9. GitOps e entrega contínua

| Ferramenta | Para que serve na trilha | Etapa | Documentação |
|---|---|---|---|
| **Argo CD** | Mantém o cluster igual ao Git (sync em ondas, *selfHeal*, AppProject). | 7 | [[argo-cd.readthedocs.io](https://argo-cd.readthedocs.io/)](https://argo-cd.readthedocs.io/) |
| **Argo Rollouts** | Deploy canary (dev: 50% → pausa → 100%); análise de métricas na etapa 8. | 7 | [[argoproj.github.io/argo-rollouts](https://argoproj.github.io/argo-rollouts/)](https://argoproj.github.io/argo-rollouts/) |
| **Kyverno** | Políticas como código no cluster: segurança de pods, boas práticas e **verificação de assinatura** das imagens. | 7 | [[kyverno.io/docs](https://kyverno.io/docs/)](https://kyverno.io/docs/) |
| **SOPS** | Criptografa os valores dos segredos dentro do Git. | 7 | [[getsops.io/docs](https://getsops.io/docs/)](https://getsops.io/docs/) |
| **age** | Chaves de criptografia usadas pelo SOPS (a privada fica fora do Git). | 7 | [[github.com/FiloSottile/age](https://github.com/FiloSottile/age)](https://github.com/FiloSottile/age) |

## 10. Observabilidade e resiliência (já instaladas)

Instaladas pelo OpenTofu na etapa 6. O uso aprofundado vem nas etapas 9 e 10.

| Ferramenta | Para que serve na trilha | Etapa | Documentação |
|---|---|---|---|
| **Prometheus** (kube-prometheus-stack) | Coleta de métricas da plataforma e da API. | 6 → 9 | [[prometheus.io/docs](https://prometheus.io/docs/)](https://prometheus.io/docs/) |
| **Alertmanager** | Roteamento dos alertas baseados em SLOs. | 6 → 9 | [[Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/)](https://prometheus.io/docs/alerting/latest/alertmanager/) |
| **Grafana** | Painéis com Prometheus, Loki e Tempo pré-configurados. | 6 → 9 | [[grafana.com/docs/grafana](https://grafana.com/docs/grafana/latest/)](https://grafana.com/docs/grafana/latest/) |
| **Loki** | Armazenamento e consulta dos logs JSON da API. | 6 → 9 | [[grafana.com/docs/loki](https://grafana.com/docs/loki/latest/)](https://grafana.com/docs/loki/latest/) |
| **Grafana Alloy** | Coletor que envia os logs dos pods para o Loki. | 6 → 9 | [[grafana.com/docs/alloy](https://grafana.com/docs/alloy/latest/)](https://grafana.com/docs/alloy/latest/) |
| **Tempo** | Armazenamento dos traces (do log com `trace_id` ao trace completo). | 6 → 9 | [[grafana.com/docs/tempo](https://grafana.com/docs/tempo/latest/)](https://grafana.com/docs/tempo/latest/) |
| **Chaos Mesh** | Engenharia do caos (derrubar pods e testar a resiliência). | 6 → 10 | [[chaos-mesh.org/docs](https://chaos-mesh.org/docs/)](https://chaos-mesh.org/docs/) |

## 11. Próximas etapas (8 a 10)

Já presentes no repositório e exploradas nas etapas seguintes.

| Ferramenta | Para que serve na trilha | Etapa | Documentação |
|---|---|---|---|
| **Unleash** | Feature flags: separar deploy de liberação. | 8 | [[docs.getunleash.io](https://docs.getunleash.io/)](https://docs.getunleash.io/) |
| **OWASP ZAP** | Teste dinâmico de segurança (DAST) da aplicação em execução. | 8 | [[zaproxy.org/docs](https://www.zaproxy.org/docs/)](https://www.zaproxy.org/docs/) |
| **Grafana k6** | Teste de carga e de desempenho. | 8 | [[grafana.com/docs/k6](https://grafana.com/docs/k6/latest/)](https://grafana.com/docs/k6/latest/) |
| **Apache DevLake** | Métricas DORA do time. | 10 | [[devlake.apache.org](https://devlake.apache.org/)](https://devlake.apache.org/) |
| **Backstage** | Catálogo de serviços (`catalog-info.yaml`). | 10 | [[backstage.io/docs](https://backstage.io/docs/)](https://backstage.io/docs/) |

---

*Mantenha esta página atualizada a cada etapa. Ao adotar uma ferramenta nova, registre o que ela faz **neste projeto**, não só o que ela é.*