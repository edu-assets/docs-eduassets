# eduAssets Documentation

[Português](README_PT.md) · [Frontend overview](https://github.com/edu-assets/app-eduassets/blob/main/README.md) · [Backend overview](https://github.com/edu-assets/api-eduassets/blob/main/README.md)

In this repository I maintain the eduAssets documentation shared by the frontend, the backend and the site. I write the public guides in Portuguese and English and host them at https://docs.eduassets.tech. The catalog and reader live in app-eduassets; the Markdown lives here.

**Project status:** official version 2.0.0, released 2026-12-22. The bilingual [changelog](public/docs/CHANGELOG_EN.md) records the release and prior dated history.

## Repository layout

- `public/docs/`: bilingual project, architecture, API, development, deployment, operations, and hardware guides, plus the existing PDF/image manuals. These are the documents intended for the in-app documentation modal.
- `operations/backend/`: password recovery procedure and Nginx deployment-template guides. They are outside the app's modal catalog and refer to sample configuration files in the backend repository. The recovery guide contains no passwords or production connection strings; use it only with authorized database access and an approved recovery window.
- `README_PT.md`: this repository guide in Brazilian Portuguese.

I chose the `public/docs/` path to keep stable filenames for clients. The canonical public host is https://docs.eduassets.tech, serving files under `/docs/`. The browser app fetches modal Markdown from an immutable docs commit pinned in `app-eduassets/src/core/docs/docsService.ts`; it does not use `VITE_DOCS_BASE_URL`. If the pinned request fails or returns a non-success response, the app uses its bundled `public/docs/` fallback. Repository privacy does not control access to already-hosted public guides.

## Editing and release

1. Edit the canonical files in `public/docs/` and keep the Portuguese/English counterparts synchronized.
2. Preserve the filenames used by `app-eduassets/src/core/docs/registry.ts`; update that registry when adding or renaming a modal document.
3. Keep secrets, private student data, production credentials, and one-time recovery values out of this repository. Every file in a public repository is readable, including its Git history.
4. After publishing a documentation commit, update the immutable source pin in `app-eduassets/src/core/docs/docsService.ts` and keep the app's bundled Markdown fallback synchronized. The app fetches that pinned source from `raw.githubusercontent.com`; the public guide site remains at `https://docs.eduassets.tech`.

The documentation repository does not deploy or restart the API, alter the Oracle VM, or run database migrations. Backend release procedures are documented in the deployment guides.

## Main guides

- [Official documentation](public/docs/DOCUMENTATION.md) · [Documentação oficial](public/docs/DOCUMENTACAO.md): how the system works inside and how it was developed
- [User Manual (English)](public/docs/USER_MANUAL.md) · [Manual do Usuário](public/docs/MANUAL_USUARIO.md)
- [Architecture](public/docs/ARCHITECTURE.md) · [Arquitetura](public/docs/ARQUITETURA.md)
- [API Reference](public/docs/API_REFERENCE.md) · [Referência da API](public/docs/REFERENCIA_API.md)
- [Data Model](public/docs/DATA_MODEL.md) · [Modelo de Dados](public/docs/MODELO_DE_DADOS.md)
- [Changelog](public/docs/CHANGELOG_EN.md) · [Histórico de alterações](public/docs/CHANGELOG.md) · [Roadmap](public/docs/ROADMAP_EN.md) · [Roteiro](public/docs/ROADMAP.md)
- [From JavaScript to React](public/docs/EVOLUTION.md) · [Do JavaScript ao React](public/docs/EVOLUCAO.md)
- [Development](public/docs/DEVELOPMENT.md) · [Desenvolvimento](public/docs/DESENVOLVIMENTO.md)
- [Deployment](public/docs/DEPLOYMENT.md) · [Implantação](public/docs/GUIA_IMPLANTACAO.md)
- [Hosting](public/docs/Hosting.md) · [Hospedagem](public/docs/Hospedagem.md)
- [Operations and Recovery](public/docs/OPERATIONS_AND_RECOVERY.md) · [Operação e Recuperação](public/docs/OPERACAO_E_RECUPERACAO.md)
- Maintenance: [Password recovery](operations/backend/ADMIN_PASSWORD_RESET_RUNBOOK.md) · [Nginx templates (EN)](operations/backend/nginx/README.md) · [Nginx templates (PT)](operations/backend/nginx/README_PT.md)
