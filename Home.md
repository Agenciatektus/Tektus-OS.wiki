# Bem-vindo à Wiki do Tektus OS

O **Tektus OS** é um sistema de gestão desenvolvido para facilitar o controle de operações, clientes, tarefas e desempenho de equipes em empresas de serviços.

---

## Índice

- [Visão Geral](#visão-geral)
- [Como Começar](#como-começar)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Padrão de Branches](#padrão-de-branches)
- [Como Contribuir](#como-contribuir)
- [Checklist de Pull Request](#checklist-de-pull-request)
- [Deploy e Ambiente](#deploy-e-ambiente)
- [Guia de Componentes](Guia-de-Componentes)
- [FAQ](FAQ)
- [Roadmap](Roadmap)
- [Contato](#contato)

---

## Visão Geral

O Tektus OS foi criado para centralizar informações e processos, trazendo mais produtividade e organização para equipes. O sistema conta com dashboards, relatórios, controle de clientes, tarefas, e muito mais.

---

## Como Começar

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/Agenciatektus/Tektus-OS.git
   ```
2. **Instale as dependências:**
   ```bash
   npm install
   ```
3. **Crie o arquivo `.env` com as variáveis necessárias.**
4. **Rode o projeto localmente:**
   ```bash
   npm run dev
   ```

---

## Estrutura do Projeto

- `app/` — Componentes e páginas principais do sistema
- `public/` — Imagens e arquivos estáticos
- `prisma/` — Modelos e migrações do banco de dados
- `styles/` — Estilos globais e configurações do Tailwind
- `.github/` — Templates de Pull Request e configurações do repositório

---

## Padrão de Branches

- `main`: Branch principal, sempre estável e pronta para produção.
- `Tektus-OS-Branch-V1.0`: Branch de desenvolvimento.
- Branches de feature: crie uma branch a partir da `Tektus-OS-Branch-V1.0` para cada nova funcionalidade ou correção.

---

## Como Contribuir

1. Crie uma branch a partir da branch de desenvolvimento:
   ```bash
   git checkout -b minha-feature
   ```
2. Faça suas alterações e commit.
3. Envie sua branch para o repositório remoto:
   ```bash
   git push origin minha-feature
   ```
4. Abra um Pull Request para a branch de desenvolvimento.

---

## Checklist de Pull Request

- [ ] O código segue o padrão do projeto
- [ ] Testes foram realizados localmente
- [ ] Não há erros de lint
- [ ] Documentação foi atualizada (se necessário)
- [ ] O template de Pull Request foi preenchido corretamente

---

## Deploy e Ambiente

O deploy é realizado automaticamente pela Vercel a cada push na branch `main`.  
Para variáveis de ambiente, configure-as no painel da Vercel ou no arquivo `.env` local.

---

## Links Úteis

- [Guia de Componentes](Guia-de-Componentes)
- [FAQ](FAQ)
- [Roadmap](Roadmap)

---

## Contato

Dúvidas, sugestões ou problemas?  
Abra uma issue ou entre em contato com a equipe Tektus.

---