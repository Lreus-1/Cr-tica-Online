# Hub de Painéis — LUVI BI (operação Nuernberg)

Portal mobile da LUVI BI que reúne, por setor, os painéis da operação Nuernberg. Funciona como aplicativo (PWA instalável na tela inicial) e abre dois tipos de painel:

- **Power BI "Publicar na Web"**: abre dentro do portal, num visualizador com carregamento, aviso de demora, erro, recarregar e tela cheia.
- **Páginas próprias** (`*.luvibi.com.br` e outras): abrem em nova aba. Algumas só funcionam na rede da empresa.

Produção: deploy automático na **Vercel** a partir do repositório GitHub `Lreus-1/Cr-tica-Online`.

## Stack

- **React 18 + Vite 5**, **React Router 6**
- **lucide-react**: ícones importados um a um (ver `src/lib/icons.js`)
- **CSS puro**: tudo em `src/index.css` (kit visual LUVI BI v1.2, dark)
- **vite-imagetools**: gera no build as miniaturas leves do acervo de artes
- **@vercel/analytics** e **Google AdSense** (bloco na tela Comercial)
- **Sem backend**

## Setores e painéis

O menu inicial (`/`) mostra um card por setor. A contagem de painéis e o cadeado são calculados a partir das configurações.

| Setor | Rota | Senha | Configuração | Painéis hoje |
|---|---|---|---|---|
| Entrega | `/entrega` | não | `src/config/deliveryDashboards.js` | Remuneração Entrega (externo) |
| Comercial | `/comercial` | não | `src/config/dashboards.js` | Crítica Online 3.0, Remuneração, Não compradores, Acompanhamento de Tarefas, Minha rota, Distribuição de Cerveja (todos externos) + Acervo de artes + Acompanhamento +LN |
| Segurança | `/seguranca` | sim | `src/config/securityDashboards.js` | Prontuário Condutor DPO (Power BI) |
| Financeiro | `/financeiro` | sim | `src/config/financeDashboards.js` | Acompanhamento Cobrança (externo) |
| Gente e Gestão | `/gente-e-gestao` | sim | `src/config/peopleDashboards.js` | Acompanhamento de Absenteísmo (Power BI) |
| Gestão Comercial | `/gestao-comercial` | sim | `src/config/gestaoComercialDashboards.js` | Quedas (externo), Análise dos contratos (Power BI) |
| Nível de Serviço | `/nivel-de-servico` | não | `src/config/nivelServicoDashboards.js` | Acompanhamento de Nível de Serviço (externo) |

Outras rotas: `/dashboard/:id` (visualizador do Power BI) e `/acervo` (galeria de artes). Qualquer rota desconhecida volta ao menu.

## Estrutura

```
src/
  App.jsx              rotas (setores com senha passam pelo PinGate)
  main.jsx             entrada, registro do service worker, recuperação após deploy
  index.css            todo o visual
  config/              O QUE você edita no dia a dia
    *Dashboards.js     lista de painéis de cada setor
    access.js          senhas dos setores
    operacao.js        nome da operação (selo) e limite de cards com luz
    gallery.js         títulos opcionais das artes do acervo
    ads.js             IDs do AdSense
    contact.js         Instagram/WhatsApp/e-mail
  pages/               Menu, uma página por setor, DashboardView, Gallery
  components/          DashboardCard, SectorScreen, PinGate, PowerBIFrame, ...
  lib/                 icons.js (mapa de ícones), access.js, useBack, externalLink
  assets/              logo, foto de fundo da operação, artes/ (acervo)
public/                sw.js, manifest, ícones do PWA, ads.txt, robots.txt
```

## Rodando localmente

