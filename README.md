# 🏛️ Themis AI — plataforma local de governança de IA e privacidade sob a LGPD, da detecção de PII ao RIPD e ao relatório de segurança de modelos

### Python · FastAPI · Streamlit · LGPD · AI Governance · Privacy Engineering

[![tests](https://github.com/Yuri-Fernando/ThemisAI/actions/workflows/tests.yml/badge.svg)](https://github.com/Yuri-Fernando/ThemisAI/actions/workflows/tests.yml)
![testes](https://img.shields.io/badge/testes-523-0a8a0a)
![cobertura](https://img.shields.io/badge/cobertura-96%25-2a78d6)
![versão](https://img.shields.io/badge/vers%C3%A3o-v0.6.0%20%2B%20unreleased-4a5563) ![license](https://img.shields.io/badge/license-MIT-4a5563)

## Status

🟡 **Em desenvolvimento — núcleo completo e testado localmente (523 testes),
deploy público ainda pendente.**

## Descrição / Contexto

**Pesquisa / P&D — Projeto em desenvolvimento contínuo.**

Plataforma de governança de IA e privacidade sob a LGPD: detecta dados
pessoais/sensíveis, avalia risco regulatório, gera automaticamente o RIPD
(Relatório de Impacto à Proteção de Dados) e audita fairness, segurança de
prompt e privacidade de sistemas de decisão automatizada — motor 100% local
e determinístico, sem chamada a LLM em nenhum ponto de decisão.

Nasceu de uma vaga pública de P&D em Governança de Dados e IA. **Não é
software de nenhuma empresa específica** — é uma plataforma construída
inteiramente como peça de portfólio, para demonstrar competências reais de
engenharia de governança de IA (compliance, fairness, segurança,
privacidade diferencial, verificação formal).

> **Sobre o nome:** o projeto começou como "AthenaGov AI" e foi renomeado
> para **Themis AI** quando o escopo já cobria compliance LGPD, fairness,
> segurança, privacidade diferencial e verificação formal — Têmis, deusa
> grega da lei, da ordem e da justiça, comunica melhor "governança e
> justiça algorítmica" do que o nome original, mantendo a mesma linha
> mitológica grega (Athena → Têmis). Discussão completa (opções
> consideradas, critérios de decisão, execução) em [NAMING.md](NAMING.md).

---

## 🧭 Origem do Projeto

O ponto de partida foi uma vaga pública de P&D em Governança de Dados e IA. Um brainstorm inicial
expandiu o projeto para 40 capacidades em 18 camadas, incluindo itens de pesquisa de fronteira. A
decisão registrada em [`docs/decisions/0001-scope-v1.md`](docs/decisions/0001-scope-v1.md) definiu
como transformar isso em engenharia honesta:

1. o **V1** (10 módulos: Policy Engine, PII Detection, Prompt Security, Explainability, Trust
   Score, Audit Logs, Regulatory RAG, RIPD Engine, Governance Copilot, Dashboard) seria
   implementado com código, testes automatizados e notebook de dev-log por módulo;
2. o motor de IA seria 100% local (sentence-transformers + Chroma + spaCy/regex), sem chave de
   API;
3. capacidades de fronteira só entrariam quando houvesse um núcleo genuinamente codificável —
   sempre reescopadas, nunca fingindo a coisa inteira.

As fases seguintes (V2 a V7) estão no Roadmap e no [CHANGELOG](CHANGELOG.md).

---

## 🎯 Objetivo

- Automatizar o mapeamento de risco LGPD de projetos de IA, hoje feito
  manualmente;
- Detectar dado pessoal/sensível em texto e documentos de forma
  determinística e auditável;
- Gerar a RIPD automaticamente, compondo os módulos de política, PII,
  segurança e score de confiança;
- Auditar equidade (fairness), segurança de prompt e privacidade de
  sistemas de decisão automatizada com testes estatísticos reais;
- Provar, com testes reais (não simulados), que cada capacidade funciona —
  inclusive quando o teste revela um bug de verdade.

---

## 🔬 Linha de Pesquisa / Desenvolvimento

- Compliance LGPD automatizado (classificação de dado, base legal, RIPD);
- Fairness/equidade algorítmica (disparate impact, Paradoxo de Simpson,
  significância estatística);
- Segurança de prompt e red-teaming (prompt injection, jailbreak,
  exfiltração, ofuscação);
- Privacidade diferencial (mecanismo de Laplace, composição avançada);
- Verificação formal (model checking por enumeração exaustiva);
- Governança multi-agente e federada;
- Grafos de conhecimento regulatório (LGPD).

---

## 🏗️ Arquitetura

**Pipeline de governança (texto ou documento de projeto de IA)**

```mermaid
flowchart TB
    in1["Entrada<br/>texto / documento de projeto de IA"]
    subgraph det["Detecção"]
        direction LR
        pii["PII Detection"] ~~~ ps["Prompt Security"] ~~~ sds["Sensitive Data Scanner"]
    end
    subgraph pol["Políticas"]
        direction LR
        pe["Policy Engine (LGPD)"] ~~~ cai["Constitutional AI"]
    end
    subgraph conf["Confiança e equidade"]
        direction LR
        ts["Trust Score"] ~~~ ex["Explainability"] ~~~ fa["Fairness Audit"] ~~~ cf["Causal Fairness"]
    end
    subgraph sai["Saída"]
        direction LR
        ripd["RIPD Engine<br/>relatório único"] --> gc["Governance Copilot<br/>API FastAPI"] --> dash["Dashboard Streamlit<br/>ou integração externa"]
    end
    in1 --> det --> pol --> conf --> sai
```

| Componente | Papel |
|---|---|
| Policy Engine | regras declarativas LGPD |
| RIPD Engine | compõe os módulos acima em um relatório único |
| Governance Copilot | API FastAPI: auth, autorização real, métricas, auditoria |

**Pipeline de segurança de modelos (Adversarial ML)**

```mermaid
flowchart TB
    in2["Entrada<br/>modelo de decisão + dados de teste"]
    subgraph adv["Adversarial ML (core/adversarial_ml/)"]
        direction LR
        atk["Ataques"] ~~~ dfs["Defesas"] ~~~ rob["Robustez"]
    end
    in2 --> adv
    adv --> rep["MODEL SECURITY REPORT"]
    rep --> gate["Gate de MLOps"]
```

| Etapa | Detalhe |
|---|---|
| Ataques | FGSM · PGD · model extraction · data poisoning |
| Defesas | adversarial training · feature squeezing · detecção |
| Robustez | curva ε×acurácia · min. perturbation budget · risco |
| Model Security Report | inclui seção de LLM security via `prompt_security/red_team_lab` |
| Gate de MLOps | ex.: production robustness gate do Argus |

Cada camada é um módulo independente (`core/<modulo>/`), com contrato
Pydantic compartilhado em `shared/schemas.py` — nenhum módulo reimplementa
lógica de outro.

---

## ⚙️ Funcionamento

1. O texto/descrição de um projeto de IA entra no sistema;
2. É escaneado por PII/dado sensível e por segurança de prompt;
3. O motor de política (declarativo, YAML) avalia a base legal e as
   categorias de dado envolvidas contra as regras da LGPD;
4. O score de confiança agrega os sinais anteriores, com explicação em
   linguagem natural;
5. O RIPD Engine compõe tudo isso — mais o contexto regulatório recuperado
   via busca semântica — num relatório final;
6. A API (Governance Copilot) expõe cada etapa via REST, com autenticação
   opcional, autorização real por agente, métricas e trilha de auditoria
   com hash-chain verificável.

---

## 🧠 Inteligência / Modelagem

- **Regras declarativas** (YAML) para política e constituição de IA —
  auditável e reproduzível, sem variação entre execuções;
- **NLP determinístico**: regex categorizado por técnica de ataque +
  heurística de nome próprio + spaCy opcional para NER;
- **Busca semântica local**: `sentence-transformers` + ChromaDB, sem API
  paga;
- **Grafos** (`networkx`): relações reais entre artigos da LGPD, extraídas
  do próprio corpus (nenhuma aresta inventada);
- **Estatística real**: teste qui-quadrado de significância, teste
  Kolmogorov-Smirnov para drift, mecanismo de Laplace para privacidade
  diferencial;
- **Verificação formal**: model checking por enumeração exaustiva de
  espaço de estados finito;
- **Deliberadamente sem LLM no motor de decisão** — decisão de arquitetura
  documentada: um sistema que decide risco regulatório precisa ser
  auditável e reproduzível, o que um LLM não garante.

---

## 🧪 Desenvolvimento Experimental

```mermaid
flowchart LR
    c1["Conceito<br/>núcleo de compliance LGPD"] --> c2["Protótipo<br/>10 módulos, motor local"] --> c3["Experimentação<br/>19 capacidades de AI Governance"] --> c4["Validação<br/>capacidades de fronteira"] --> c5["Implementação<br/>API real"] --> c6["Evolução<br/>débito técnico fechado"]
```

| Fase | Detalhe |
|---|---|
| Protótipo | 10 módulos, motor local determinístico |
| Validação | extração real de capacidades de fronteira (verificação formal, causal fairness, red-teaming), sempre honestamente reescopadas |
| Implementação | API real com autenticação, autorização e observabilidade |
| Evolução | débito técnico priorizado e fechado com achados reais |

Três achados reais que aconteceram durante o desenvolvimento (não
plantados): um harness de red-teaming mediu a taxa de detecção real do
scanner de segurança de prompt e encontrou — depois corrigiu — dois bugs de
regex reais; o Paradoxo de Simpson apareceu no primeiro teste do módulo de
fairness causal, exatamente como a literatura prevê; e um compilador de
constituição de IA encontrou 11 conflitos de severidade na constituição
real do projeto, expondo uma limitação do próprio modelo de análise.

---

## 🛠️ Tecnologias

**Linguagens:** Python

**Frameworks:** FastAPI · Streamlit · Pydantic

**IA / ML / Dados:** sentence-transformers · ChromaDB · spaCy · scipy ·
numpy · networkx

**Infraestrutura:** Docker · Docker Compose · GitHub Actions (CI)

**Testes:** pytest · pytest-cov

---

## 📊 Resultados

- **523 testes automatizados** passando, zero mock em módulo de produção;
- **96% de cobertura de linha**;
- **41 capacidades de governança de IA** implementadas com código real e
  testes, cada uma com seu próprio changelog documentando decisões e
  limitações;
- Taxa de detecção de ataques de prompt medida e melhorada com dados reais
  (50% → 67%) via harness de red-team próprio;
- Grafo de conhecimento regulatório construído a partir de menções
  textuais reais no corpus (nenhuma relação fabricada).

---

## 🚀 Aplicações

- Times de compliance/jurídico avaliando risco LGPD de projetos de IA;
- Times de ML precisando auditar fairness/equidade de modelos de decisão;
- Equipes de segurança testando resistência de sistemas de IA a prompt
  injection;
- Automação de RIPD para portfólios de projetos de IA em empresas;
- Aplicações futuras: integração com pipelines de MLOps existentes.

---

## 🔭 Visão de Longo Prazo

```mermaid
flowchart LR
    v1["Projeto de portfólio"] --> v2["Plataforma local de<br/>governança de IA"]
    v2 --> v3["API pública documentada"]
    v3 --> v4["Integração com MLOps<br/>e compliance existentes"]
    v4 --> v5["Produto para empresas<br/>reguladas"]
```

---

## 🗺️ Roadmap

**Fase 1 — Foundation** ✅ Concluída
Núcleo de compliance LGPD: detecção de PII, motor de política, segurança
de prompt, score de confiança, auditoria com hash-chain, RAG regulatório,
gerador de RIPD, API e dashboard.

**Fase 2 — AI Governance** ✅ Concluída
19 capacidades adicionais: fairness audit, blockchain audit layer,
constitutional AI, grafo de conhecimento regulatório, red-team lab,
privacidade diferencial, governança federada, entre outras.

**Fase 3 — Extração real de capacidades de fronteira** ✅ Concluída
Núcleo genuinamente codificável de verificação formal, causal fairness,
detecção de ataques multi-turno, enforcement de política em runtime e mais
— sempre honestamente reescopado, nunca fingindo a coisa inteira.

**Fase 4 — Débito técnico e deploy-readiness** ✅ Concluída
Autenticação, CORS, autorização real, métricas, correção de bugs reais
encontrados por red-teaming e análise estática.

**Fase 5 — Publicação** 🔄 Em andamento
Deploy público (Docker pronto, build ainda não validado em produção), tag
de release, revisão jurídica do corpus regulatório.

**Fase 6 — Adversarial ML / AI Security** ✅ Núcleo implementado
`core/adversarial_ml/` — motor de segurança de modelos: ataques adversariais
reais (FGSM, PGD, model extraction, data poisoning), defesas (adversarial
training, feature squeezing, detecção estatística) e o **MODEL SECURITY
REPORT** consolidado (`run_security_assessment`). Escopo vindo de um
brainstorm de consolidação de portfólio — Themis passa a ser a plataforma
central de **AI Governance + AI Security + Adversarial ML**, e os demais
projetos (VisionGuard, Credit Score, RL-PID-AGV, Churn) são os casos de uso
que consomem este motor. 15 testes. Ver
[`core/adversarial_ml/CHANGELOG.md`](core/adversarial_ml/CHANGELOG.md) e
`notebooks/adversarial_ml_dev_log.ipynb`.

**Fase 7 — Legal Change Intelligence** ✅ Núcleo implementado
`core/legal_change_intelligence/` — `analyze_legal_change(previous, current,
metadata, client_context)`: parser estrutural de norma brasileira
(art/§/inciso/alínea, anotações do Planalto), diff por dispositivo, sinais
determinísticos de materialidade (prazo, pena, obrigação, polaridade,
revisão humana), mapeamento de clientes afetados e regras de impacto R0–R8
com evidência — revisão obrigatória vira item real na `OversightQueue`.
Validado contra 12 normas oficiais (CF, CC, CPC, CLT, LGPD...). Consumido
pelo **Conecta AI** (vertical jurídica). 31 testes. Ver
[`core/legal_change_intelligence/CHANGELOG.md`](core/legal_change_intelligence/CHANGELOG.md).

---

## 🔮 Próximos Passos

- Deploy público da API + dashboard;
- Validar `docker compose up --build` em ambiente limpo;
- Configurar autenticação/CORS antes de expor publicamente;
- Fechar os itens de débito técnico restantes que exigem infraestrutura
  externa (ancoragem de hash, OCR);
- Revisão jurídica profissional do corpus regulatório antes de qualquer
  uso além de portfólio/demonstração.

Melhorias de longo prazo e pesquisa de fronteira estão em
[`docs/architecture/future-improvements.md`](docs/architecture/future-improvements.md),
[`docs/architecture/v3-frontier-research.md`](docs/architecture/v3-frontier-research.md) e
[`docs/architecture/v4-systemic-civilizational.md`](docs/architecture/v4-systemic-civilizational.md).

---

## 🕓 Histórico e Mudanças

| Versão | Data | O que mudou |
|---|---|---|
| 0.1.0 | 2026-08-19 | V1 Onda 1: núcleo de módulos independentes |
| 0.2.0 | 2026-08-20 | V1 completo: Onda 2 (RIPD Engine, Dashboard, Governance Copilot) |
| 0.3.0 | 2026-08-20 | V2 completo: 4 ondas, 19 capacidades de AI Governance |
| 0.4.0 | 2026-08-21 | Rebrand para Themis AI + extração real de V3/V4 (Onda 5) |
| 0.5.0 | 2026-08-21 | Polimento de portfólio + registro de naming |
| 0.6.0 | 2026-08-21 | V5: fecha 10 dos 15 itens de débito técnico, projeto deploy-ready |
| Unreleased | 2026-09-10 | V6: `core/adversarial_ml` (Adversarial ML / AI Security) |
| Unreleased | 2026-09-23 | V7: `core/legal_change_intelligence` (análise de alteração legislativa) |

Detalhe completo em [CHANGELOG.md](CHANGELOG.md); cada módulo mantém também seu
`core/<modulo>/CHANGELOG.md`.

---

## ▶️ Como rodar localmente

```bash
# API (Governance Copilot) + Dashboard com um único comando
docker compose up --build
#   API:       http://localhost:8000  (health: /health)
#   Dashboard: http://localhost:8501

# Sem Docker (Python 3.10, mesmo fluxo do CI)
pip install -r requirements-core.txt
pip install -r requirements-heavy.txt     # embeddings/RAG/NER/dashboard
uvicorn core.governance_copilot:app --port 8000
streamlit run apps/dashboard/app.py

# Testes + cobertura (comando do CI)
python -m pytest core/ apps/ -v --cov=core --cov=apps --cov=shared --cov-report=term-missing
```

| Ambiente | Como |
|---|---|
| Docker | `docker compose up --build` (build ainda não validado em ambiente limpo — ver Próximos Passos) |
| Local | `requirements-core.txt` + `requirements-heavy.txt` |
| CI | `.github/workflows/tests.yml` (Python 3.10, pytest + cobertura) |
| Notebooks | `notebooks/00_master_pipeline.ipynb`, `notebooks/99_capstone_full_pipeline.ipynb` e um dev-log por módulo |

---

## 📁 Estrutura do repositório

```text
ThemisAI/
├── core/                           # um módulo independente por capacidade
│   ├── pii_detection/ · policy_engine/ · prompt_security/ · trust_score/ · …
│   ├── ripd_engine/                # compõe os módulos em um relatório RIPD
│   ├── governance_copilot/         # API FastAPI
│   ├── adversarial_ml/             # V6: Adversarial ML e AI Security
│   └── legal_change_intelligence/  # V7: alterações legislativas
├── shared/                         # schemas.py: contratos Pydantic compartilhados
├── apps/dashboard/                 # dashboard Streamlit e testes
├── notebooks/                      # pipeline mestre, capstone e dev-log por módulo
├── status/                         # status JSON por módulo
├── docs/                           # architecture/ e decisions/ (ADRs)
├── .github/workflows/              # CI
├── requirements*.txt               # completo, core e heavy
└── Dockerfile · docker-compose.yml · CHANGELOG.md · ROADMAP.md · CASE_STUDY.md · LICENSE
```

Não versionado (ver [`.gitignore`](.gitignore)): `.env`, índices vetoriais (`*.faiss`, `*.index`), caches, ambientes virtuais e as notas de trabalho do autor.

---

## 📚 Documentação

| Documento | Conteúdo |
|---|---|
| [CASE_STUDY.md](CASE_STUDY.md) | estudo de caso do projeto |
| [CHANGELOG.md](CHANGELOG.md) | histórico mestre (Keep a Changelog + SemVer) |
| [ROADMAP.md](ROADMAP.md) | escopo e fases |
| [WORKLOG.md](WORKLOG.md) | registro de trabalho |
| [NAMING.md](NAMING.md) | origem do nome Themis AI |
| [`docs/decisions/`](docs/decisions/) | ADRs (escopo do V1, Legal Change Intelligence) |
| [`docs/architecture/`](docs/architecture/) | melhorias futuras e pesquisa de fronteira |

---

## ⚠️ Limitações

- Deploy público ainda não feito; o build Docker não foi validado em ambiente limpo;
- Autenticação/CORS precisam ser configurados antes de qualquer exposição pública;
- Itens de débito técnico que exigem infraestrutura externa (ancoragem de hash, OCR) seguem
  abertos;
- O corpus regulatório é uma paráfrase ilustrativa da LGPD, sem revisão jurídica profissional;
- Capacidades de fronteira (verificação formal, causal fairness etc.) foram reescopadas para o
  núcleo codificável, não para a pesquisa inteira;
- Não há arquivo de licença no repositório.

---

## Status

🟡 **Em desenvolvimento — projeto experimental e de pesquisa aplicada em
desenvolvimento contínuo.**

O código já cobre o roadmap técnico completo (Fases 1 a 4). O que falta
para considerar o projeto encerrado é a publicação (deploy real, tag de
release) e a revisão jurídica do corpus — por isso permanece em
desenvolvimento, não concluído.

---

## Contexto / Observações

- Código 100% público, sem dados/credenciais reais — motor 100% local,
  sem custo de API;
- O corpus regulatório incluído é uma paráfrase ilustrativa da LGPD
  (explicitamente identificada como tal em cada arquivo), não texto oficial
  — não substitui consulta à lei nem assessoria jurídica.

---

## 🔗 Projetos Relacionados — quem consome o Themis

O Themis é a **plataforma central de AI Governance + AI Security + Adversarial
ML** de um portfólio. O motor de `core/adversarial_ml/`
(`run_security_assessment` → `ModelSecurityReport`) é consumido pelos casos
de uso abaixo, e o relatório alimenta o *production robustness gate* do
**Argus** (`ml-platform/adversarial-evaluation/`).

| Projeto | O que ataca/testa | Técnica |
|---|---|---|
| **VisionGuard** | classificador ResNet de visão | FGSM · PGD · adversarial patch · adversarial training |
| **Credit Score (AWS)** | modelo de risco de crédito (tabular) | evasão de perturbação mínima sob *feature constraints* · model extraction |
| **Self-Evolving RL-PID-AGV** | política de controle sob observação corrompida | ataques de estado (ruído/bias/dropout/latência/spoofing) · robust RL |
| **Churn Intelligence** | modelo de churn (tabular, negócio) | robustness testing (perturbação · missing-data · distribution shift · OOD) |
| **Argus** | qualquer modelo antes de produção | gate de MLOps: bloqueia promoção se `overall_risk` / `robust_accuracy` fora do limite |

### Vertical jurídica — Legal Change Intelligence

| Projeto | O que consome | Como |
|---|---|---|
| **Conecta AI** (SaaS) | `core/legal_change_intelligence` | Porte TypeScript do motor na edge (Supabase) da aba **Direito**: radar de alterações da legislação oficial ingerida (Planalto) + RAG jurídico com citação validada. Contrato de comportamento = fixtures JSON compartilhadas. |

---

## 🤖 Autor

**Yuri Fernando Dubbern**

Engenharia Elétrica · Ciência da Computação · Inteligência Artificial ·
Sistemas Embarcados · Projeto de Hardware · Pesquisa e Desenvolvimento

[LinkedIn](https://www.linkedin.com/in/yuridubbern) · [GitHub](https://github.com/Yuri-Fernando) · [Lattes](http://lattes.cnpq.br/7151392692642166) · [Linktree](https://linktr.ee/yuri.f.dubbern)

---

## Licença

MIT — ver [LICENSE](LICENSE).
