<div align="center">
  <img src="https://raw.githubusercontent.com/juniordev830/juniordev830/main/assets/banner.webp" alt="Engenheiro de Software — Web, APIs, Automação, Dados e Cloud" width="100%" />
</div>

<br />

<div align="center">
  <strong>João Júnior</strong> · Engenharia de Software em formação

  <p>Busco uma oportunidade em desenvolvimento de software. Crio aplicações web, APIs e automações com Java, Spring Boot, React e TypeScript.</p>
</div>

## Projetos em destaque

<div align="center">
  <a href="https://github.com/juniordev830/plataforma-de-recrutamento"><img src="assets/projetos/recrutamento.svg" width="32%" alt="Plataforma de Recrutamento: vagas, candidaturas e API REST com autenticação. Node.js, Express e SQLite." /></a>
  <a href="https://github.com/juniordev830/Brasil-Tour-Legends"><img src="assets/projetos/ciclismo.svg" width="32%" alt="Brazil Cycling Legends — ciclismo 3D com 189 etapas nas 27 unidades federativas. JavaScript e Three.js." /></a>
  <a href="https://github.com/juniordev830/ebd-jovens-planner"><img src="assets/projetos/ebd.svg" width="32%" alt="Planejador EBD Jovens: planeje aulas, distribua o tempo e organize referências bíblicas." /></a>
</div>

<h3 align="center">Principais Tecnologias</h3>

<table align="center">
  <tr>
    <th align="center" width="35%">Front-end</th>
    <th align="center" width="38%">Back-end &amp; APIs</th>
    <th align="center" width="27%">Cloud &amp; DevOps</th>
  </tr>
  <tr>
    <td align="center">
      <img src="https://skillicons.dev/icons?i=react,ts,js&amp;theme=dark" alt="React, TypeScript e JavaScript" width="210" />
    </td>
    <td align="center">
      <img src="https://skillicons.dev/icons?i=java,spring,py&amp;theme=dark" alt="Java, Spring Boot e Python" width="210" />
    </td>
    <td align="center">
      <img src="https://skillicons.dev/icons?i=docker,aws&amp;theme=dark" alt="Docker e AWS" width="145" />
    </td>
  </tr>
</table>

<!-- CONTRIBUTIONS:START -->

<!-- CONTRIBUTIONS:METRICS <strong>0</strong><strong>83</strong><strong>414</strong><strong>11.848</strong> -->

<p align="center">
<a href="https://joao-github-dashboard.joaosilva42333.chatgpt.site">
<img src="https://raw.githubusercontent.com/juniordev830/juniordev830/main/assets/contribuicoes-diarias.svg?v=f1a051c99476" width="1040" alt="Painel unificado de contribuições, evolução diária, intensidade e projetos em destaque."/>
</a>
</p>

<!-- CONTRIBUTIONS:END -->

<!-- PORTFOLIO-STATUS:START -->

<div align="center">
  <h2>Portfólio de Projetos</h2>
  <p><sub>Visão executiva de estágio técnico, validação e últimas movimentações dos repositórios.</sub></p>
  <a href="docs/ANDAMENTO_DOS_PROJETOS.md">
    <img src="https://raw.githubusercontent.com/juniordev830/juniordev830/main/assets/portfolio-andamento.svg?v=d2261258a993" width="100%" alt="Panorama tecnico de todos os repositorios"/>
  </a>
  <p><a href="docs/ANDAMENTO_DOS_PROJETOS.md"><strong>Consultar detalhes dos projetos</strong></a></p>
</div>

<!-- PORTFOLIO-STATUS:END -->

<!-- REVERSE-ENGINEERING:START -->

## Engenharia reversa e portfólio técnico

O [catálogo de projetos](docs/PORTFOLIO.md) organiza o portfólio por área e reúne os links para os guias de código. O [guia do perfil](docs/ENGENHARIA_REVERSA.md) explica a atualização dos painéis.

<!-- REVERSE-ENGINEERING:END -->

## Mapa da arquitetura do perfil

