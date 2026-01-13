# 💼 Portfólio Pessoal - Otavio Katibe

[![Live Demo](https://img.shields.io/badge/demo-live-brightgreen.svg)](https://otvkatibe.github.io/Portfolio_otv/)
[![GitHub](https://img.shields.io/badge/github-repo-blue.svg)](https://github.com/otvkatibe/Portfolio_otv)

Portfólio pessoal desenvolvido com HTML5, CSS3 e JavaScript puro. Design moderno, responsivo e com tema claro/escuro.

## ✨ Funcionalidades

- 🎨 **Design Moderno**: Interface limpa com gradientes e animações sutis
- 🌓 **Tema Claro/Escuro**: Alternância de tema com persistência no localStorage
- 📱 **100% Responsivo**: Adaptado para todos os dispositivos (mobile, tablet, desktop)
- ⚡ **Performance Otimizada**: Lazy loading de imagens e scroll progress bar
- 🎯 **SEO Otimizado**: Meta tags completas, Open Graph e Schema.org
- 🔄 **Animações Suaves**: Scroll reveal e transições elegantes
- 📊 **GitHub Integration**: Stats e badges de tecnologias
- 📝 **Formulário de Contato**: Validação em tempo real
- 🎭 **Sem Dependências**: JavaScript vanilla puro

## 🚀 Tecnologias Utilizadas

### Frontend

- **HTML5** - Estrutura semântica
- **CSS3** - Estilização moderna com variáveis CSS e Grid/Flexbox
- **JavaScript (ES6+)** - Funcionalidades interativas

### Recursos Externos

- **Font Awesome** - Ícones
- **Google Fonts** - Tipografia (Inter e JetBrains Mono)
- **GitHub Badges** - Badges de tecnologias

## 📂 Estrutura do Projeto

```text
Portfolio_otv/
├── index.html          # Estrutura HTML principal
├── styles.css          # Estilos globais e componentes
├── script.js           # Lógica e interatividade
├── images/             # Imagens e assets
└── README.md           # Documentação
```

## 🛠️ Como Executar Localmente

1. **Clone o repositório**

```bash
git clone https://github.com/otvkatibe/Portfolio_otv.git
cd Portfolio_otv
```

1. **Abra no navegador**

```bash
# Método 1: Diretamente
open index.html

# Método 2: Com servidor local (recomendado)
python3 -m http.server 8080
# Acesse: http://localhost:8080
```

## 🎨 Personalização

### Cores e Tema

Edite as variáveis CSS em `styles.css`:

```css
:root {
  --primary-color: #0a0a0a;
  --accent-color: #6366f1;
  --text-primary: #f8f9fa;
}
```

### Projetos

Adicione/edite projetos em `script.js`:

```javascript
const portfolioData = {
    projects: [
        {
            id: 1,
            title: "Seu Projeto",
            description: "Descrição...",
            link: "https://github.com/...",
            tags: ["Tag1", "Tag2"],
            category: "fullstack"
        }
    ]
};
```

### Informações Pessoais

Edite diretamente no `index.html`:

- Seção Hero (linha ~50)
- Seção About (linha ~120)
- Seção Experience (linha ~280)
- Seção Contact (linha ~390)

## 📊 Features Implementadas

### Performance

- ✅ Lazy loading de imagens
- ✅ Debounce em scroll events
- ✅ Intersection Observer para animações
- ✅ Preload de recursos críticos

### SEO

- ✅ Meta tags completas (Open Graph, Twitter Cards)
- ✅ Schema.org (JSON-LD)
- ✅ Sitemap semântico
- ✅ Alt text em todas as imagens

### Acessibilidade

- ✅ Navegação por teclado
- ✅ ARIA labels
- ✅ Contraste adequado (WCAG AA)
- ✅ Foco visível em elementos interativos

### UX

- ✅ Smooth scroll
- ✅ Menu mobile hamburger
- ✅ Scroll progress bar
- ✅ Back to top button
- ✅ Form validation

## 🔧 Melhorias Futuras

- [ ] Adicionar testes automatizados
- [ ] Implementar PWA (Service Worker)
- [ ] Adicionar animações GSAP
- [ ] Blog/Artigos integrado
- [ ] CMS para gerenciar projetos
- [ ] Analytics integrado

## 📝 Licença

Este projeto está sob a licença MIT. Sinta-se livre para usar como base para seu próprio portfólio!

## 👤 Autor

### Otavio Katibe

- GitHub: [@otvkatibe](<https://github.com/otvkatibe>)
- LinkedIn: [otavio-katibe](<https://linkedin.com/in/otavio-katibe>)
- Email: <otaviokatibe@gmail.com>

---

⭐ Se este projeto te ajudou, considere dar uma estrela!
