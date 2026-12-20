# 🚚 GGA CicloFlux — Sistema de Gestão de Frota & ERP

> **Status:** Em desenvolvimento ativo | **Licença:** Código fechado (Comercial)

---

## 🔒 Aviso sobre Código-Fonte

Este repositório tem finalidade exclusivamente de **portfólio e documentação técnica (showcase)**. Por se tratar de um software comercial, o código-fonte permanece em repositório privado. Aqui apresento a arquitetura, os módulos implementados e as decisões técnicas, sempre sem dados reais de clientes.

---

## 🎯 O Problema e a Solução

**O Problema:**
A gestão operacional de frotas e contratos frequentemente depende de planilhas espalhadas e controles manuais, gerando atrasos em manutenções, perda de prazos e dificuldade na emissão e conferência de documentos.

**A Solução:**
Um ERP modular que centraliza operações, controle de veículos, financeiro e documentos em um único fluxo rastreável, reduzindo retrabalho manual e facilitando a tomada de decisão. O motorista registra combustível, rotas e coletas pelo celular, mesmo sem sinal, e tudo sincroniza com a empresa.

---

## ✨ Principais Módulos e Funcionalidades

- [x] **Gestão de Frota:** veículos, abastecimento, manutenção com estoque de materiais e alertas.
- [x] **Rotas e Coletas:** planejamento de rotas, coletas e telemetria com mapa.
- [x] **App do Motorista:** aplicativo estático e offline-first para combustível, rotas e coletas, com fotos e fila de envio.
- [x] **Compras, EPI e Escala:** controle de compras, equipamentos de proteção e escala de trabalho.
- [x] **Rentabilidade por Cliente:** custos e resultado por contrato/cliente.
- [x] **Relatórios:** relatórios gerenciais em PDF.
- [x] **Perfis de Acesso:** permissões granulares por usuário/setor, auditoria e backup criptografado.
- [ ] **Dashboard Analítico v2** *(Em andamento)*

---

## 🏗️ Arquitetura e Stack Tecnológica

Sistema projetado para rodar na empresa sem depender de internet para o essencial, com sincronização em nuvem quando há conexão.

### Tecnologias Principais
* **Backend:** Python com FastAPI
* **Frontend / Interface:** HTML, CSS e JavaScript
* **Banco de Dados:** SQLite local, com nuvem Supabase para sincronização
* **Distribuição:** instalador Windows (PyInstaller + Inno Setup)
* **App do Motorista:** PWA estático servido por HTTPS, offline-first

### Fluxo Simplificado

```text
[App do Motorista (celular, offline-first)]
          │  sincroniza quando há sinal
          ▼
[Sistema da Empresa (FastAPI + SQLite)]
   ├── Frota, Abastecimento e Manutenção
   ├── Rotas, Coletas e Telemetria
   ├── Compras, EPI, Escala e Rentabilidade
   └── Relatórios PDF e Auditoria
          │
          ▼
[Nuvem Supabase] + [Backup criptografado]
```

### Decisões Técnicas
- **FastAPI + SQLite local:** o sistema da empresa funciona na rede local, rápido e sem custo de servidor, com a nuvem como sincronização e não como dependência.
- **App do motorista estático e offline-first:** um único app serve várias empresas; a conexão vem por link/QR gerado pelo sistema, sem chave fixa no aplicativo, e os registros esperam em fila local até o servidor confirmar.
- **Segurança por padrão:** senhas com PBKDF2, bloqueio após tentativas de login, permissões por perfil e trilha de auditoria.

---

## 👨‍💻 Autor

**Daniel Alves Fernandes** — Dev Python & JS, criador do GGPD.
Meus jogos, livros e criações: https://play.ggpd.com.br
