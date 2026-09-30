# Easy Tech — portal interno de TI

Aplicação web que centraliza a operação de TI da Ecolimp, empresa de serviços com milhares de
colaboradores: contas Microsoft 365, termos de equipamento, inventário, licenças, contratos e
as rotinas que antes eram feitas à mão, todos os dias.

> Projeto que desenvolvo como Administrador de TI / M365. O código-fonte é privado (integra
> sistemas internos da Ecolimp); aqui estão o que o sistema faz, a arquitetura e as decisões
> técnicas.

## O problema

- Termos de entrega e devolução de equipamento gerados à mão, num app desktop que dependia de
  LibreOffice instalado em cada máquina.
- Conta de e-mail criada campo a campo, consultando o sistema de RH em outra tela.
- Inventário em planilha, sem histórico de quem bloqueou um equipamento nem por quê.
- Relatórios e conferências refeitos manualmente toda semana.

## O que o Easy Tech faz hoje

| Módulo | O que resolve |
|---|---|
| **Contas Microsoft 365** | Cria a conta a partir do CPF (dados do RH, licença, gestor e grupos), valida se a pessoa está ativa e evita conta duplicada |
| **Migração de conta** | Transforma uma conta genérica em caixa compartilhada e passa caixa, arquivos e grupos para a conta pessoal — nova ou já existente |
| **Validação de licenças** | Encontra contas sem uso e, num clique, remove a licença, bloqueia o acesso e dispara a devolução dos equipamentos |
| **Termos** | Gera o PDF de entrega, troca ou devolução, envia para assinatura eletrônica e arquiva o documento assinado sozinho |
| **Inventário** | Notebooks, celulares, tablets, chips e impressoras, com bloqueio e desbloqueio registrados numa linha do tempo (quem, quando e por quê) |
| **Centros de custo** | Orçamento de cada contrato e leitura automática dos informes de início e de fim de contrato — inclusive os que chegam como imagem |
| **Scripts** | Catálogo de rotinas administrativas que a equipe roda pelo navegador |
| **Início** | Painel com os números do parque e a saúde de cada automação |

## Automações

**15 rotinas automáticas** — a maioria agendada (todo dia ou toda semana), algumas disparadas
pela própria aplicação — sem nenhum servidor próprio:

- **Chamados:** cria acessos a partir de chamados, encerra chamados parados e sincroniza os
  e-mails dos usuários do sistema de chamados.
- **Documentos:** reenvia termos travados na assinatura e cobra os atrasados.
- **Contratos:** lê os informes de implantação (PDF) e de encerramento (imagem, com OCR local),
  atualiza o orçamento e agenda a desmobilização — que bloqueia os equipamentos do contrato.
- **Pessoas:** relatório semanal de colaboradores e movimentações, salvo direto no SharePoint.
- **Operação:** resumo diário de tudo o que rodou, com alerta do que falhou.

## Arquitetura

```mermaid
flowchart LR
  U["Equipe de TI<br/>navegador"] -->|login corporativo| APP["Easy Tech Web<br/>Next.js na Vercel"]
  GH["GitHub Actions<br/>15 rotinas automáticas"] -->|chamadas autenticadas| APP
  GH -->|PowerShell| EXO["Exchange Online"]
  APP -->|"Microsoft Graph (app-only)"| M365["Microsoft 365<br/>Entra ID, Exchange,<br/>SharePoint, OneDrive"]
  APP -->|REST| RH["ERP / RH"]
  APP -->|REST| CH["Sistema de chamados"]
  APP -->|REST| ASS["Assinatura eletrônica"]
  APP -->|REST| MDM["Gestão de celulares (MDM)"]
```

## Decisões técnicas que fizeram diferença

- **Sem servidor para manter.** A aplicação roda na Vercel e as rotinas agendadas no GitHub
  Actions, chamando rotas protegidas da própria aplicação. Custo de infraestrutura próximo de zero.
- **Histórico, não campo sobrescrito.** O estado de um equipamento (bloqueado ou livre) é o
  último evento de uma linha do tempo. Nada se perde, e dá para responder "por que isso está
  bloqueado?" antes de desbloquear.
- **Nada irreversível no chute.** Ações em lote rodam primeiro em simulação; a conta de destino
  de uma migração é conferida pelo CPF ou pelo nome no RH; um informe lido por OCR só agenda
  algo se o contrato for confirmado no sistema de origem.
- **Privacidade por padrão.** Logs e relatórios de execução guardam contagens, nunca dados
  pessoais.
- **Sem dependência de escritório.** PDF gerado em JavaScript no servidor e OCR local, sem
  enviar documento para serviço externo.
- **Acesso mínimo.** Login corporativo restrito a um grupo de segurança; a integração com o
  Microsoft 365 usa uma identidade de aplicação sem permissão para conceder privilégios.

## Como foi desenvolvido

- Uma pessoa, trabalhando com **duas IAs com papéis separados**: uma para desenhar a solução e
  escrever o plano de implementação, outra para executá-lo tarefa por tarefa.
- **Teste antes do código:** mais de 450 testes automatizados rodam antes de cada entrega.
- **Deploy contínuo:** cada mudança aprovada vai para produção em minutos.
- **Registro obrigatório:** um gancho no repositório impede entregar código sem registrar o que
  mudou, onde e por quem.

## Números

- No ar desde **julho de 2026**
- **8 módulos** e **15 automações**
- **Mais de 1.000 equipamentos** rastreados
- **Mais de 450 testes** automatizados

## Stack

- **Next.js 16 / React 19 / TypeScript** (App Router) na **Vercel**
- **Microsoft Graph**, **Entra ID** (login e grupos), **Exchange Online** (PowerShell), **SharePoint**
- **GitHub Actions** para as rotinas agendadas
- **@react-pdf/renderer** (PDF), **tesseract.js** (OCR local), **exceljs** (planilhas)
- Integrações REST com o ERP, o sistema de chamados, a assinatura eletrônica e o MDM

---

*Código privado por integrar sistemas internos da Ecolimp. Aberto a conversar sobre
arquitetura, automação e o uso de IA no desenvolvimento — me chame!*
