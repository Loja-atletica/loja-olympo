# Loja Olympo - Loja Virtual Profissional

Plataforma de e-commerce premium desenvolvida para a Atlética Olympo, com design moderno, responsivo e totalmente funcional.

## 🎯 Características Principais

### Frontend
- ✅ Interface premium com cores preto e dourado
- ✅ Design responsivo (mobile-first)
- ✅ Catálogo de produtos com busca e filtros
- ✅ Carrinho de compras funcional
- ✅ Checkout completo com múltiplas opções
- ✅ Integração com Pix
- ✅ Compartilhamento via WhatsApp
- ✅ Performance otimizada
- ✅ SEO preparado

### Backend
- ✅ API RESTful com Node.js/Next.js
- ✅ Banco de dados MongoDB
- ✅ Autenticação segura (NextAuth)
- ✅ Integração com Google Sheets
- ✅ Cupons de desconto
- ✅ Controle de estoque
- ✅ Sistema de pedidos com status

### Admin
- ✅ Painel administrativo com login
- ✅ Cadastro/edição/exclusão de produtos
- ✅ Gerenciamento de estoque
- ✅ Histórico de pedidos
- ✅ Marcação de status de pedidos
- ✅ Dashboard com métricas

## 🚀 Início Rápido

### Pré-requisitos
- Node.js 18+
- MongoDB Atlas (free)
- Google Cloud Project (para Sheets API)
- WhatsApp Business

### Instalação

```bash
# Clonar repositório
git clone https://github.com/Loja-atletica/loja-olympo.git
cd loja-olympo

# Instalar dependências
npm install

# Configurar variáveis de ambiente
cp .env.example .env.local

# Editar .env.local com suas credenciais

# Executar em desenvolvimento
npm run dev

# Build para produção
npm run build
npm start
```

Acesse: http://localhost:3000

## 📁 Estrutura do Projeto

```
loja-olympo/
├── app/                      # App Router (Next.js 13+)
│   ├── api/                  # Rotas da API
│   ├── admin/                # Painel administrativo
│   ├── checkout/             # Fluxo de checkout
│   └── page.tsx              # Página inicial
├── components/               # Componentes reutilizáveis
│   ├── common/               # Header, Footer, etc
│   ├── products/             # Catálogo de produtos
│   ├── cart/                 # Carrinho de compras
│   └── admin/                # Componentes do admin
├── lib/                      # Utilitários e helpers
│   ├── db.ts                 # Conexão MongoDB
│   ├── sheets.ts             # Integração Google Sheets
│   ├── whatsapp.ts           # Integração WhatsApp
│   └── store.ts              # Zustand store
├── models/                   # Schemas MongoDB
│   ├── Product.ts
│   ├── Order.ts
│   ├── Admin.ts
│   └── Coupon.ts
├── types/                    # TypeScript types
├── public/                   # Assets estáticos
│   └── images/
├── styles/                   # CSS global
└── .env.example              # Variáveis de ambiente

```

## 🔧 Configuração das Integrações

### Google Sheets
1. Criar projeto no Google Cloud
2. Ativar Google Sheets API
3. Criar Service Account
4. Compartilhar planilha com o email da Service Account
5. Copiar credenciais para .env.local

### WhatsApp
- Configurar número de Business
- Obter API key
- Adicionar em .env.local

### Pix
- Gerar chave Pix (email, CPF, phone ou aleatória)
- Configurar em .env.local

## 💳 Produtos Iniciais

| Produto | Preço |
|---------|-------|
| Camisa | R$ 65,00 |
| Caneca | R$ 40,00 |
| Tirante sem abridor | R$ 22,00 |
| Tirante com abridor | R$ 25,00 |
| Caneca + Tirante sem abridor | R$ 55,00 |
| Caneca + Tirante com abridor | R$ 58,00 |

## 🎨 Design System

### Cores
- **Primária**: #000000 (Preto)
- **Secundária**: #D4AF37 (Dourado)
- **Luz**: #F5F5F5 (Branco)
- **Escura**: #1a1a1a (Preto profundo)

### Tipografia
- **Headlines**: Playfair Display
- **Body**: Inter

## 📱 Responsividade

- ✅ Mobile (320px - 480px)
- ✅ Tablet (481px - 768px)
- ✅ Desktop (769px+)

## 🔐 Segurança

- HTTPS obrigatório em produção
- CORS configurado
- Rate limiting em APIs
- Validação de entrada
- Proteção contra XSS
- Senhas com bcrypt
- JWT para autenticação

## 📊 Escalabilidade

Sistema preparado para:
- 500+ produtos
- Milhares de pedidos
- Crescimento futuro
- Arquitetura modular

## 🚢 Deploy

### Vercel (Recomendado)
```bash
npm install -g vercel
vercel
```

### Outras Plataformas
- Heroku
- Railway
- AWS
- Digital Ocean

## 📈 Performance

- Otimização de imagens
- Code splitting automático
- Lazy loading
- Caching inteligente
- CDN para assets

## 📞 Suporte

Para dúvidas ou sugestões:
- Email: support@olimpo.com.br
- WhatsApp: +55 (XX) XXXXX-XXXX

## 📄 Licença

Propriedade da Atlética Olympo

---

**Desenvolvido com ❤️ para a Atlética Olympo**
