# 🛒 Checkout PIX Profissional

Um checkout moderno, seguro e otimizado para conversão com integração PIX via DuttyFy.

## ✨ Características

- ✅ Design responsivo e profissional
- ✅ Integração com API DuttyFy para PIX
- ✅ Validação de dados em tempo real
- ✅ Selos de confiança (Reclame Aqui + Gov.br)
- ✅ Cronômetro de expiração de PIX
- ✅ Cópia e cola do código PIX
- ✅ Suporte a múltiplos idiomas (preparado)
- ✅ Otimizado para mobile

## 🚀 Quick Start

### 1. Instalar dependências
```bash
cd pix-showcase
pnpm install
```

### 2. Configurar variáveis de ambiente
Crie um arquivo `.env` na raiz do projeto:
```env
DUTTYFY_API_KEY=sua_chave_aqui
DUTTYFY_API_URL=https://www.pagamentos-seguros.app/api-pix/sua_url_aqui
```

### 3. Iniciar o servidor
```bash
pnpm dev
```

O checkout estará disponível em `http://localhost:3000`

## 📁 Estrutura do Projeto

```
pix-showcase/
├── client/
│   ├── src/
│   │   ├── pages/
│   │   │   └── Home.tsx          # Página principal do checkout
│   │   ├── components/
│   │   │   └── ui/               # Componentes reutilizáveis
│   │   ├── assets/
│   │   │   ├── reclame-aqui.png
│   │   │   └── gov-br.png
│   │   └── lib/
│   │       └── trpc.ts           # Cliente tRPC
│   └── index.html
├── server/
│   ├── routers.ts                # Definição de rotas tRPC
│   └── _core/
│       └── index.ts              # Configuração do servidor
├── shared/
│   └── const.ts                  # Constantes compartilhadas
└── package.json
```

## 🔌 API Integration

### Endpoint: `pix.generate`

**Request:**
```json
{
  "amount": 28.66,
  "name": "Jorge Frederico Gregorio Bezerra",
  "cpf": "25747510860",
  "email": "jorge.bezerra@gmail.com",
  "phone": "11987654321"
}
```

**Response:**
```json
{
  "pixCode": "00020101021226790014br.gov.bcb.pix...",
  "transactionId": "e389c7bd-98e4-43cf-be36-9a4020d8492b",
  "status": "PENDING"
}
```

## 🎨 Customização

### Alterar valor do produto
Edite `client/src/pages/Home.tsx` linha 27:
```typescript
const [amount] = useState("28.66"); // Seu valor aqui
```

### Alterar descrição
Edite a linha 156:
```typescript
<h3 className="text-sm font-bold text-gray-800">
  Sua descrição do produto aqui
</h3>
```

### Alterar cores
Procure por `#4b5cc4` (azul primário) e `#22c55e` (verde) e substitua pelas suas cores.

## 📱 Responsividade

O checkout é totalmente responsivo e funciona perfeitamente em:
- Desktop (1920px+)
- Tablet (768px - 1024px)
- Mobile (320px - 767px)

## 🔒 Segurança

- Validação de e-mail no frontend
- Validação completa no backend
- Chaves de API protegidas no servidor
- HTTPS obrigatório em produção
- Sem armazenamento de dados sensíveis

## 📊 Performance

- Carregamento rápido (< 2s)
- Otimizado para Core Web Vitals
- Compressão de assets
- Cache de componentes

## 🌍 Deployment

### Vercel (Recomendado)
```bash
vercel
```

### Netlify
```bash
netlify deploy --prod
```

### Docker
```bash
docker build -t checkout-pix .
docker run -p 3000:3000 checkout-pix
```

## 📞 Suporte

Para dúvidas sobre a integração:
1. Consulte `CHECKOUT_GUIDE.md` para documentação detalhada
2. Verifique a documentação da API DuttyFy
3. Abra uma issue no repositório

## 📄 Licença

Desenvolvido com ❤️ para conversão máxima.

---

**Versão:** 1.0.0  
**Última atualização:** Janeiro 2026
