# Open UWP — Universal Welfare Protocol

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-v0%20draft-orange.svg)](https://github.com/LucasArgate/open-uwp)
[![Protocol](https://img.shields.io/badge/protocol-Open%20Protocol-blue)](https://github.com/LucasArgate/open-usp)
[![Namespace](https://img.shields.io/badge/namespace-u.welfare-blue)](./manifest/)

**Language**: [🇧🇷 Português](#-sobre-o-projeto) | [🇺🇸 English](#-about-the-project)

> **Status:** rascunho v0 (visão). O UWP é uma **Expansão Planejada** da família [GovOS](https://github.com/LucasArgate/uhp/tree/main/docs/govos). O domínio em implantação hoje é o [Open UHP (Saúde)](https://github.com/LucasArgate/open-uhp).

---

## 📋 Sobre o Projeto

**Open UWP (Universal Welfare Protocol)** é um **protocolo aberto** para o **domínio da assistência social**: transforma a **vulnerabilidade** — hoje um dado estático (ex.: CEP) — em um **motor dinâmico** que percebe a "feira" (poder de compra real das famílias) e alimenta os protocolos irmãos. Opera no namespace `u.welfare`, é o **braço social** do [GovOS](https://github.com/LucasArgate/uhp/tree/main/docs/govos) — esfera do [Open USP](https://github.com/LucasArgate/open-usp) (`u.service`, execução + transporte de dados); entrega física via [Open UDP](https://github.com/LucasArgate/open-udp) (`u.delivery`).

A premissa, herdada da filosofia de **Zilda Arns**: *não tem como estudar (ou se curar) com fome*. A saúde e a educação começam no prato.

### Princípio central

> A máquina **audita o propósito do Estado** (input vs. resultado social), mas **não pune o vulnerável**: ao detectar desvio, dispara presença social — nunca corte automático de benefício.

## 🎯 Objetivos

- **Sensoriar vulnerabilidade** (renda, alimentação, poder de compra regional).
- **Alimentar a Matriz DSS** dos demais protocolos (saúde e educação).
- **Acionar presença social** (CRAS, ACS) como entidade acionável.
- **Detectar "Fricção Doméstica"** e escalar para humano com determinismo auditável.

## 📚 Documentação

- [Manifest (visão geral)](./manifest/README.md)
- [Abstract](./manifest/ABSTRACT.md) — manifesto fundador (PT)
- [Evidências e Alinhamento Institucional](./evidencias/README.md) — referências externas e alinhamento de Estado (EV-001 G20 Miami 2026)

Visão completa e relações: [GovOS](https://github.com/LucasArgate/uhp/tree/main/docs/govos) · [UWP (visão)](https://github.com/LucasArgate/uhp/blob/main/docs/govos/uwp.md).

## 📁 Estrutura

```text
open-uwp/
├── manifest/
│   ├── README.md          # Visão geral
│   └── ABSTRACT.md        # Manifesto fundador (PT)
├── LICENSE
├── REPO_DESCRIPTION.md
├── agents.md
└── README.md
```

## 🤝 Contribuindo

Respeite o namespace `u.welfare`, as Leis Imutáveis (herdadas do UHP) e a compatibilidade com [Open USP](https://github.com/LucasArgate/open-usp) e [Open UDP](https://github.com/LucasArgate/open-udp).

## 📄 Licença

MIT. Veja [LICENSE](./LICENSE).

## 👤 Autor

**Lucas Argate** — [GitHub](https://github.com/lucasargate)

---

## 🌐 About the Project

**Open UWP (Universal Welfare Protocol)** is an **open protocol** for the **social assistance domain**: it turns **vulnerability** — today a static field (e.g. ZIP code) — into a **dynamic engine** that senses real household purchasing power and feeds the sibling protocols. It operates under namespace `u.welfare`, is the **social arm** of the [GovOS](https://github.com/LucasArgate/uhp/tree/main/docs/govos) family — a sphere of [Open USP](https://github.com/LucasArgate/open-usp) (`u.service`, execution + data transport); physical delivery via [Open UDP](https://github.com/LucasArgate/open-udp) (`u.delivery`).

### Core principle

> The machine **audits the State's purpose** (input vs. social outcome) but **never punishes the vulnerable**: on detecting diversion, it triggers social presence — never an automatic benefit cut.

---

**Version:** 0.1.0 (draft) · **Last update:** June 2026
