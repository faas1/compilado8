# 📋 INVENTÁRIO COMPLETO DO SISTEMA KANBAN ATUAL
*Documentação de referência para integração com Notion - Não perder NENHUMA funcionalidade*

---

## 📊 ESTRUTURA DE DADOS (src/types/kanban.ts)

### Tipos Base
```typescript
type LabelColor = 'green' | 'yellow' | 'orange' | 'red' | 'purple' | 'blue' | 'sky' | 'lime' | 'pink' | 'black'

interface Label {
  id: string
  name: string
  color: LabelColor
}

interface ChecklistItem {
  id: string
  text: string
  completed: boolean
}

interface Checklist {
  id: string
  title: string
  items: ChecklistItem[]
}

interface Attachment {
  id: string
  name: string
  url: string
  addedAt: Date
}

interface CustomField {
  id: string
  name: string
  value: string
  type: 'text' | 'number' | 'date' | 'checkbox' | 'select'
  options?: string[]
  color?: LabelColor
}

interface Member {
  id: string
  name: string
  avatar?: string
  initials: string
}

interface CardCover {
  type: 'color' | 'image'
  value: string
  size: 'normal' | 'full'
}

interface Activity {
  id: string
  type: 'comment' | 'action'
  user: Member
  content: string
  timestamp: Date
}

interface Location {
  id: string
  name: string
  address: string
}

interface Card {
  id: string
  title: string
  description?: string
  labels: Label[]
  dueDate?: Date
  completed: boolean
  checklists: Checklist[]
  members: Member[]
  cover?: CardCover
  attachments: Attachment[]
  customFields: CustomField[]
  activities: Activity[]
  location?: Location
  archived?: boolean
  position?: number
}

interface List {
  id: string
  title: string
  cards: Card[]
  archived?: boolean
  position?: number
}

interface Board {
  id: string
  title: string
  lists: List[]
  background?: {
    type: 'color' | 'image'
    value: string
  }
  description?: string
  starred?: boolean
}
```

---

## 🎨 COMPONENTES PRINCIPAIS

### 1. **App.tsx** - Estrutura Principal
- **Providers**: QueryClient, Tooltip, Filters, Router
- **Estado Global**: Array de boards com estado local
- **Rotas**:
  - `/` - Página de lista de quadros (Boards)
  - `/board/:boardId` - Visualização de quadro específico
  - `*` - Página 404

### 2. **Sidebar.tsx** - Navegação Lateral
- Menu com item "Quadros"
- Logo "Kanban Board"
- Rodapé "Área de trabalho do Trello"
- **Largura fixa**: 64px (256px)
- **Posição**: fixed left

### 3. **Index.tsx** - Página Principal do Quadro
**Features implementadas:**
- ✅ Título do quadro editável (clique para editar)
- ✅ Botão de favoritar/estrelar quadro
- ✅ Dropdown de visualizações (6 tipos)
- ✅ Botão de filtros com badge de alerta
- ✅ Botão de compartilhar
- ✅ Menu lateral (Sheet) com 20+ opções
- ✅ 6 visualizações diferentes:
  1. **Board (Quadro)**: Kanban tradicional
  2. **Table (Tabela)**: Visualização em tabela
  3. **Calendar (Calendário)**: Vista de calendário mensal
  4. **Dashboard (Painel)**: Analytics e estatísticas
  5. **Timeline (Cronograma)**: Gantt-style
  6. **Map (Mapa)**: Cards com localização

**Menu Items (20 opções)**:
1. Compartilhar
2. Sobre este quadro
3. Visibilidade: Área de trabalho
4. Imprimir, exportar e compartilhar
5. Marcar com estrela
6. (separator)
7. Configurações
8. Alterar Tela de Fundo
9. Campos Personalizados
10. Automação
11. Power-Ups
12. Etiquetas
13. Stickers
14. Criar template
15. (separator)
16. Atividade
17. Itens arquivados
18. (separator)
19. Seguir
20. Recolher todas as listas
21. Copiar quadro
22. E-mail para quadro
23. (separator)
24. Fechar quadro (destrutivo)

### 4. **Board.tsx** - Componente do Quadro Kanban
**Funcionalidades**:
- ✅ Exibição de listas com cards
- ✅ Adicionar nova lista
- ✅ Adicionar card em lista
- ✅ Arquivar lista
- ✅ Copiar lista (com todos os cards)
- ✅ Integração com filtros (FiltersContext)
- ✅ Modal de detalhes do card
- ✅ Filtrar listas e cards baseado em filtros ativos
- ✅ Opção de recolher listas sem cards correspondentes

