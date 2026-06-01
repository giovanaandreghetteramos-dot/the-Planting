# 🗺️ The Planting - Roadmap de Desenvolvimento

## Cronograma Geral

```
FASE 1 (MVP): 3 meses ─────────────────────────────────
FASE 2 (BETA): 3 meses  ────────────────────────────────
FASE 3 (POLISH): 3 meses ───────────────────────────────
FASE 4+ (LIVE): Contínuo ────────────────────────────────

Estimativa de Lançamento: Junho 2027
```

---

## 📌 FASE 1: MVP (Mês 1-3)

### Objetivo
Implementar mecânicas core e provar viabilidade do conceito.

### Sprint 1 (Semana 1-2): Foundation

- [ ] **Engine Setup**
  - [ ] Configurar projeto Java/LibGDX
  - [ ] Sistema de assets (sprites, tilesets)
  - [ ] Configuração de câmera isométrica
  
- [ ] **Mapa Base**
  - [ ] Sistema de tiles (15x15)
  - [ ] Carregamento de mapa
  - [ ] Colisões básicas
  - [ ] Camadas visuais (solo, objetos, UI)

- [ ] **Jogador**
  - [ ] Modelo do personagem
  - [ ] Movimento (WASD)
  - [ ] Animações básicas (andar, inativo)
  - [ ] Interações com terreno

### Sprint 2 (Semana 3-4): Cultivo Básico

- [ ] **Sistema de Culturas**
  - [ ] Data structure: Crop.java
  - [ ] Plantio de sementes
  - [ ] Ciclo de vida (4 estágios)
  - [ ] Rega manual
  - [ ] Colheita

- [ ] **Inventário**
  - [ ] UI do inventário
  - [ ] Armazenamento de items (sementes, produtos)
  - [ ] Limite de peso/espaço
  - [ ] Drop/Pick items

- [ ] **Sistema de Tempo**
  - [ ] Ciclo dia/noite (30 segundos = 1 dia)
  - [ ] Clock HUD
  - [ ] Stamina do jogador
  - [ ] Recuperação ao dormir

### Sprint 3 (Semana 5-6): Floresta & Sustentabilidade

- [ ] **Plantio de Árvores**
  - [ ] Tree.java
  - [ ] Plantio de mudas
  - [ ] Crescimento em fases
  - [ ] Coleta de madeira

- [ ] **Biodiversidade Básica**
  - [ ] Cálculo de índice (simplificado)
  - [ ] UI mostrando biodiversidade
  - [ ] Sprites visuais (flores, fauna)

- [ ] **Índice de Sustentabilidade**
  - [ ] Sistema de scoring
  - [ ] Painel de status
  - [ ] Persistência de dados

### Sprint 4 (Semana 7-8): Polish & Features

- [ ] **UI/UX**
  - [ ] Menu principal
  - [ ] Pausa/Configurações
  - [ ] Tooltips explicativos
  - [ ] Ícones dos items

- [ ] **Salvamento**
  - [ ] Sistema de save/load
  - [ ] Auto-save diário
  - [ ] Múltiplos slots

- [ ] **Áudio**
  - [ ] Música de fundo
  - [ ] SFX: Plantio, colheita
  - [ ] SFX: UI

- [ ] **Testes & Bug Fixes**
  - [ ] Testes unitários básicos
  - [ ] QA de mecânicas
  - [ ] Performance profiling

### MVP Deliverables
- Jogo jogável com mecânicas core
- 5 culturas diferentes
- 2 tipos de árvores
- UI funcional
- Salvamento de jogo
- **Build**: Executável Windows/Mac/Linux

---

## 📌 FASE 2: Conteúdo & NPCs (Mês 4-6)

### Sprint 5 (Semana 9-10): NPCs Completos

- [ ] **Sistema de NPCs**
  - [ ] NPC.java base
  - [ ] Pathfinding (AI)
  - [ ] Rotina diária
  - [ ] Sprites/Animações

- [ ] **Diálogos**
  - [ ] Sistema de diálogo (caixas de texto)
  - [ ] Árvore de diálogos
  - [ ] Relacionamentos (friendship counter)
  - [ ] Missões desbloqueadas por diálogo

- [ ] **NPCs Iniciais**
  - [ ] Elena (Ambientalista)
  - [ ] Dr. Marcus (Pesquisador)
  - [ ] Sofia (Apicultor)

### Sprint 6 (Semana 11-12): Sistemas Avançados

- [ ] **Compostagem**
  - [ ] Estrutura de composteira
  - [ ] Receita de compostagem
  - [ ] Transformação automática (7 dias)

- [ ] **Energia Renovável**
  - [ ] Painel Solar
  - [ ] Moinho de Vento
  - [ ] Sistema de energia (armazenamento)
  - [ ] Consumo de energia em estruturas

- [ ] **Missões**
  - [ ] Sistema de missões
  - [ ] Rastreamento de progresso
  - [ ] Recompensas
  - [ ] 10 missões iniciais

### Sprint 7 (Semana 13-14): Expansão de Conteúdo

- [ ] **Mais Culturas**
  - [ ] Adicionar 10+ tipos de culturas
  - [ ] Sprites próprios para cada
  - [ ] Balanceamento de economia

- [ ] **Mais Árvores**
  - [ ] Adicionar 5+ tipos de árvores nativas
  - [ ] Ciclo de vida visual diferente
  - [ ] Coleta de sementes

- [ ] **Fauna**
  - [ ] Sprites de abelhas, pássaros, borboletas
  - [ ] Animação de movimento
  - [ ] Comportamento (voo, pouso)

- [ ] **NPCs Adicionais**
  - [ ] Thomas (Comerciante)
  - [ ] Avó Maria (Sábia)

### Sprint 8 (Semana 15-16): Beta Build

- [ ] **Integração Total**
  - [ ] Todos os sistemas funcionando juntos
  - [ ] Progressão de jogo completa

- [ ] **QA & Balanceamento**
  - [ ] Testes de progressão (100+ horas)
  - [ ] Balanceamento de economia
  - [ ] Dificuldade consistente

- [ ] **Documentação**
  - [ ] Manual do jogador
  - [ ] Guia de técnicas
  - [ ] Troubleshooting

### BETA Deliverables
- Jogo com conteúdo 60% completo
- 5 NPCs principais
- 20 culturas
- 8 árvores
- Todas as mecânicas principais
- **Build**: Beta público (Steam Early Access?)

---

## 📌 FASE 3: Polish & Otimização (Mês 7-9)

### Sprint 9 (Semana 17-18): Visuais

- [ ] **Asset Pass**
  - [ ] Animações fluidas
  - [ ] Efeitos visuais (poleira ao plantar, brilho ao colher)
  - [ ] Partículas (folhas caindo)
  - [ ] Mudança de paisagem (solo → floresta)

- [ ] **UI Polish**
  - [ ] Ícones profissionais
  - [ ] Animações de transição
  - [ ] Responsividade
  - [ ] Acessibilidade (contraste, fonte)

### Sprint 10 (Semana 19-20): Áudio & Narrativa

- [ ] **Música**
  - [ ] Composição de trilha original (5+ temas)
  - [ ] Música por estação
  - [ ] Música por bioma

- [ ] **Voice Acting** (Opcional)
  - [ ] Narrador para cutscenes
  - [ ] Diálogos dos NPCs

- [ ] **Narrativa**
  - [ ] Cutscenes iniciais
  - [ ] Cinemáticas de marcos
  - [ ] Diálogos mais ricos

### Sprint 11 (Semana 21-22): Performance & Otimização

- [ ] **Otimização**
  - [ ] Profiling de performance
  - [ ] Redução de draw calls
  - [ ] Cache de sprites
  - [ ] Otimização de scripts