```mermaid
flowchart TD
    subgraph sources["Dados do GitHub"]
        calendar("Calendário público<br/>github.com")
        api("Repositórios e CI<br/>api.github.com")
    end
    subgraph jobs["Geração e verificação"]
        action("Rotina do perfil<br/>contribuicoes-diarias.yml")
        daily("Contribuições<br/>render_daily_contributions.py")
        portfolio("Andamento<br/>render_portfolio_progress.py")
        verify("Verificação de consistência<br/>verify_profile_panels.py")
    end
    subgraph assets["Dados e painéis versionados"]
        activity("Histórico e painel<br/>contribuicoes-diarias.json e .svg")
        status("Resumo e relatório<br/>portfolio-andamento.svg")
    end
    subgraph profile["Navegação do perfil"]
        readme("Perfil e mapa de projetos<br/>README.md")
    end
    calendar -->|"fornece histórico"| daily
    api -->|"fornece evidências"| portfolio
    action -->|"executa"| daily
    action -->|"executa"| portfolio
    action -->|"confere"| verify
    daily -->|"gera"| activity
    portfolio -->|"gera"| status
    verify -.->|"confere os artefatos"| activity
    verify -.->|"confere os artefatos"| status
    activity -->|"aparece no"| readme
    status -->|"aparece no"| readme
    style sources fill:#dbeafe,stroke:#527496,color:#172438,rx:14,ry:14
    style jobs fill:#dcf3e6,stroke:#507c68,color:#172438,rx:14,ry:14
    style assets fill:#ffeddc,stroke:#986e50,color:#172438,rx:14,ry:14
    style profile fill:#fce3eb,stroke:#9b6174,color:#172438,rx:14,ry:14
    classDef card fill:#fafcff,stroke:#52667e,color:#172438
    class calendar,api,action,daily,portfolio,verify,activity,status,readme card
    linkStyle default stroke:#64748b,stroke-width:2px
```

