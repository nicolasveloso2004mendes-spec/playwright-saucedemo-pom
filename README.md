# 🎭 Playwright Automation Project (E2E & POM)

Este projeto consiste numa suíte de testes automatizados End-to-End (E2E) desenvolvida em **TypeScript** utilizando o **Playwright**, aplicando o padrão de arquitetura **Page Object Model (POM)**.

## 🚀 Tecnologias Utilizadas
- [Playwright](https://playwright.dev/)
- [TypeScript](https://www.typescriptlang.org/)
- Node.js

## 📁 Estrutura do Projeto
```text
├── pages/
│   ├── LoginPage.ts       # Tela de login
│   ├── InventoryPage.ts   # Lista de produtos
│   ├── CartPage.ts        # Carrinho
│   └── CheckoutPage.ts    # Finalização da compra
├── tests/
│   ├── login.spec.ts      # Login com sucesso e senha incorreta
│   ├── inventory.spec.ts  # Adicionar produto e conferir o carrinho
│   └── checkout.spec.ts   # Fluxo completo de compra
├── playwright.config.ts   # Configurações globais do Playwright
└── package.json           # Dependências do projeto