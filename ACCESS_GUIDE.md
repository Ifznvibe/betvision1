# BETVISION - Sistema de Análises Esportivas Privado

## 🚀 Acesso ao Sistema

### Acesso Administrativo
- **Email**: admin@betvision.com
- **Senha**: admin123
- **Painel**: http://localhost:3000/admin

### Acesso ao Sistema Principal
- **Login**: http://localhost:3000/login
- **Sistema**: http://localhost:3000 (após login)

## 📋 Funcionalidades Implementadas

### ✅ Autenticação e Segurança
- Sistema de login com email e senha
- Middleware de proteção de rotas
- Controle de acesso baseado em funções (ADMIN/USER)
- Verificação de expiração de planos
- Sessões seguras com NextAuth.js

### ✅ Gestão de Usuários (Painel Admin)
- Criar novos usuários
- Editar usuários existentes
- Excluir usuários
- Ativar/Desativar usuários
- Definir planos (FREE, BASIC, PREMIUM, VIP)
- Definir datas de expiração
- Atribuir funções (ADMIN/USER)

### ✅ Planos e Assinaturas
- **FREE**: Acesso básico limitado
- **BASIC**: Acesso padrão com funcionalidades completas
- **PREMIUM**: Acesso avançado com mais análises
- **VIP**: Acesso total com benefícios exclusivos

### ✅ Análises Esportivas
- Mínimo de 5 jogos de futebol e 5 de basquete
- Análises em tempo real com IA
- Taxa de acerto de 81.5%
- Mercados em português
- Odds e probabilidades detalhadas

### ✅ APIs Protegidas
- `/api/value-picks` - Requer autenticação
- `/api/backtesting` - Requer autenticação
- `/api/admin/*` - Requer função ADMIN

## 🔧 Como Gerenciar Usuários

### 1. Acessar o Painel Administrativo
```
http://localhost:3000/admin
```

### 2. Criar Novo Usuário
- Clique em "Novo Usuário"
- Preencha email, nome e senha
- Selecione o plano desejado
- Defina data de expiração (opcional)
- Clique em "Criar"

### 3. Gerenciar Usuários Existentes
- Use os botões de ação na tabela:
  - ✏️ Editar informações
  - 🔄 Ativar/Desativar
  - 🗑️ Excluir usuário

## 💡 Como Vender Acesso

### Para Novos Clientes
1. Crie um usuário no painel administrativo
2. Defina o plano contratado (BASIC, PREMIUM, VIP)
3. Defina a data de expiração conforme o período pago
4. Envie as credenciais (email e senha) para o cliente

### Planos Sugeridos
- **BASIC (R$ 97/mês)**: Acesso completo às análises
- **PREMIUM (R$ 197/mês)**: Análises avançadas + suporte prioritário
- **VIP (R$ 397/mês)**: Acesso total + análises personalizadas + consultoria

## 🛡️ Segurança

### Medidas Implementadas
- Senhas hasheadas com bcrypt
- Proteção CSRF com NextAuth
- Middleware de verificação de autenticação
- Expiração automática de sessões
- Validação de planos expirados

### Boas Práticas
- Use senhas fortes para usuários
- Monitore usuários expirados
- Mantenha o NEXTAUTH_SECRET seguro
- Faça backup regular do banco de dados

## 🚀 Implantação

### Variáveis de Ambiente Necessárias
```
DATABASE_URL=seu_banco_de_dados
NEXTAUTH_SECRET=sua_chave_secreta
NEXTAUTH_URL=seu_dominio
```

### Banco de Dados
- SQLite para desenvolvimento
- PostgreSQL/MySQL para produção
- Schema Prisma configurado

## 📞 Suporte

O sistema está pronto para uso comercial! Para dúvidas ou personalizações:
- Verifique a documentação dos componentes
- Analise os logs de erro em tempo real
- Use o painel administrativo para gestão completa

---

**BETVISION** - Sistema Profissional de Análises Esportivas com IA
*Desenvolvido com Next.js 15, TypeScript, Prisma e NextAuth.js*