**Handlers implementados**:
- `handleCardClick` - Abre modal de detalhes
- `handleUpdateCard` - Atualiza card
- `handleDeleteCard` - Deleta card
- `handleMoveCard` - Move card entre listas
- `handleCopyCard` - Copia card
- `handleArchiveCard` - Arquiva/desarquiva card
- `handleAddCard` - Adiciona novo card
- `handleArchiveList` - Arquiva lista
- `handleCopyList` - Copia lista com cards
- `handleAddList` - Adiciona nova lista

### 5. **KanbanList.tsx** - Componente de Lista
**Features**:
- ✅ Título da lista
- ✅ Menu dropdown (3 pontos)
- ✅ Scroll vertical de cards
- ✅ Adicionar card inline
- ✅ Menu com opções:
  - Adicionar cartão
  - Copiar lista
  - Arquivar esta lista

### 6. **KanbanCard.tsx** - Componente de Card
**Elementos visuais**:
- ✅ Cover (capa) - color ou image
- ✅ Labels (etiquetas coloridas)
- ✅ Título
- ✅ Badges:
  - Data de entrega (com cores: verde=completo, vermelho=atrasado, amarelo=próximo)
  - Descrição (ícone)
  - Checklist (progresso: X/Y)
  - Anexos (contador)
  - **Campos personalizados** (com ícones por tipo)
  - Localização (ícone)
  - Cover (ícone)
- ✅ Avatares de membros

### 7. **CardDetailModal.tsx** - Modal de Detalhes do Card
**Seções principais**:
1. **Header**:
   - Ícone de cartão
   - Título editável
   - Indicador de lista atual
   - Botão fechar

2. **Conteúdo (2 colunas)**:
   - **Coluna esquerda** (principal):
     - Labels
     - Membros
     - Data de entrega
     - Descrição (editável inline)
     - Localização
     - Anexos
     - Checklists
     - Campos personalizados
     - Atividades/Comentários
   
   - **Coluna direita** (sidebar):
     - Ações rápidas (botões de adicionar)
     - Cover (capa)
     - **Ações principais**:
       * Mover (com seletor de lista)
       * Copiar
       * Arquivar/Desarquivar
       * Compartilhar (copiar link)
       * Excluir (destrutivo)

### 8. **Card Detail Sections** (9 componentes)
- **CardLabelsSection.tsx**: Gerenciar etiquetas
- **CardMembersSection.tsx**: Gerenciar membros
- **CardDueDateSection.tsx**: Data de entrega + checkbox concluído
- **CardChecklistsSection.tsx**: Checklists com itens
- **CardCoverSection.tsx**: Capa colorida ou imagem
- **CardAttachmentsSection.tsx**: Upload e gerenciar anexos
- **CardCustomFieldsSection.tsx**: Campos personalizados
- **CardActivitySection.tsx**: Histórico de atividades
- **CardLocationSection.tsx**: Localização geográfica
- **CardSidebarActions.tsx**: Botões de ação rápida

---

## 🔍 SISTEMA DE FILTROS

### FiltersContext.tsx - Context com Estado
**Filtros disponíveis**:
1. **Keyword** (palavra-chave) - busca em título, descrição, labels, membros
2. **Membros**:
   - Sem membros
   - Cartões atribuídos a mim
3. **Status**:
   - Marcado como concluído
   - Não marcado como concluído
4. **Data de entrega**:
   - Sem datas
   - Em atraso
   - Entrega em 1 dia
   - Entrega em 1 semana
   - Entrega em 1 mês
5. **Etiquetas**:
   - Sem etiquetas
   - Por cor (10 cores disponíveis)
6. **Atividade**:
   - Ativo na última semana
   - Ativo nas últimas 2 semanas
   - Ativo nas últimas 4 semanas
   - Sem atividade nas últimas 4 semanas
7. **Opções especiais**:
   - Modo de correspondência: AND / OR
   - Recolher listas sem cartões correspondentes

**Função `matchesFilters`**: Lógica complexa de filtros com suporte AND/OR

### FilterSidebar.tsx - UI de Filtros
- Sheet lateral direita (400px)
- Debounce em keyword (300ms)
- Indicador visual de filtros ativos
- Botão "Limpar filtros"

---

## 🎯 VISUALIZAÇÕES IMPLEMENTADAS

### 1. Board View (Completo)
- Kanban tradicional drag-and-drop visual
- Listas horizontais scrolláveis
- Cards verticais dentro de listas

