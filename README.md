# ⚖️ Formatador de Peças Jurídicas

Aplicação web standalone para criação, formatação e exportação de peças jurídicas profissionais — sem necessidade de instalação, backend ou dependências externas.

---

## ✨ Funcionalidades

### Áreas do Direito suportadas
- **Trabalhista** — Reclamação trabalhista, TRCT, acordos, etc.
- **Civil** — Petições cíveis, tutela de urgência, contratos
- **Penal** — Habeas corpus, denúncia, defesa preliminar
- **Constitucional** — Mandado de segurança, ADI, etc.
- **Extrajudicial** — Notificações, cartas, contratos extrajudiciais

### Geração de documentos
- Preencha um formulário estruturado com os dados da causa
- Visualize a peça formatada em tempo real no painel direito
- Documento gerado segue padrões jurídicos brasileiros (endereçamento, qualificação das partes, corpo, pedidos, fechamento com assinatura)

### Biblioteca de modelos
- Acesso a modelos prontos por área do direito
- Pré-visualização do modelo antes de aplicar
- Carregamento automático do modelo no formulário com um clique

### Sugestão de base legal
- Banco de dispositivos legais por área (CLT, CC, CPC, CP, CPP, CF/88, etc.)
- Inserção direta no campo do corpo da peça na posição do cursor

### Exportação
- **Copiar** — copia o texto da peça para a área de transferência
- **Imprimir** — abre o diálogo de impressão com layout limpo (oculta sidebar e controles)
- **PDF** — exportação em PDF
- **DOCX** — exportação em Word

### Autenticação
- Sistema de login/cadastro integrado diretamente na aplicação

---

## 🚀 Como usar

1. Abra o arquivo `formatador-peticao-v5-modelos.html` em qualquer navegador moderno (Chrome, Firefox, Edge, Safari)
2. Faça login ou cadastre-se
3. Selecione a **área do direito** na aba superior (Trabalhista, Civil, Penal…)
4. Escolha o **tipo de peça** no formulário
5. Preencha os dados: partes, endereçamento, corpo, pedidos, advogado e OAB
6. Clique em **Formatar Peça** para gerar o documento
7. Exporte ou imprima conforme necessário

> **Dica:** Use o botão **Modelos** para carregar um modelo pré-pronto e adaptar ao seu caso.

---

## 🗂️ Estrutura do arquivo

O projeto é um único arquivo HTML autocontido (`formatador-peticao-v5-modelos.html`), sem dependências de servidor:

```
formatador-peticao-v5-modelos.html
├── Estilos (CSS inline)        — tema jurídico em tons dourados/pergaminho
├── HTML                        — layout de dois painéis (formulário + preview)
│   ├── Auth Overlay            — tela de login/cadastro
│   ├── Painel Esquerdo         — formulário dinâmico por área/tipo de peça
│   ├── Painel Direito          — documento formatado em tempo real
│   ├── Drawer de Modelos       — biblioteca de modelos por área
│   └── Toast / Notificações
└── JavaScript inline
    ├── Lógica de formulário    — campos dinâmicos por área e tipo
    ├── Geração do documento    — montagem HTML da peça jurídica
    ├── MODELOS_DB              — banco de modelos por área
    ├── BASE_LEGAL_DB           — banco de dispositivos legais por área
    ├── Exportação              — PDF, DOCX, cópia, impressão
    └── Autenticação            — login/cadastro local
```

---

## 🎨 Design

- Tipografia: **Cormorant Garamond** (títulos) + **Crimson Pro** (corpo) — fontes serifadas com apelo jurídico/acadêmico
- Paleta: tons de pergaminho, dourado e azul naval
- Layout responsivo de dois painéis (formulário à esquerda, preview à direita)
- Print-friendly: sidebar e controles são ocultados automaticamente ao imprimir

---

## 🛠️ Tecnologias

| Tecnologia | Uso |
|---|---|
| HTML5 + CSS3 | Interface e estilo |
| JavaScript (Vanilla) | Lógica de negócio e geração do documento |
| Google Fonts | Tipografia (Cormorant Garamond, Crimson Pro) |
| API de Impressão do Navegador | Exportação via print |

Sem frameworks, sem build step, sem servidor — basta abrir no navegador.

---

## 📋 Requisitos

- Navegador moderno com suporte a CSS Grid e ES6+ (Chrome 80+, Firefox 75+, Edge 80+, Safari 13+)
- Conexão com internet apenas para carregar as fontes do Google Fonts (opcional — o app funciona com fontes fallback caso offline)

---

## 📄 Licença

Uso interno / privado. Adapte conforme necessário.
