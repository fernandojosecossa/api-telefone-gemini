# 🚀 API de Validação de Telefone Brasileiro + Gemini

Uma API completa para validação de números de telefone brasileiros com integração ao Google Gemini AI.

## ✨ Funcionalidades

### 📱 Validação de Telefone
- ✅ Validação completa de números brasileiros
- ✅ Formatação automática no padrão internacional
- ✅ Identificação de operadora
- ✅ Validação de DDDs brasileiros

### 🤖 Integração Gemini
- ✅ Chat em tempo real com Gemini 2.0 Flash
- ✅ Configuração automática da API Key
- ✅ Simulação de reconhecimento de voz
- ✅ Conversão texto para fala
- ✅ Histórico de conversas

### 🎨 Interface Gráfica
- ✅ Interface moderna e responsiva
- ✅ Chat interativo com Gemini
- ✅ Validação de telefone em tempo real
- ✅ Configuração visual do Gemini
- ✅ Funcionalidades de voz simuladas

## 🌐 URLs de Acesso

### 🔗 Produção (Vercel)
- **API Base**: `https://api-telefone-gemini.vercel.app`
- **Interface Gráfica**: `https://api-telefone-gemini.vercel.app/interface`
- **Documentação**: `https://api-telefone-gemini.vercel.app/docs`
- **Health Check**: `https://api-telefone-gemini.vercel.app/api/sistema/health`

## 📋 Endpoints da API

### 📱 Validação de Telefone
\`\`\`bash
GET /api/validacao/validar-telefone?numero=11987654321
\`\`\`

### 🤖 Gemini
\`\`\`bash
POST /api/gemini/configurar?api_key=SUA_CHAVE
POST /api/gemini/enviar-mensagem?message=Olá
POST /api/gemini/ouvir-e-responder
POST /api/gemini/texto-para-fala?text=Olá
GET /api/gemini/status
GET /api/gemini/testar-conexao
\`\`\`

### 🔧 Sistema
\`\`\`bash
GET /api/sistema/health
\`\`\`

## 🚀 Como Fazer Deploy

### 1. Deploy Automático no Vercel

1. **Fork este repositório** no GitHub
2. **Conecte ao Vercel**:
   - Acesse [vercel.com](https://vercel.com)
   - Clique em "New Project"
   - Importe seu repositório
   - Clique em "Deploy"

3. **Configure Domínio** (opcional):
   - No dashboard do Vercel, vá em "Settings" > "Domains"
   - Adicione seu domínio personalizado

### 2. Deploy Manual

\`\`\`bash
# Clone o repositório
git clone <seu-repositorio>
cd api-telefone-gemini

# Instale dependências
npm install

# Build para produção
npm run build

# Deploy no Vercel
npx vercel --prod
\`\`\`

## 🔑 Configuração da API Key

A API já vem configurada com uma chave padrão do Gemini:
\`\`\`
AIzaSyDIcPPCGR1CdZHN1tGCmMZ0kF32ocaj4F0
\`\`\`

Para usar sua própria chave:
1. Acesse a interface em `/interface`
2. Vá na aba "Configuração"
3. Cole sua chave da API do Google Gemini
4. Clique em "Configurar e Testar Gemini"

## 🧪 Como Testar

### 1. Interface Gráfica (Recomendado)
- Acesse `/interface`
- Use as abas para testar cada funcionalidade
- Chat interativo com Gemini
- Validação visual de telefones

### 2. API Direta
\`\`\`bash
# Testar validação de telefone
curl "https://api-telefone-gemini.vercel.app/api/validacao/validar-telefone?numero=11987654321"

# Testar Gemini
curl -X POST "https://api-telefone-gemini.vercel.app/api/gemini/enviar-mensagem?message=Olá"
\`\`\`

### 3. Documentação Interativa
- Acesse `/docs` para interface de testes
- Teste todos os endpoints diretamente no navegador

## 🛠️ Tecnologias Utilizadas

- **Framework**: Next.js 14 (App Router)
- **UI**: Tailwind CSS + shadcn/ui
- **API**: Route Handlers do Next.js
- **IA**: Google Gemini 2.0 Flash
- **Deploy**: Vercel
- **Linguagem**: TypeScript

## 📞 Suporte

Para dúvidas ou problemas:
- Abra uma issue no GitHub
- Teste a API em `/api/sistema/health`
- Verifique a configuração do Gemini em `/interface`

---

🎉 **API e Interface prontas para uso em produção!**
\`\`\`

Agora vou criar um script de deploy automatizado:
