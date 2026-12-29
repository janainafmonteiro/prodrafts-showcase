# ProDrafts — Simulador de Draft Competitivo de LoL com IA

> **Vitrine pública de produto, inteligência de dados e arquitetura em nuvem.**  
> O código-fonte da aplicação e o algoritmo proprietário do motor de recomendações permanecem em repositório privado.  
> 🌐 Domínio oficial: **[prodrafts.tech](https://prodrafts.tech)** *(em pausa programada de pré-temporada — ambiente interativo retorna no início da temporada competitiva 2027)*

---

## Sobre o Projeto

O **ProDrafts** é uma plataforma web de simulação de draft (*picks & bans*) e análise estatística para o cenário profissional de League of Legends, construída sobre dados reais de partidas competitivas ([Oracle's Elixir](https://oracleselixir.com/), temporadas 2025 e 2026).

Com ele, analistas, treinadores e fãs conseguem:
- **Simular séries MD1, MD3 e MD5** (incluindo modo *Fearless Draft*, bloqueando campeões já usados em jogos anteriores da série).
- **Receber recomendações em tempo real da IA** (Top 10 picks e bans com notas decompostas: contexto de ML, prioridade histórica, sinergia entre aliados e força de *counter*).
- **Explorar análises profundas por time** (taxa de vitória, divisão *First Pick* vs *Last Pick*, prioridade P1, pool por jogador, histórico de séries e exportação em PDF).
- **Comparar confrontos diretos (*Head-to-Head*)** entre equipes com histórico de séries, padrões de banimento e desempenho por lado do mapa.
- **Usar o ambiente em 3 idiomas** (PT-BR, EN e ES), com suporte a desktop e mobile.

---

## Telas Reais do Produto

### 1. Página Inicial & Visão Geral
![Tela inicial do ProDrafts](assets/01-home.png)

### 2. Simulador de Draft com Recomendações da IA (T1 vs Gen.G — LCK MD5)
![Simulador de Draft em ação com Top 10 recomendações da IA](assets/02-draft-simulator.png)

### 3. Análise Completa de Time (T1 — Temporada 2026)
![Análise de Time no ProDrafts](assets/03-team-analysis.png)

### 4. Confronto Direto / Head-to-Head (T1 vs Gen.G)
![Confronto Direto entre T1 e Gen.G](assets/04-head-to-head.png)

---

## Motor de IA & Ciência de Dados (Python)

> *Propriedade intelectual protegida: abaixo estão os pilares conceituais e decisões de modelagem do motor, sem exposição de código-fonte, fórmulas ou pesos internos.*

O coração analítico do ProDrafts roda em **Python (FastAPI, Pandas, NumPy e scikit-learn)** e foi desenhado para fugir de recomendações genéricas de "caixa-preta":

1. **Arquitetura Híbrida com Explicabilidade (*Explainable AI*)**
   - Combina um classificador de contexto (`RandomForestClassifier`) com sinais estatísticos calculados em tempo real: prioridade histórica da equipe, sinergia entre campeões aliados, força de *counter* em confrontos diretos e ameaça de banimento.
   - Os pesos se adaptam conforme a fase do draft avança e, na interface, cada sugestão do Top 10 exibe a decomposição das notas (**IA · HIST · SIN · CNT**) para dar transparência à recomendação.
2. **Meta Vivo (Ponderação Temporal & Força de Liga)**
   - Em esports, o meta muda a cada patch. O pipeline aplica decaimento temporal (*recency weighting*) para priorizar partidas mais recentes e pondera a competitividade das ligas monitoradas, evitando recomendações presas a patches antigos.
3. **DNA de Rota (*Flex Picks*) & Modo *Fearless***
   - Em vez de amarrar cada campeão a uma rota fixa, o motor calcula a distribuição histórica real de cada campeão por posição (*DNA de rota*) para inferir quais rotas seguem abertas e lidar com *flex picks*, além de controlar o bloqueio acumulado em séries *Fearless* (MD3/MD5).
4. **Inferência Stateless & Cache em Memória**
   - Os modelos pré-treinados e datasets competitivos são carregados no *startup* com cache em memória, atendendo tanto à inferência do simulador quanto às consultas analíticas (histórico de séries, confrontos diretos, prioridades P1 e scout de campeões) com baixa latência.

---

## Arquitetura em Nuvem & FinOps (AWS + Backend Java)

Toda a infraestrutura foi provisionada como código utilizando **AWS CDK (Python)**, integrando entrega estática na borda, orquestração de sessões em **Java 17 / Spring Boot** e o motor de ML em containers **ECS Fargate**.

```mermaid
flowchart LR
    User["Usuário (Web / Mobile)"] --> CF["Cloudflare (DNS / SSL)"]
    CF --> WAF["AWS WAF v2\n(Rate Limiting por rota)"]
    WAF --> CloudFront["Amazon CloudFront (CDN)"]

    CloudFront -->|"Assets estáticos"| S3["Amazon S3\n(React + Vite)"]
    CloudFront -->|"Rotas da API\n(Header customizado de origem)"| ALB["Application Load Balancer"]

    ALB --> Java["ECS Fargate (On-Demand)\nBackend Java 17 + Spring Boot\n0.5 vCPU · 2 GB RAM"]
    Java -->|"ECS Service Connect\n(tráfego interno privado)"| Python["ECS Fargate Spot\nMotor ML + Estatística (FastAPI)\n1 vCPU · 8 GB RAM · Auto Scaling"]
    S3Art["Amazon S3\n(Modelos & Datasets)"] -.->|"Bootstrap no startup"| Python
```

### Principais Decisões de Engenharia & FinOps

- **Right-Sizing no motor Python (16 GB → 8 GB, ~53% de redução de custo):** via profiling de memória em container (`docker stats`), identificamos que o baseline (~3,5 GB) vinha do carregamento das tabelas competitivas no startup e não do modelo (~65 MB). Otimizamos o cache e cortamos a alocação pela metade mantendo folga segura.
- **Fargate Spot (Python) vs. On-Demand (Java):** o motor Python (stateless) roda em **Fargate Spot** (~70% mais barato) com *Auto Scaling* limitado por teto de tarefas; o backend Java permanece em **On-Demand** para não derrubar sessões ativas de draft.
- **VPC sem NAT Gateway + ECS Service Connect:** economia de ~US$ 32+/mês em custos fixos de rede, mantendo isolamento estrito por Security Groups e validação por header customizado de origem entre CloudFront e ALB.
- **Proteção de borda (AWS WAF v2):** regras de *rate limiting* diferenciadas por custo computacional de rota, documentação Swagger desabilitada em produção e retenção curta de logs (7 dias).

### Stack Tecnológica

| Camada | Tecnologias |
|---|---|
| **Frontend** | React 19, Vite, React Router, i18next (PT/EN/ES), Lucide Icons |
| **Backend Orquestrador** | Java 17, Spring Boot 3.5, Spring Cloud OpenFeign, gestão de sessões e validação |
| **Motor de IA & Dados** | Python, FastAPI, Uvicorn, Pandas, NumPy, scikit-learn (`RandomForestClassifier`) |
| **Infraestrutura & Cloud** | AWS CDK (IaC), ECS Fargate / Fargate Spot, ECS Service Connect, CloudFront, S3, ALB, AWS WAF v2, ACM, Cloudflare |

---

## Quem Construiu

Projeto desenvolvido em parceria por:

- **Janaína Ferreira Monteiro** — [GitHub](https://github.com/janainafmonteiro) · [LinkedIn](https://www.linkedin.com/in/janaina-ferreira-monteiro-28105926b/)  
  *Arquitetura Cloud & FinOps (AWS CDK, ECS Fargate/Spot, CloudFront, WAF, S3), Backend orquestrador em Java/Spring Boot, integração de APIs, estruturação do serviço FastAPI e desenvolvimento de telas e rotas no Frontend.*

- **Lucas Reis Amado** — [GitHub](https://github.com/lucasreis-data) · [LinkedIn](https://www.linkedin.com/in/lucas-reis-amado/)  
  *Ciência de Dados e modelagem do motor de IA/estatística em Python (ponderação temporal de patches, meta de bans, filtros por liga/temporada, dados de histórico e confronto direto) e evolução de UI/UX, design system, responsividade mobile, busca fuzzy, internacionalização e módulo de jogadores no Frontend.*
