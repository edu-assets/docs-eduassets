# Documentação do eduAssets

[English](README.md) · [Visão geral do Frontend](https://github.com/edu-assets/app-eduassets/blob/main/README_PT.md) · [Visão geral do Backend](https://github.com/edu-assets/api-eduassets/blob/main/README_PT.md)

Neste repositório mantenho a documentação do eduAssets, compartilhada pelo frontend, pelo backend e pelo site. Escrevo os guias públicos em português e inglês e os hospedo em https://docs.eduassets.tech. O catálogo e o leitor ficam no app-eduassets; os arquivos Markdown ficam aqui.

**Status do projeto:** versão oficial 2.0.0, publicada em 22/12/2026. O [histórico de alterações](public/docs/CHANGELOG.md) registra a versão e os fatos históricos datados.

## Estrutura do repositório

- `public/docs/`: guias bilíngues de uso, arquitetura, API, desenvolvimento, implantação, operação e hardware, além dos manuais PDF/imagens existentes. Estes são os documentos destinados ao modal de documentação do aplicativo.
- `operations/backend/`: procedimento de recuperação de senha e guias dos templates de implantação Nginx. Não fazem parte do catálogo do modal e apontam aos arquivos de configuração de exemplo no repositório backend. O runbook de recuperação não contém senhas nem URLs de conexão de produção; use-o somente com acesso autorizado ao banco de dados e janela aprovada.
- `README.md`: este guia em inglês.

Escolhi o caminho `public/docs/` para manter nomes estáveis para os clientes. O host público canônico é https://docs.eduassets.tech, que serve os arquivos em `/docs/`. O navegador carrega o Markdown do modal a partir de um commit imutável, fixado em `app-eduassets/src/core/docs/docsService.ts`; o app não usa `VITE_DOCS_BASE_URL`. Se a requisição fixada falhar ou retornar resposta sem sucesso, o app usa o fallback `public/docs/` incluído no frontend. A privacidade do repositório não controla o acesso aos guias públicos já hospedados.

## Edição e publicação

1. Edite os arquivos canônicos em `public/docs/` e mantenha sincronizadas as versões em português e inglês.
2. Preserve os nomes usados por `app-eduassets/src/core/docs/registry.ts`; atualize esse catálogo ao adicionar ou renomear um documento do modal.
3. Não inclua segredos, dados pessoais de estudantes, credenciais de produção ou valores de recuperação de uso único. Em repositórios públicos, todos os arquivos e todo o histórico Git ficam legíveis.
4. Após publicar um commit da documentação, atualize o pin imutável em `app-eduassets/src/core/docs/docsService.ts` e mantenha sincronizado o fallback Markdown incluído no app. A aplicação carrega esse pin por `raw.githubusercontent.com`; o site público dos guias continua em `https://docs.eduassets.tech`.

Este repositório não publica nem reinicia a API, não altera a VM Oracle e não executa migrations. Os procedimentos de release do backend estão nos guias de implantação.

## Guias principais

- [Documentação oficial](public/docs/DOCUMENTACAO.md) · [Official documentation](public/docs/DOCUMENTATION.md): como o sistema funciona por dentro e como foi desenvolvido
- [Manual do Usuário](public/docs/MANUAL_USUARIO.md) · [User Manual](public/docs/USER_MANUAL.md)
- [Arquitetura](public/docs/ARQUITETURA.md) · [Architecture](public/docs/ARCHITECTURE.md)
- [Referência da API](public/docs/REFERENCIA_API.md) · [API Reference](public/docs/API_REFERENCE.md)
- [Modelo de Dados](public/docs/MODELO_DE_DADOS.md) · [Data Model](public/docs/DATA_MODEL.md)
- [Histórico de alterações](public/docs/CHANGELOG.md) · [Changelog](public/docs/CHANGELOG_EN.md) · [Roadmap](public/docs/ROADMAP.md) · [Roadmap](public/docs/ROADMAP_EN.md)
- [Do JavaScript ao React](public/docs/EVOLUCAO.md) · [From JavaScript to React](public/docs/EVOLUTION.md)
- [Desenvolvimento](public/docs/DESENVOLVIMENTO.md) · [Development](public/docs/DEVELOPMENT.md)
- [Implantação](public/docs/GUIA_IMPLANTACAO.md) · [Deployment](public/docs/DEPLOYMENT.md)
- [Hospedagem](public/docs/Hospedagem.md) · [Hosting](public/docs/Hosting.md)
- [Operação e Recuperação](public/docs/OPERACAO_E_RECUPERACAO.md) · [Operations and Recovery](public/docs/OPERATIONS_AND_RECOVERY.md)
- Manutenção: [Recuperação de senha](operations/backend/ADMIN_PASSWORD_RESET_RUNBOOK.md) · [Templates Nginx (PT)](operations/backend/nginx/README_PT.md) · [Nginx templates (EN)](operations/backend/nginx/README.md)
