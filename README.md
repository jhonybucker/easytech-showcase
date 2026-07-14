# Easy Tech — Portal interno de TI

Aplicação web que centraliza dois processos que antes dependiam de um app desktop e de
edição manual de documentos: **emissão de termos de equipamento** e **criação de contas
Microsoft 365** a partir do sistema de RH da empresa.

> Projeto pessoal desenvolvido como parte das minhas atividades de Administração de TI / M365.
> O código-fonte é privado (integra sistemas internos da empresa), mas a arquitetura e as
> decisões técnicas estão descritas abaixo.

## Contexto

O processo antigo rodava em um app desktop (Python/Tkinter) que dependia de LibreOffice
instalado em cada máquina só para gerar PDFs, e a criação de contas de e-mail era feita
manualmente, campo a campo, consultando o sistema de RH.

## O que o Easy Tech faz hoje

**Módulo Termos**
- Gera PDF de entrega, troca ou devolução de equipamento **sem depender de LibreOffice/Office**
  — renderização feita em JavaScript puro no servidor.
- Salva automaticamente no SharePoint e sincroniza o inventário.
- Envia o documento para assinatura eletrônica e recebe o retorno via webhook.

**Módulo Criação de E-mail**
- A partir do CPF, busca o funcionário no ERP (via API REST) e propõe os dados da conta
  (nome, cargo, setor, gestor, licença).
- Cria a conta no Microsoft 365 via Microsoft Graph (aplicação, não usuário), já com
  licença e gestor vinculados.
- Trata automaticamente colisão de nomes de usuário e valida se o funcionário está ativo
  antes de criar a conta.

## Stack técnica

- **Next.js 16 / React 19** (App Router, TypeScript), hospedado na **Vercel** com deploy
  automático a cada push
- **API Routes serverless** para toda a integração de backend
- **Microsoft Graph API** (autenticação app-only via client credentials)
- **Microsoft Entra ID** (login via OAuth/NextAuth, acesso restrito a um grupo de segurança)
- **SharePoint** (armazenamento de documentos e inventário)
- **@react-pdf/renderer** para geração de PDF sem dependências de escritório
- Integração REST com o ERP da empresa e com uma plataforma de assinatura eletrônica

## Por que migrar de um app desktop para a web

- Zero instalação: usuários só abrem o navegador e entram com a conta corporativa
- Sem dependência de LibreOffice/Office instalado em cada máquina
- Deploy contínuo — correções e melhorias chegam para todo mundo automaticamente
- Auditoria e controle de acesso centralizados (login corporativo + grupo de segurança)

## Resultado

Hoje o sistema mantém rastreio de mais de 1.000 equipamentos (notebooks, celulares e
tablets) e substituiu por completo o fluxo manual de criação de contas, reduzindo o
processo de vários passos manuais para uma consulta por CPF.

---

*Repositório privado por conter integrações e dados específicos da infraestrutura da
empresa. Aberto a conversar sobre arquitetura, decisões técnicas e desafios do projeto —
me chame!*