### 2. Table View (Completo em Index.tsx)
**Colunas**:
- Cartão (título)
- Lista
- Etiquetas (com badges coloridos + botão adicionar)
- Membros (avatares + botão adicionar)
- Data de Entrega (formatada + botão adicionar)
- Descrição (truncada + botão adicionar)
- Checklist (progresso X/Y + botão adicionar)
- Anexos (contador + botão adicionar)
- Campos Personalizados (badges + botão adicionar)
- Local (nome truncado + botão adicionar)

**Features**:
- Click na linha abre modal
- Click nos botões "+" abre modal na seção específica
- Suporte a filtros
- Scroll horizontal

### 3. Calendar View (Completo em Index.tsx)
- Visualização de calendário mensal
- Cards organizados por data de entrega
- Navegação mês anterior/próximo
- Grid de 7 colunas (semana)
- Cards clicáveis
- Suporte a filtros

### 4. Dashboard View (Completo em Index.tsx)
**Estatísticas exibidas**:
- Total de cartões
- Cartões concluídos (%)
- Cartões atrasados
- Labels mais usados (gráfico de barras)
- Cartões por lista (gráfico de barras)
- Membros mais ativos
- Atividade recente (timeline)

### 5. Timeline View (Completo em Index.tsx)
- Gantt chart style
- Cards com datas organizados em timeline
- Barras horizontais representando duração
- Scroll horizontal
- Suporte a filtros

### 6. Map View (Completo em Index.tsx)
- Cards com localização
- Lista de cards agrupados por local
- Indicador de quantidade por localização
- Suporte a filtros

---

## 🎨 CORES E TEMAS

### labelColors.ts - Sistema de Cores
**10 cores de labels**:
- green, yellow, orange, red, purple
- blue, sky, lime, pink, black

**2 variações**:
1. `labelColorClasses` - cores sólidas (backgrounds)
2. `labelColorClassesWithOpacity` - cores com opacidade

---

## 📦 DADOS MOCKADOS (mockData.ts)

### defaultLabels (5 labels)
- Design (green)
- Development (blue)
- Bug (red)
- Feature (purple)
- Documentation (yellow)

### defaultMembers (4 membros)
- Ana Silva (AS)
- Bruno Costa (BC)
- Carlos Santos (CS)
- Diana Oliveira (DO)

### initialBoard
- **Título**: "Projeto de Desenvolvimento"
- **3 listas**: "A Fazer", "Em Progresso", "Concluído"
- **4 cards** com dados variados demonstrando todas as features

---

## 🧩 COMPONENTES UI (shadcn/ui)
Total de **42 componentes UI** reutilizáveis:
- accordion, alert-dialog, alert, aspect-ratio, avatar
- badge, breadcrumb, button, calendar, card
- carousel, chart, checkbox, collapsible, command
- context-menu, dialog, drawer, dropdown-menu, form
- hover-card, input-otp, input, label, menubar
- navigation-menu, pagination, popover, progress, radio-group
- resizable, scroll-area, select, separator, sheet
- sidebar, skeleton, slider, sonner, switch
- table, tabs, textarea, toaster, toast
- toggle-group, toggle, tooltip, use-toast

---

## ⚙️ FUNCIONALIDADES COMPLETAS

### CRUD Operations
- ✅ Criar, ler, atualizar, deletar Boards
- ✅ Criar, ler, atualizar, deletar Lists
- ✅ Criar, ler, atualizar, deletar Cards
- ✅ Criar, ler, atualizar, deletar Labels
- ✅ Criar, ler, atualizar, deletar Checklists
- ✅ Criar, ler, atualizar, deletar ChecklistItems
- ✅ Criar, ler, atualizar, deletar Attachments
- ✅ Criar, ler, atualizar, deletar CustomFields
- ✅ Adicionar/remover Members
- ✅ Adicionar Activities/Comments
- ✅ Definir/remover Location
- ✅ Definir/remover Cover

### Features Especiais
- ✅ Arrastar e soltar (drag-and-drop) - visual (sem lib)
- ✅ Arquivar/desarquivar cards e listas
- ✅ Copiar cards e listas
- ✅ Mover cards entre listas
- ✅ Marcar cards como concluídos
- ✅ Sistema de estrelar/favoritar quadros
- ✅ Edição inline de títulos (quadros e cards)
- ✅ Upload de anexos
- ✅ Campos personalizados tipados (5 tipos)
- ✅ Cover com 2 tamanhos (normal/full)
- ✅ Sistema de atividades/comentários
- ✅ Progresso de checklists
- ✅ Data de entrega com estados (atrasado/próximo/ok)
- ✅ Filtros avançados com modo AND/OR
- ✅ 6 visualizações diferentes
- ✅ Busca por palavra-chave
- ✅ Toasts de feedback

