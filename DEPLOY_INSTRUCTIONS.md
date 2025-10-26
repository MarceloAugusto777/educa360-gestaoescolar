# 🚀 Educa360 - Instruções de Deploy

## Deploy na Vercel (Recomendado)

### Método 1: Deploy via GitHub (Automático)

1. **Criar repositório no GitHub:**
   - Acesse [github.com](https://github.com)
   - Clique em "New repository"
   - Nome: `educa360-gestao-escolar`
   - Marque como "Public" ou "Private"
   - Clique "Create repository"

2. **Fazer upload dos arquivos:**
   - Clique em "uploading an existing file"
   - Arraste todos os arquivos do projeto
   - Commit message: "Initial commit - Educa360"
   - Clique "Commit changes"

3. **Conectar com Vercel:**
   - Acesse [vercel.com](https://vercel.com)
   - Clique "Sign up" e faça login com GitHub
   - Clique "New Project"
   - Selecione o repositório `educa360-gestao-escolar`
   - Clique "Deploy"

4. **Configurações automáticas:**
   - Framework: Vite (detectado automaticamente)
   - Build Command: `npm run build`
   - Output Directory: `dist`
   - Clique "Deploy"

### Método 2: Deploy via Vercel CLI (Rápido)

1. **Instalar Vercel CLI:**
   ```bash
   npm install -g vercel
   ```

2. **Fazer login:**
   ```bash
   vercel login
   ```

3. **Deploy:**
   ```bash
   vercel
   ```

4. **Seguir as instruções:**
   - Link to existing project? N
   - Project name: educa360-gestao-escolar
   - Directory: ./
   - Override settings? N

## 🌐 URLs do Projeto

Após o deploy, você terá:
- **URL principal:** `https://educa360-gestao-escolar.vercel.app`
- **Página de apresentação:** `https://educa360-gestao-escolar.vercel.app/`
- **Demonstração executiva:** `https://educa360-gestao-escolar.vercel.app/demo`
- **Relatórios:** `https://educa360-gestao-escolar.vercel.app/reports`
- **Sistema completo:** `https://educa360-gestao-escolar.vercel.app/dashboard`

## 📱 Páginas Disponíveis

1. **`/`** - Apresentação para Secretário (Página inicial)
2. **`/demo`** - Demonstração Executiva com ROI
3. **`/reports`** - Relatórios Executivos
4. **`/dashboard`** - Sistema completo
5. **`/students`** - Gestão de Alunos
6. **`/grades`** - Boletim Digital
7. **`/attendance`** - Controle de Frequência
8. **`/schedule`** - Agenda Escolar
9. **`/chat`** - Chat Escolar
10. **`/transport`** - Transporte Escolar
11. **`/menu`** - Cardápio da Merenda
12. **`/programs`** - Programas e Projetos
13. **`/news`** - Portal de Notícias
14. **`/management`** - Painel de Gestão

## 🔄 Atualizações Futuras

Para atualizar o site:
1. Faça as mudanças nos arquivos
2. Faça commit no GitHub
3. A Vercel atualiza automaticamente

## 🎯 Para Apresentação ao Secretário

**Recomendado:** Comece pela URL principal e navegue pelas páginas na ordem:
1. Página inicial (apresentação)
2. `/demo` (dados de ROI)
3. `/reports` (relatórios executivos)
4. `/dashboard` (sistema completo)