Pré-requisito: Node.js 18+.

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # gera dist/
npm run preview    # serve o dist/ para conferir
```

O service worker só é registrado no build de produção, então o `npm run dev` nunca mostra versão velha em cache.

## Publicando

Dê dois cliques em **`atualizar.bat`**. Ele mostra os arquivos alterados, pede a mensagem do commit e faz `git add`, `commit` e `push`. A Vercel detecta o push e publica sozinha em poucos minutos.

O `vercel.json` reescreve as rotas do React Router para `index.html` (assim um link direto ou um F5 em `/financeiro` funciona) e impede que o `sw.js` fique em cache.

## Tarefas comuns

### Adicionar um painel num setor existente

Acrescente um objeto ao array do arquivo do setor em `src/config/`:

```javascript
{
  id: 'meu-painel',              // único em todo o portal; vira /dashboard/meu-painel
  nome: 'Meu Painel',
  descricao: 'Texto curto do card',
  icone: 'BarChart3',            // precisa estar em src/lib/icons.js
  url: 'https://app.powerbi.com/view?r=...',
  // externo: true,              // use para páginas fora do Power BI (abre em nova aba)
},
```

O card aparece no setor e a contagem do menu se atualiza sozinha.

**Ícones disponíveis hoje:** BarChart3, TrendingUp, TrendingDown, Users, UserX, UserMinus, BookUser, ShieldCheck, Target, Trophy, Activity, Wallet, HandCoins, Truck, Gauge, ListChecks, MapPin, Beer, FileText. Para outro ícone, importe-o de `lucide-react` em `src/lib/icons.js` e acrescente-o ao `iconMap`.

### Painel do Power BI em Financeiro ou Nível de Serviço

Esses dois setores ainda não entram na busca do visualizador (`src/pages/DashboardView.jsx`) porque hoje só têm painéis externos, e os arquivos deles nem têm a função `get...DashboardById`. Para colocar um painel do Power BI neles, crie essa função no arquivo de configuração (copie de `peopleDashboards.js`) e acrescente-a na cadeia de busca do `dashboard` e na escolha da rota de volta (`useBack`) dentro desse arquivo. Sem isso, o card abre o visualizador e ele volta ao menu.

### Criar um setor novo

1. `src/config/<setor>Dashboards.js` com o array e uma função `get<Setor>DashboardById`.
2. Página em `src/pages/` usando `SectorScreen` (veja `Finance.jsx`, são 5 linhas).
3. Rota em `src/App.jsx` (embrulhada em `PinGate` se tiver senha).
4. Entrada no array `setores` de `src/pages/Menu.jsx`.
5. Se tiver painel do Power BI, inclua-o no `DashboardView.jsx` (item acima).
6. Se tiver senha, acrescente-a em `src/config/access.js`.

### Trocar ou criar a senha de um setor

Edite `src/config/access.js`. Setor fora da lista abre sem senha. Depois de digitada, a senha vale até fechar o app ou a aba.

### Adicionar artes ao acervo

Solte a imagem (png, jpg, webp, gif) em `src/assets/artes/`. Ela aparece sozinha no próximo deploy, com miniatura leve gerada no build; o botão de baixar entrega o arquivo original. O título vem do nome do arquivo e pode ser trocado em `src/config/gallery.js`.

### Mudar a operação

`src/config/operacao.js` define o nome do selo do cabeçalho. A foto de fundo é `src/assets/operacao.webp` (há também a versão `.jpg`).

## PWA e atualização

- O `public/sw.js` busca sempre o HTML na rede (o cache só serve sem internet) e guarda em cache os arquivos de `/assets/`, que têm nome único a cada build. Isso evita a tela branca depois de um deploy.
- Se mesmo assim um arquivo antigo faltar, o `index.html` e o `main.jsx` limpam o cache e recarregam uma vez. Se o app não abrir em 7 s, aparece um botão "Recarregar".
- Ao mudar a estratégia de cache, troque a constante `VERSAO` no `sw.js`.
- Os ícones ficam em `public/icons/`. Para trocá-los, mantenha os mesmos nomes. Quem já instalou o app pode precisar fechá-lo e abrir de novo, ou reinstalar, para ver o ícone novo.

## Limitações conhecidas

- **As senhas não são segurança de verdade**: ficam no código do site e os links do Power BI continuam públicos para quem tiver o endereço. Controle de acesso real exigiria Power BI Embedded com login e um backend.
- **Painéis externos da rede interna** só abrem com o aparelho na rede da empresa.
- **Dentro do iframe do Power BI**, o portal não controla o layout nem consegue ler erros internos do relatório (link revogado, por exemplo). Ele só detecta demora (aviso aos 16 s) e falha de carregamento (erro aos 60 s).
- **Tela cheia no iPhone** é simulada (o Safari não permite tela cheia em iframes).
- **AdSense** não mostra anúncios em `localhost` nem com bloqueador de anúncios.