- [ ] **Testes em Diferentes Hardwares**
  - [ ] PCs fracos (testes)
  - [ ] Macs
  - [ ] Linux

- [ ] **Bugfixes Críticos**
  - [ ] Correção de todos os bugs identificados
  - [ ] Testes de edge cases

### Sprint 12 (Semana 23-24): Preparação para Lançamento

- [ ] **Build Final**
  - [ ] Compilação multi-plataforma
  - [ ] Testes de instalação
  - [ ] Empacotamento

- [ ] **Documentação Final**
  - [ ] Manual do jogador (PDF)
  - [ ] Créditos
  - [ ] Changelog

- [ ] **Trailers & Marketing**
  - [ ] Trailer de lançamento (60s)
  - [ ] Imagens promocionais
  - [ ] Descrição na loja

### GOLD Deliverables
- Jogo 100% completo
- Otimizado e polido
- Pronto para lançamento
- **Build**: Release Version

---

## 📌 FASE 4+: Pós-Lançamento (Live Service)

### Primeiros 3 Meses
- [ ] Monitoramento de bugs críticos
- [ ] Patches de correção
- [ ] Balanceamento baseado em feedback
- [ ] Suporte ao jogador

### Meses 4-6: Primeiro Conteúdo
- [ ] **DLC 1: Novo Bioma**
  - [ ] Novo mapa (Amazônia, Cerrado, Caatinga, etc)
  - [ ] 5+ árvores nativas novas
  - [ ] 5+ culturas regionais
  - [ ] 3 NPCs novos
  - [ ] Preço: $4.99

### Meses 7-12: Expansões
- [ ] **DLC 2: Multiplayer Local**
  - [ ] Cooperativo até 4 jogadores
  - [ ] Modo competitivo (quem tem mais sustentabilidade)

- [ ] **DLC 3: Editor de Mods**
  - [ ] Ferramentas para criar mods
  - [ ] Repositório de mods

- [ ] **Quality of Life Updates**
  - [ ] Modo criativo
  - [ ] Sandbox customizável
  - [ ] Mais customização de jogador

---

## 📊 Estimativas de Esforço

```
FASE       DURAÇÃO    TEAM SIZE   FUNÇÃO CHAVE
────────────────────────────────────────────────
MVP        3 meses    2-3 pessoas Programador Principal
BETA       3 meses    3-4 pessoas Programador, Artist, Designer
POLISH     3 meses    4-5 pessoas Full team
LIVE       Contínuo   2-3 pessoas Suporte & Manutenção
```

---

## 💰 Orçamento Estimado (Rough)

```
CUSTO DE DESENVOLVIMENTO:
- Salários (9 meses, 3 pessoas médias): $90,000
- Software/Ferramentas (Aseprite, etc): $2,000
- Assets/Música: $3,000
- Marketing: $5,000
─────────────────────────────────────────
TOTAL: ~$100,000

MONETIZAÇÃO:
- Venda único: $14.99
- Breakeven: ~7,000 cópias
- DLCs: $4.99 cada
```

---

## 🎯 Marcos Críticos

| Data | Marco | Status |
|------|-------|--------|
| 01/09/2026 | Projeto criado | ✓ Completo |
| 15/09/2026 | MVP com cultivo básico | ⏳ Futuro |
| 30/10/2026 | MVP completo | ⏳ Futuro |
| 30/11/2026 | Beta com NPCs | ⏳ Futuro |
| 28/02/2027 | Gold build | ⏳ Futuro |
| 15/03/2027 | Lançamento Early Access | ⏳ Futuro |
| 15/06/2027 | v1.0 Oficial | ⏳ Futuro |

---

## 🔄 Revisões de Roadmap

- Revisão a cada sprint (2 semanas)
- Ajustes baseados em feedback
- Priorização dinâmica

**Última atualização: 01/06/2026**
**Próxima revisão: 15/06/2026**
