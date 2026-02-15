# Guia de Instalação - Alvorada NetWork RPG

## Pré-requisitos

- Python 3.6+ (para servidor local)
- Navegador moderno (Chrome, Firefox, Safari, Edge)
- Git (para clonar o repositório)

## Instalação Local

### 1. Clonar o Repositório

```bash
git clone https://github.com/arodrigues90651-hue/Alvorada-NetWork-.git
cd Alvorada-NetWork-
```

### 2. Iniciar Servidor Local

#### Opção A: Python HTTP Server
```bash
python -m http.server 8000
```

#### Opção B: Node.js HTTP Server
```bash
npx http-server
```

#### Opção C: Live Server (VS Code)
- Instale a extensão "Live Server" no VS Code
- Clique com botão direito no `index.html`
- Selecione "Open with Live Server"

### 3. Acessar o Site

Abra seu navegador e visite:
```
http://localhost:8000
```

## Estrutura do Projeto

```
Alvorada-NetWork-/
├── index.html              # Página principal do site
├── README.md              # Documentação principal
├── package.json           # Configuração do projeto
├── LICENSE                # Licença
├── CHANGELOG.md           # Histórico de mudanças
├── CONTRIBUTING.md        # Guia de contribuição
├── .gitignore             # Arquivos ignorados por git
└── docs/                  # Documentação adicional
    └── INSTALLATION.md    # Este arquivo
```

## Deployment em Produção

### Opção 1: GitHub Pages

1. Faça push do código para GitHub
2. Vá para Settings > Pages
3. Selecione "Deploy from a branch"
4. Escolha `main` branch
5. Seu site estará em `https://seu-usuario.github.io/Alvorada-NetWork-`

### Opção 2: Netlify

1. Conecte seu repositório GitHub no Netlify
2. Configure build settings (deixe vazio para HTML puro)
3. Deploy automático a cada push

### Opção 3: Servidor Dedicado

```bash
# SSH no servidor
ssh user@seu-servidor.com

# Clonar repositório
git clone https://github.com/arodrigues90651-hue/Alvorada-NetWork-.git

# Iniciar servidor
cd Alvorada-NetWork-
python -m http.server 80
```

## Solução de Problemas

### Porta 8000 já em uso
```bash
python -m http.server 8080  # Use outra porta
```

### CORS Errors
Isto não deve acontecer com arquivos locais, mas se ocorrer:
- Use um servidor local ao invés de abrir diretamente
- Ou desabilite CORS no seu navegador (não recomendado)

### Site não carregando
1. Verifique se todos os arquivos estão presentes
2. Limpe o cache do navegador (Ctrl+Shift+Delete)
3. Verifique o console do navegador (F12) para erros

## Suporte

Para problemas de instalação ou dúvidas técnicas:
- Fundadores: Joaobl4ck_NetWork & DeLaCruz_NetWork
- Repositório: https://github.com/arodrigues90651-hue/Alvorada-NetWork-

---

**Versão:** 1.0  
**Última atualização:** Fevereiro de 2026
