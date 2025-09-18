# 🚀 Ignite Feed - Fundamentos ReactJS

Um projeto de feed de rede social desenvolvido durante o curso de **Fundamentos do ReactJS** da Rocketseat. Este projeto demonstra conceitos essenciais do React como componentes, props, estado, eventos e imutabilidade.

## 📋 Sobre o Projeto

O **Ignite Feed** é uma aplicação de feed social que simula uma rede social simples, onde os usuários podem visualizar posts e interagir através de comentários. O projeto foi desenvolvido para praticar os conceitos fundamentais do React.

### ✨ Funcionalidades

- 📱 **Interface responsiva** com design moderno
- 👤 **Perfil do usuário** com avatar e informações
- 📝 **Sistema de posts** com autor, conteúdo e data de publicação
- 💬 **Sistema de comentários** interativo
- ⏰ **Formatação de datas** em português brasileiro
- 🎨 **CSS Modules** para estilização componentizada
- 🔄 **Gerenciamento de estado** com useState
- 🚫 **Validação de formulários** com feedback visual

## 🛠️ Tecnologias Utilizadas

- **React 18.3.1** - Biblioteca principal
- **Vite** - Build tool e servidor de desenvolvimento
- **date-fns** - Manipulação e formatação de datas
- **Phosphor React** - Ícones modernos
- **CSS Modules** - Estilização componentizada
- **ESLint** - Linting e padronização de código

## 🚀 Como Executar o Projeto

### Pré-requisitos

- Node.js (versão 16 ou superior)
- npm ou yarn

### Instalação

1. Clone o repositório:
```bash
git clone <url-do-repositorio>
cd 01-fundamentos-reactjs
```

2. Instale as dependências:
```bash
npm install
# ou
yarn install
```

3. Execute o projeto em modo de desenvolvimento:
```bash
npm run dev
# ou
yarn dev
```

4. Abra [http://localhost:5173](http://localhost:5173) no seu navegador

### Scripts Disponíveis

- `npm run dev` - Inicia o servidor de desenvolvimento
- `npm run build` - Cria build de produção
- `npm run preview` - Visualiza o build de produção
- `npm run lint` - Executa o linter ESLint

## 📁 Estrutura do Projeto

```
src/
├── components/          # Componentes reutilizáveis
│   ├── Avatar.jsx      # Componente de avatar do usuário
│   ├── Comment.jsx     # Componente de comentário
│   ├── Header.jsx      # Cabeçalho da aplicação
│   ├── Post.jsx        # Componente principal de post
│   └── Siderbar.jsx    # Barra lateral com perfil
├── assets/             # Recursos estáticos
├── App.jsx            # Componente principal
├── main.jsx           # Ponto de entrada da aplicação
└── global.css         # Estilos globais
```

## 🎯 Conceitos Demonstrados

### Componentes e Props
- Criação de componentes funcionais
- Passagem de dados através de props
- Composição de componentes

### Estado e Eventos
- Uso do hook `useState`
- Gerenciamento de estado local
- Manipulação de eventos (onClick, onSubmit, onChange)

### Imutabilidade
- Princípio de imutabilidade no React
- Atualização de arrays e objetos sem mutação
- Uso de spread operator

### Formulários
- Validação de campos obrigatórios
- Controle de estado de formulários
- Feedback visual para o usuário

### CSS Modules
- Estilização componentizada
- Isolamento de estilos
- Reutilização de classes

## 🎨 Interface

A interface foi desenvolvida com foco na experiência do usuário, incluindo:

- Design responsivo para diferentes tamanhos de tela
- Animações suaves e transições
- Feedback visual para interações
- Formatação de datas em português brasileiro
- Ícones modernos e intuitivos

## 📚 Aprendizados

Este projeto demonstra conceitos fundamentais do React:

1. **JSX** - Sintaxe que combina JavaScript com XML
2. **Componentes** - Blocos reutilizáveis de interface
3. **Props** - Passagem de dados entre componentes
4. **Estado** - Gerenciamento de dados mutáveis
5. **Eventos** - Interação do usuário com a interface
6. **Imutabilidade** - Princípio fundamental do React
7. **CSS Modules** - Organização de estilos

## 🤝 Contribuição

Este é um projeto educacional desenvolvido durante o curso da Rocketseat. Sinta-se à vontade para usar como referência ou base para seus próprios projetos!

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

Desenvolvido com ❤️ durante o curso **Ignite** da [Rocketseat](https://rocketseat.com.br/)