- **Geração:** a [rotina do perfil](.github/workflows/contribuicoes-diarias.yml) executa os scripts de [contribuições](scripts/render_daily_contributions.py) e [andamento](scripts/render_portfolio_progress.py). O [verificador](scripts/verify_profile_panels.py) confere a consistência dos dados e painéis.
- **Painéis:** o histórico está em [JSON](assets/contribuicoes-diarias.json) e no [painel de contribuições](assets/contribuicoes-diarias.svg). O [painel de andamento](assets/portfolio-andamento.svg) acompanha o [relatório dos projetos](docs/ANDAMENTO_DOS_PROJETOS.md).
- **Navegação:** o [catálogo técnico](docs/PORTFOLIO.md) leva aos projetos e seus guias. Um exemplo é o [mapa do Brazil Cycling Legends](https://github.com/juniordev830/Brasil-Tour-Legends#arquitetura-em-um-mapa).

<!-- PROJECT-MAP:START -->

<div align="center">
  <h2>Mapa dos meus projetos</h2>
  <p><sub>100 repositórios · 7 áreas · 17 subáreas</sub></p>
  <p><sub>Abra uma área e expanda cada subárea para explorar os projetos. São 98 projetos públicos e 2 privados.</sub></p>
</div>

<details>
<summary><strong>01 · Engenharia de Software, APIs e Infraestrutura</strong> — 19 projetos · 1 privado</summary>

<details>
<summary><strong>Back-end e serviços</strong> · 8 projetos</summary>


- [ai-service-python](https://github.com/juniordev830/ai-service-python)
- [auth-service-go](https://github.com/juniordev830/auth-service-go)
- [payment-service-java](https://github.com/juniordev830/payment-service-java)
- [order-service-csharp](https://github.com/juniordev830/order-service-csharp)
- [secure-api-gateway](https://github.com/juniordev830/secure-api-gateway)
- [distributed-task-queue](https://github.com/juniordev830/distributed-task-queue)
- [feature-flags-service](https://github.com/juniordev830/feature-flags-service)
- [database-migration-auditor](https://github.com/juniordev830/database-migration-auditor)

</details>

<details>
<summary><strong>DevOps, segurança e observabilidade</strong> · 6 projetos</summary>


- [devops-control-center](https://github.com/juniordev830/devops-control-center)
- [code-security-scanner](https://github.com/juniordev830/code-security-scanner)
- [observability-platform](https://github.com/juniordev830/observability-platform)
- [infrastructure-as-code-lab](https://github.com/juniordev830/infrastructure-as-code-lab)
- [api-test-studio](https://github.com/juniordev830/api-test-studio)
- [ai-incident-analyzer](https://github.com/juniordev830/ai-incident-analyzer)

</details>

<details>
<summary><strong>Interfaces, IA e ferramentas técnicas</strong> · 5 projetos</summary>


- [web-dashboard-ts](https://github.com/juniordev830/web-dashboard-ts)
- [codax-assirtende-engenharia-ia-](https://github.com/juniordev830/codax-assirtende-engenharia-ia-)
- [arduino-lab](https://github.com/juniordev830/arduino-lab)
- [comparador-json](https://github.com/juniordev830/comparador-json)
- *1 projeto privado*

</details>

</details>

<details>
<summary><strong>02 · Negócios, Sistemas de Gestão e Serviços</strong> — 16 projetos</summary>

<details>
<summary><strong>Finanças, PJ e contratos</strong> · 4 projetos</summary>


- [auxiliar-NF-pj](https://github.com/juniordev830/auxiliar-NF-pj)
- [relatorio-altomatizado-de-contas-](https://github.com/juniordev830/relatorio-altomatizado-de-contas-)
- [orcamento-freelancer](https://github.com/juniordev830/orcamento-freelancer)
- [contratos-prazos](https://github.com/juniordev830/contratos-prazos)

</details>

<details>
<summary><strong>Vendas, RH e atendimento</strong> · 7 projetos</summary>


- [plataforma-de-recrutamento](https://github.com/juniordev830/plataforma-de-recrutamento)
- [site-e-commerce-](https://github.com/juniordev830/site-e-commerce-)
- [food-intelligence-](https://github.com/juniordev830/food-intelligence-)
- [agenda-servicos](https://github.com/juniordev830/agenda-servicos)
- [helpdesk-suporte](https://github.com/juniordev830/helpdesk-suporte)
- [fila-atendimento](https://github.com/juniordev830/fila-atendimento)
- [candidaturas-tracker](https://github.com/juniordev830/candidaturas-tracker)

</details>

<details>
<summary><strong>Operações, equipes e patrimônio</strong> · 5 projetos</summary>


- [oficina-digital](https://github.com/juniordev830/oficina-digital)
- [estoque-rastreavel](https://github.com/juniordev830/estoque-rastreavel)
- [reserva-salas](https://github.com/juniordev830/reserva-salas)
- [escala-equipes](https://github.com/juniordev830/escala-equipes)
- [garantias-compras](https://github.com/juniordev830/garantias-compras)

</details>

</details>

<details>
<summary><strong>03 · Jogos e Simulações</strong> — 17 projetos</summary>

<details>
<summary><strong>Ação, arcade e esportes</strong> · 9 projetos</summary>


- [Brasil-Tour-Legends](https://github.com/juniordev830/Brasil-Tour-Legends)
- [corrida-maluca-](https://github.com/juniordev830/corrida-maluca-)
- [2d-platformer-csharp](https://github.com/juniordev830/2d-platformer-csharp)
- [space-shooter-js](https://github.com/juniordev830/space-shooter-js)
- [retro-arcade-cpp](https://github.com/juniordev830/retro-arcade-cpp)
- [robot-arena-duel](https://github.com/juniordev830/robot-arena-duel)
- [space-miner-2d](https://github.com/juniordev830/space-miner-2d)
- [submarine-abyss](https://github.com/juniordev830/submarine-abyss)
- [rally-dunas-rn](https://github.com/juniordev830/rally-dunas-rn)

</details>

<details>
<summary><strong>RPG e narrativas</strong> · 2 projetos</summary>


- [rpg-quest-python](https://github.com/juniordev830/rpg-quest-python)
- [cyber-detective-noir](https://github.com/juniordev830/cyber-detective-noir)

</details>

<details>
<summary><strong>Simulação, estratégia e puzzles</strong> · 6 projetos</summary>


- [puzzle-adventure-ts](https://github.com/juniordev830/puzzle-adventure-ts)
- [pixel-farm-seasons](https://github.com/juniordev830/pixel-farm-seasons)
- [airport-control-mini](https://github.com/juniordev830/airport-control-mini)
- [tiny-theme-park](https://github.com/juniordev830/tiny-theme-park)
- [train-logistics-puzzle](https://github.com/juniordev830/train-logistics-puzzle)
- [physics-lab-playground](https://github.com/juniordev830/physics-lab-playground)

</details>

</details>

<details>
<summary><strong>04 · Bíblia, Teologia, EBD e Pregação</strong> — 23 projetos · 1 privado</summary>

<details>
<summary><strong>Fontes, pesquisa e interpretação bíblica</strong> · 13 projetos</summary>


- [concordancia-biblica](https://github.com/juniordev830/concordancia-biblica)
- [panorama-biblico-interativo](https://github.com/juniordev830/panorama-biblico-interativo)
- [grego-hebraico-biblico](https://github.com/juniordev830/grego-hebraico-biblico)
- [atlas-biblico-digital](https://github.com/juniordev830/atlas-biblico-digital)
- [referencias-cruzadas-biblia](https://github.com/juniordev830/referencias-cruzadas-biblia)
- [laboratorio-hermeneutica](https://github.com/juniordev830/laboratorio-hermeneutica)
- [estudo-pericopes-biblicas](https://github.com/juniordev830/estudo-pericopes-biblicas)
- [temas-e-contexto-biblico](https://github.com/juniordev830/temas-e-contexto-biblico)
- [estudo-biblico-paralelos](https://github.com/juniordev830/estudo-biblico-paralelos)
- [catalogo-comentarios-biblicos](https://github.com/juniordev830/catalogo-comentarios-biblicos)
- [fichamento-comentario-biblico](https://github.com/juniordev830/fichamento-comentario-biblico)
- [matriz-interpretacoes-biblicas](https://github.com/juniordev830/matriz-interpretacoes-biblicas)
- *1 projeto privado*

</details>

<details>
<summary><strong>EBD, leitura e devocionais</strong> · 6 projetos</summary>


- [ebd-planejador](https://github.com/juniordev830/ebd-planejador)
- [biblia-plano-de-leitura](https://github.com/juniordev830/biblia-plano-de-leitura)
- [ebd-jovens-planner](https://github.com/juniordev830/ebd-jovens-planner)
- [quiz-biblico-interativo](https://github.com/juniordev830/quiz-biblico-interativo)
- [diario-devocional](https://github.com/juniordev830/diario-devocional)
- [roteiro-grupo-biblico](https://github.com/juniordev830/roteiro-grupo-biblico)

</details>

<details>
<summary><strong>Pregação e sermões</strong> · 4 projetos</summary>


- [esboco-pregacao-expositiva](https://github.com/juniordev830/esboco-pregacao-expositiva)
- [ensaio-tempo-sermao](https://github.com/juniordev830/ensaio-tempo-sermao)
- [series-de-pregacao](https://github.com/juniordev830/series-de-pregacao)
- [ilustracoes-para-pregacao](https://github.com/juniordev830/ilustracoes-para-pregacao)

</details>

</details>

<details>
<summary><strong>05 · Mobilidade Urbana, Transporte e Mapas</strong> — 12 projetos</summary>

<details>
<summary><strong>Trânsito e transporte inteligente</strong> · 8 projetos</summary>


- [mobilidade-rotas-rn](https://github.com/juniordev830/mobilidade-rotas-rn)
- [transito-horarios-rn](https://github.com/juniordev830/transito-horarios-rn)
- [transporte-multimodal-natal](https://github.com/juniordev830/transporte-multimodal-natal)
- [mapa-acessibilidade-urbana](https://github.com/juniordev830/mapa-acessibilidade-urbana)
- [estacionamento-ultima-milha](https://github.com/juniordev830/estacionamento-ultima-milha)
- [mapa-ocorrencias-transito](https://github.com/juniordev830/mapa-ocorrencias-transito)
- [entregas-rotas-por-turno](https://github.com/juniordev830/entregas-rotas-por-turno)
- [transito-google-routes-rn](https://github.com/juniordev830/transito-google-routes-rn)

</details>

<details>
<summary><strong>Território e deslocamentos</strong> · 4 projetos</summary>


- [catalogo-municipios](https://github.com/juniordev830/catalogo-municipios)
- [trilhas-locais](https://github.com/juniordev830/trilhas-locais)
- [divide-viagem](https://github.com/juniordev830/divide-viagem)
- [bike-care](https://github.com/juniordev830/bike-care)

</details>

</details>

<details>
<summary><strong>06 · Produtividade, Estudos e Comunidade</strong> — 12 projetos</summary>

<details>
<summary><strong>Aprendizagem e organização pessoal</strong> · 6 projetos</summary>


- [cifras-transpositor](https://github.com/juniordev830/cifras-transpositor)
- [revisao-espacada](https://github.com/juniordev830/revisao-espacada)
- [quiz-sala](https://github.com/juniordev830/quiz-sala)
- [caderno-offline](https://github.com/juniordev830/caderno-offline)
- [diario-leitura](https://github.com/juniordev830/diario-leitura)
- [documentos-validade](https://github.com/juniordev830/documentos-validade)

</details>

<details>
<summary><strong>Casa, acessibilidade e comunidade</strong> · 6 projetos</summary>


- [despensa-validades](https://github.com/juniordev830/despensa-validades)
- [consumo-energia](https://github.com/juniordev830/consumo-energia)
- [acessibilidade-checklist](https://github.com/juniordev830/acessibilidade-checklist)
- [achados-perdidos](https://github.com/juniordev830/achados-perdidos)
- [voluntariado-hub](https://github.com/juniordev830/voluntariado-hub)
- [empresta-comunidade](https://github.com/juniordev830/empresta-comunidade)

</details>

</details>

<details>
<summary><strong>07 · Identidade Profissional e Portfólio</strong> — 1 projeto</summary>

<details>
<summary><strong>Perfil GitHub</strong> · 1 projeto</summary>


- [juniordev830](https://github.com/juniordev830/juniordev830)

</details>

</details>

<!-- PROJECT-MAP:END -->

<!-- STUDY-SUPPORT:START -->
<p align="center">
  <a href="./assets/pix-estudos-qr.svg" title="Abrir QR Code Pix em tamanho maior">
    <picture>
      <source media="(max-width: 767px)" srcset="./assets/apoie-meus-estudos-mobile.svg" />
      <img src="./assets/apoie-meus-estudos.svg" alt="Apoie meus estudos. Se algum dos meus projetos te ajudou, considere contribuir voluntariamente para apoiar meus estudos e formação em tecnologia. Abra o QR Code Pix em tamanho maior." />
    </picture>
  </a>
</p>
<!-- STUDY-SUPPORT:END -->
