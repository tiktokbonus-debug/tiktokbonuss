# Guia de Checkout PIX - Documentação

## 📋 Visão Geral

Este é um checkout profissional e seguro para pagamentos via PIX, integrado com a API DuttyFy. O design foi baseado em padrões de conversão de checkout de alto desempenho.

## 🎨 Design e Layout

### Estrutura Visual
- **Cabeçalho Azul:** Barra de segurança com "PAGAMENTO 100% SEGURO"
- **Card do Produto:** Exibe o item sendo comprado com ícone, descrição e preço
- **Seção de Identificação:** Campos para Nome e E-mail (obrigatórios)
- **Seção de Pagamento:** Detalhes do PIX, informações de segurança e resumo de valores
- **Selos de Confiança:** Logos do Reclame Aqui e Gov.br com avaliações 5 estrelas

### Cores Principais
- **Azul Primário:** `#4b5cc4` (botões, cabeçalhos, destaques)
- **Verde de Sucesso:** `#22c55e` (PIX imediato, confirmações)
- **Cinza de Fundo:** `#f4f7fa` (background geral)

## 🔧 Configuração e Integração

### Variáveis de Ambiente
O arquivo `.env` deve conter:
```
DUTTYFY_API_KEY=b19ba6e924bd0d8f6cbf117cc1ca0601
DUTTYFY_API_URL=https://www.pagamentos-seguros.app/api-pix/[SUA_CHAVE_AQUI]
```

### Endpoint tRPC
**Rota:** `pix.generate`
**Tipo:** Mutation
**Entrada:**
```typescript
{
  amount: number;      // Valor em reais (ex: 28.66)
  name: string;        // Nome do cliente
  cpf: string;         // CPF (11 dígitos, apenas números)
  email: string;       // E-mail válido
  phone: string;       // Telefone (apenas números)
}
```

**Saída:**
```typescript
{
  pixCode: string;           // Código PIX para cópia e cola
  transactionId: string;     // ID único da transação
  status: string;            // Status (PENDING, PAID, etc)
}
```

## 📱 Fluxo do Usuário

### Etapa 1: Preenchimento
1. Usuário visualiza o produto (Taxa de Validação - R$ 28,66)
2. Preenche Nome e E-mail
3. Clica em "PAGAR AGORA"

### Etapa 2: Geração do PIX
1. Sistema chama a API DuttyFy
2. Recebe o código PIX e ID da transação
3. Exibe tela de pagamento com:
   - QR Code (representado visualmente)
   - Código PIX para cópia e cola
   - Cronômetro de 10 minutos
   - Status "Aguardando pagamento..."

### Etapa 3: Confirmação
1. Usuário escaneia QR Code ou copia o código
2. Realiza pagamento via banco
3. Sistema recebe confirmação da API
4. Acesso liberado automaticamente

## 🎯 Customizações Recomendadas

### Alterar Valor do Produto
Edite a linha 27 em `Home.tsx`:
```typescript
const [amount] = useState("28.66"); // Altere para o valor desejado
```

### Alterar Descrição do Produto
Edite a linha 156 em `Home.tsx`:
```typescript
<h3 className="text-sm font-bold text-gray-800">
  Sua descrição aqui
</h3>
```

### Alterar Logo do Produto
Substitua a URL da imagem na linha 165:
```typescript
src="https://seu-dominio.com/seu-logo.png"
```

### Customizar Cores
Edite as classes Tailwind CSS:
- Azul primário: `#4b5cc4` → sua cor
- Verde: `#22c55e` → sua cor
- Cinza: `#f4f7fa` → sua cor

## 🔐 Segurança

- ✅ Validação de e-mail no frontend
- ✅ Validação de dados no backend (tRPC)
- ✅ Chamadas à API via servidor (sem exposição de chaves)
- ✅ HTTPS obrigatório em produção
- ✅ Proteção contra CORS
- ✅ Sanitização de inputs

## 📊 Métricas e Rastreamento

Para integrar Google Analytics ou similar, adicione o script no `index.html`:
```html
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_ID"></script>
```

## 🚀 Deploy

### Vercel (Recomendado)
```bash
npm install -g vercel
vercel
```

### Docker
```bash
docker build -t checkout-pix .
docker run -p 3000:3000 checkout-pix
```

## 🐛 Troubleshooting

### Erro: "Erro ao gerar PIX"
- Verifique se a chave da API está correta
- Confirme se o valor é maior que R$ 1,00
- Valide o formato do CPF (11 dígitos)

### Erro: "Email inválido"
- Certifique-se de que o e-mail tem formato válido
- Exemplo: `usuario@dominio.com`

### Erro: "Telefone inválido"
- Telefone deve ter no mínimo 10 dígitos
- Formato: apenas números (ex: 11987654321)

## 📞 Suporte

Para dúvidas sobre a integração com DuttyFy:
- Site: https://www.pagamentos-seguros.app
- Documentação: [Consulte a API DuttyFy]

---

**Versão:** 1.0.0  
**Última atualização:** Janeiro 2026  
**Status:** Produção
