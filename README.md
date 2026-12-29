# ProDrafts — Simulador de Draft Competitivo de LoL com IA

> **Vitrine pública de arquitetura, produto e engenharia.**  
> O código-fonte da aplicação e o motor de Machine Learning permanecem em repositório privado.  
> 🌐 Domínio oficial: **[prodrafts.tech](https://prodrafts.tech)** *(em pausa programada de pré-temporada — ambiente interativo retorna no início da temporada competitiva 2027)*

---

## Sobre o Projeto

O **ProDrafts** é uma plataforma web de simulação de draft (*picks & bans*) e análise estatística para o cenário profissional de League of Legends, construída sobre dados reais de partidas competitivas ([Oracle's Elixir](https://oracleselixir.com/), temporadas 2025 e 2026).

Com ele, analistas, treinadores e fãs conseguem:
- **Simular séries MD1, MD3 e MD5** (incluindo modo *Fearless Draft*, bloqueando campeões já usados em jogos anteriores da série).
- **Receber recomendações em tempo real da IA** (Top 10 picks e bans com decomposição de notas: contexto de ML, prioridade histórica, sinergia entre aliados e força de *counter*).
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

## Arquitetura em Produção (AWS + Cloudflare)

Toda a infraestrutura foi provisionada como código utilizando **AWS CDK (Python)**, com foco em isolamento de rede, proteção contra abuso e controle rígido de custos.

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

### Stack Tecnológica

| Camada | Tecnologias |
|---|---|
| **Frontend** | React 19, Vite, React Router, i18next (PT/EN/ES), Lucide Icons |
| **Backend Orquestrador** | Java 17, Spring Boot 3.5, Spring Cloud OpenFeign, gestão de sessões e validação |
| **Motor de IA & Dados** | Python, FastAPI, Uvicorn, Pandas, NumPy, scikit-learn (`RandomForestClassifier`) |
| **Infraestrutura & Cloud** | AWS CDK (IaC), ECS Fargate / Fargate Spot, ECS Service Connect, CloudFront, S3, ALB, AWS WAF v2, ACM, Cloudflare |

---

## Decisões de Engenharia & Case de FinOps

Colocar um motor de Machine Learning + processamento de datasets competitivos em produção com orçamento enxuto exigiu decisões práticas de arquitetura e FinOps:

1. **Redução de ~53% no custo mensal do motor ML (16 GB → 8 GB RAM)**
   - Através de profiling real de memória em container (`docker stats`), identificamos que o baseline de consumo (~3,5 GB) era dominado pelo carregamento das tabelas competitivas e não pelo tamanho do modelo em si (~65 MB).
   - Otimizando o carregamento dos modelos em cache (`GERAL`) e ajustando o *right-sizing* da task Fargate de **16 GB para 8 GB**, cortamos o custo de computação pela metade mantendo folga segura para picos de tráfego.
2. **Fargate Spot no Python vs. On-Demand no Java**
   - O motor Python (stateless) roda em **Fargate Spot** (~70% mais barato que On-Demand) com *Auto Scaling* baseado em CPU e teto máximo configurado para evitar explosão de fatura em picos ou ataques.
   - O backend Java (que mantém sessões de draft ativas) roda em **Fargate On-Demand**, evitando quedas abruptas de sessão por interrupção Spot.
3. **VPC sem NAT Gateway (~US$ 32+/mês economizados)**
   - Em vez de pagar custos fixos de NAT Gateway, os containers operam em subnets públicas com **Security Groups restritivos**: o motor Python aceita tráfego **apenas** do Security Group do Java na porta interna (via **ECS Service Connect**, eliminando também um segundo Load Balancer), e o ALB rejeita qualquer requisição que não venha do CloudFront com o header customizado de origem.
4. **Proteção de borda com AWS WAF v2**
   - Regras de *rate limiting* diferenciadas por custo computacional de rota (limites mais rígidos em criação de sessão e endpoints que acionam inferência de ML).
   - Documentação Swagger/OpenAPI desabilitada em produção e retenção curta de logs no CloudWatch (7 dias) para evitar custo oculto de armazenamento.

---

## Como o Motor de Recomendações Funciona (Visão Conceitual)

As sugestões de *picks* e *bans* combinam dois pilares complementares cujos pesos se adaptam conforme a fase do draft avança:

- **Modelo de Machine Learning (Contexto):** um `RandomForestClassifier` treinado sobre partidas profissionais ponderadas por força da liga e recência do patch, estimando a probabilidade de escolha dado o contexto da composição atual e do adversário.
- **Motor Estatístico em Tempo Real:** calcula prioridade histórica da equipe, sinergia entre campeões aliados, taxa de vitória em confrontos diretos (*counters*), respostas típicas ao draft rival, ameaça de banimento e distribuição histórica por rota (*DNA de rota* / *flex picks*).

---

## Quem Construiu

Projeto desenvolvido em parceria por:

- **Janaína Ferreira Monteiro** — [GitHub](https://github.com/janainafmonteiro) · [LinkedIn](https://www.linkedin.com/in/janaina-ferreira-monteiro-28105926b/)  
  *Arquitetura Cloud & FinOps (AWS CDK, ECS Fargate, CloudFront, WAF, S3), Backend orquestrador em Java/Spring Boot, integração de APIs, estruturação do motor FastAPI e desenvolvimento de telas e rotas no Frontend.*

- **Lucas Reis Amado** — [GitHub](https://github.com/lucasreis-data) · [LinkedIn](https://www.linkedin.com/in/lucas-reis-amado/)  
  *Ciência de Dados e modelagem do motor de IA/estatística (ponderação temporal de patches, meta de bans, filtros por liga/temporada, dados de histórico e confronto direto) e evolução de UI/UX, design system, responsividade mobile, busca fuzzy, internacionalização e módulo de jogadores no Frontend.*