---

## 🎯 PÁGINAS

### 1. Boards.tsx (/)
- Lista de quadros disponíveis
- Quadros recentes
- Quadros favoritos
- Criar novo quadro

### 2. Index.tsx (/board/:boardId)
- Visualização completa do quadro
- Header com ações
- 6 tipos de views
- Filtros

### 3. Home.tsx
- Página inicial (não usada no momento)

### 4. Templates.tsx
- Templates de quadros (não usado no momento)

### 5. NotFound.tsx
- Página 404

---

## 🔧 HOOKS PERSONALIZADOS
- `use-mobile.tsx` - Detecção de mobile
- `use-toast.ts` - Sistema de toasts

---

## 🎨 ESTILOS E CONFIGURAÇÃO

### Tailwind Classes
- Sistema de cores customizadas
- Temas claro/escuro
- Variáveis CSS personalizadas
- Animações

### Vite Config
- Host: 0.0.0.0
- Port: 5000
- allowedHosts: true
- HMR configurado
- Path alias: @ -> src/

---

## 📱 RESPONSIVIDADE
- Layout adaptável
- Sidebar fixa em desktop
- Scroll horizontal em boards
- Modais responsivos
- Table com scroll horizontal

---

## 🚀 ESTADO E GERENCIAMENTO
- Estado local com useState
- Context API para filtros
- React Query configurado (mas não usado ainda)
- React Router para navegação

---

## 🎯 TEST IDS
**Todos os elementos interativos têm data-testid para testes automatizados**:
- Botões
- Inputs
- Dropdowns
- Menu items
- Cards
- Lists
- Views
- Filters

---

## ✅ CHECKLIST DE INTEGRAÇÃO

Ao integrar com Notion, **GARANTIR**:
- [ ] Todas as 6 visualizações continuam funcionando
- [ ] Sistema de filtros permanece intacto
- [ ] Campos personalizados (5 tipos) são preservados
- [ ] Checklists com progresso
- [ ] Anexos
- [ ] Localização
- [ ] Covers (normal/full)
- [ ] Atividades/comentários
- [ ] Labels com 10 cores
- [ ] Membros com avatares
- [ ] Data de entrega com estados visuais
- [ ] Arquivar/desarquivar
- [ ] Copiar/mover cards
- [ ] Menu com 24 opções
- [ ] Todos os test-ids preservados
- [ ] Toast notifications
- [ ] Edição inline
- [ ] Modal de detalhes completo
- [ ] Sidebar de 256px
- [ ] Responsividade

---

## 🔗 ARQUIVOS ESSENCIAIS (Total: ~67 arquivos)

### Core (4 arquivos)
- src/App.tsx
- src/main.tsx
- src/index.css
- src/vite-env.d.ts

### Types (1 arquivo)
- src/types/kanban.ts

### Data (1 arquivo)
- src/data/mockData.ts

### Contexts (1 arquivo)
- src/contexts/FiltersContext.tsx

### Pages (5 arquivos)
- src/pages/Index.tsx (PRINCIPAL)
- src/pages/Boards.tsx
- src/pages/Home.tsx
- src/pages/Templates.tsx
- src/pages/NotFound.tsx

### Components Custom (13 arquivos)
- src/components/Board.tsx
- src/components/KanbanList.tsx
- src/components/KanbanCard.tsx
- src/components/CardDetailModal.tsx
- src/components/Sidebar.tsx
- src/components/FilterSidebar.tsx
- src/components/card/CardLabel.tsx
- src/components/card/CardCoverDisplay.tsx
- src/components/card/MemberAvatar.tsx
- src/components/card-detail/* (10 arquivos)

### Components UI (42 arquivos shadcn)
- src/components/ui/*

### Lib (2 arquivos)
- src/lib/utils.ts
- src/lib/labelColors.ts

### Hooks (2 arquivos)
- src/hooks/use-mobile.tsx
- src/hooks/use-toast.ts

---

**DATA DO INVENTÁRIO**: 02 de Outubro de 2025
**VERSÃO DO KANBAN**: 1.0.0 (GitHub import)
**PRÓXIMO PASSO**: Integrar com sistema Notion mantendo 100% das funcionalidades
