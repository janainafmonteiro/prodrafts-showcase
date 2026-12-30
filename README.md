# ProDrafts: Simulador de Draft Competitivo de LoL com IA

> **Vitrine pública do projeto.**  
> O código-fonte da aplicação e os detalhes internos do motor de recomendações ficam em repositório privado.  
> 🌐 Domínio oficial: **[prodrafts.tech](https://prodrafts.tech)** *(pausa programada de pré-temporada; o ambiente interativo volta no início da temporada competitiva de 2027)*

---

## Sobre o Projeto

O ProDrafts simula drafts (*picks & bans*) e reúne estatísticas do cenário profissional de League of Legends, usando dados reais de partidas competitivas do [Oracle's Elixir](https://oracleselixir.com/) (temporadas 2025 e 2026).

Na prática, a ferramenta permite:
- Simular séries MD1, MD3 e MD5, incluindo o modo *Fearless Draft* (que bloqueia campeões já escolhidos em jogos anteriores da série).
- Pedir recomendações em tempo real para a IA. O painel mostra o Top 10 de picks e bans com notas separadas para contexto de ML, prioridade histórica, sinergia e *counter*.
- Consultar estatísticas detalhadas por time: taxa de vitória, desempenho em *First Pick* e *Last Pick*, prioridade de P1, pool por jogador, histórico de séries e exportação em PDF.
- Comparar dois times no Confronto Direto (*Head-to-Head*), com placar histórico, séries recentes e padrões de banimento.
- Alternar entre português, inglês e espanhol, tanto no desktop quanto no celular.

---

## Telas Reais do Produto

### 1. Página Inicial
![Tela inicial do ProDrafts](assets/01-home.png)

### 2. Simulador de Draft com Recomendações da IA (T1 vs Gen.G, LCK MD5)
![Simulador de Draft em ação com Top 10 recomendações da IA](assets/02-draft-simulator.png)

### 3. Análise de Time (T1, Temporada 2026)
![Análise de Time no ProDrafts](assets/03-team-analysis.png)

### 4. Confronto Direto (T1 vs Gen.G)
![Confronto Direto entre T1 e Gen.G](assets/04-head-to-head.png)

---

## Motor de IA e Ciência de Dados (Python)

> *Propriedade intelectual protegida: abaixo está a visão conceitual do motor, sem código-fonte, fórmulas ou pesos internos.*

O motor de recomendações roda em Python com FastAPI, Pandas, NumPy e scikit-learn. Ele combina aprendizado de máquina com cálculos estatísticos feitos na hora para fugir de sugestões opacas.

**Score híbrido e explicável**  
Um `RandomForestClassifier` avalia o contexto do draft enquanto o motor estatístico calcula prioridade histórica do time, sinergia entre aliados, força de *counter* em confrontos diretos e ameaça de banimento. Os pesos mudam conforme a fase do draft avança. Na interface, cada opção do Top 10 exibe as notas separadas (**IA · HIST · SIN · CNT**) para deixar claro o motivo da sugestão.

**Ponderação temporal e força de liga**  
No competitivo de LoL, o meta muda a cada patch. Por isso, o pipeline dá peso maior às partidas mais recentes (*recency weighting*) e considera a força das ligas monitoradas, evitando recomendações presas a patches antigos.

**DNA de rota (*Flex Picks*) e modo *Fearless***  
O motor mede a distribuição histórica real de cada campeão por posição (*DNA de rota*). Com isso, identifica quais rotas do time ainda estão abertas e lida melhor com *flex picks*. Ele também controla os bloqueios acumulados ao longo de séries *Fearless* (MD3 e MD5).

**Cache em memória**  
Os modelos pré-treinados e as bases competitivas sobem para a memória uma única vez no *startup*. Isso mantém a resposta rápida tanto nas sugestões do simulador quanto nas consultas de histórico, confrontos diretos e scout de campeões.

---

## Arquitetura em Nuvem e FinOps (AWS + Java)

A infraestrutura foi escrita em **AWS CDK (Python)**. A entrega estática fica na borda, um backend em **Java 17 / Spring Boot** gerencia as sessões e o motor Python roda isolado em containers **ECS Fargate**.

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

### Decisões de Engenharia e FinOps

- **Right-sizing no motor Python (16 GB → 8 GB, ~53% de economia):** medindo o uso real de memória no container (`docker stats`), vimos que o consumo base (~3,5 GB) vinha do carregamento das tabelas no startup (o modelo em si ocupa cerca de 65 MB). Ajustamos o cache e reduzimos a task pela metade, mantendo folga para picos.
- **Fargate Spot no Python, On-Demand no Java:** como o serviço Python é stateless, ele roda em **Fargate Spot** (~70% mais barato) com *Auto Scaling* travado por um teto máximo de tarefas. O backend Java fica em **On-Demand** para não derrubar sessões ativas de draft.
- **VPC sem NAT Gateway e com ECS Service Connect:** cortamos cerca de US$ 32/mês em custo fixo de rede e dispensamos um segundo Load Balancer interno. Os containers ficam protegidos por Security Groups fechados e o ALB valida um header customizado enviado pelo CloudFront.
- **Proteção na borda com AWS WAF v2:** aplicamos *rate limiting* mais rígido nas rotas que criam sessão ou acionam inferência de ML. Em produção, a documentação Swagger fica desabilitada e os logs no CloudWatch têm retenção de 7 dias.

### Stack

| Camada | Tecnologias |
|---|---|
| **Frontend** | React 19, Vite, React Router, i18next (PT/EN/ES), Lucide Icons |
| **Backend Orquestrador** | Java 17, Spring Boot 3.5, Spring Cloud OpenFeign |
| **Motor de IA e Dados** | Python, FastAPI, Uvicorn, Pandas, NumPy, scikit-learn (`RandomForestClassifier`) |
| **Infraestrutura** | AWS CDK (IaC), ECS Fargate / Fargate Spot, ECS Service Connect, CloudFront, S3, ALB, AWS WAF v2, ACM, Cloudflare |

---

## Quem Construiu

- **Janaína Ferreira Monteiro** ([GitHub](https://github.com/janainafmonteiro) · [LinkedIn](https://www.linkedin.com/in/janaina-ferreira-monteiro-28105926b/))  
  Estruturou a infraestrutura AWS em CDK e as otimizações de FinOps (ECS Fargate/Spot, CloudFront, WAF e S3), desenvolveu o backend orquestrador em Java/Spring Boot, organizou a API FastAPI e construiu rotas e telas no Frontend.

- **Lucas Reis Amado** ([GitHub](https://github.com/lucasreis-data) · [LinkedIn](https://www.linkedin.com/in/lucas-reis-amado/))  
  Modelou o motor de recomendações e estatística em Python (ponderação temporal de patches, meta de bans, filtros por liga/temporada, histórico e confronto direto) e conduziu a evolução visual no Frontend, incluindo design system, responsividade mobile, busca fuzzy, internacionalização e o módulo de jogadores.
