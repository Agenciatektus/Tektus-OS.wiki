Bem-vindo à Wiki do Tektus OS
O Tektus OS é um sistema de gestão desenvolvido para facilitar o controle de operações, clientes, tarefas e desempenho de equipes em empresas de serviços.
Índice
Visão Geral
Como Começar
Estrutura do Projeto
Padrão de Branches
Como Contribuir
Checklist de Pull Request
Deploy e Ambiente
Guia de Componentes
FAQ
Roadmap
Contato
Visão Geral
O Tektus OS foi criado para centralizar informações e processos, trazendo mais produtividade e organização para equipes. O sistema conta com dashboards, relatórios, controle de clientes, tarefas, e muito mais.
Como Começar
Clone o repositório:
Apply to .env
Run
Instale as dependências:
Apply to .env
Run
Crie o arquivo .env com as variáveis necessárias.
Rode o projeto localmente:
Apply to .env
Run
Estrutura do Projeto
app/ — Componentes e páginas principais do sistema
public/ — Imagens e arquivos estáticos
prisma/ — Modelos e migrações do banco de dados
styles/ — Estilos globais e configurações do Tailwind
.github/ — Templates de Pull Request e configurações do repositório
Padrão de Branches
main: Branch principal, sempre estável e pronta para produção.
Tektus-OS-Branch-V1.0: Branch de desenvolvimento.
Branches de feature: crie uma branch a partir da Tektus-OS-Branch-V1.0 para cada nova funcionalidade ou correção.
Como Contribuir
Crie uma branch a partir da branch de desenvolvimento:
Apply to .env
Run
Faça suas alterações e commit.
Envie sua branch para o repositório remoto:
Apply to .env
Run
Abra um Pull Request para a branch de desenvolvimento.
Checklist de Pull Request
[ ] O código segue o padrão do projeto
[ ] Testes foram realizados localmente
[ ] Não há erros de lint
[ ] Documentação foi atualizada (se necessário)
[ ] O template de Pull Request foi preenchido corretamente
Deploy e Ambiente
O deploy é realizado automaticamente pela Vercel a cada push na branch main.
Para variáveis de ambiente, configure-as no painel da Vercel ou no arquivo .env local.
Links Úteis
Guia de Componentes
FAQ
Roadmap
Contato
Dúvidas, sugestões ou problemas?
Abra uma issue ou entre em contato com a equipe Tektus.
Se quiser que eu gere o conteúdo das outras páginas (“Guia de Componentes”, “FAQ”, “Roadmap”) em formato Markdown, é só pedir!