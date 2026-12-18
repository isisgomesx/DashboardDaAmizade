# Dashboard da Amizade — Entre Nós

Protótipo de um dashboard para ajudar grupos de amigos a combinar horários, planejar saídas e guardar fotos em um só lugar. O projeto foi desenvolvido como uma experiência navegável em HTML e CSS, com cenários e dados fictícios.

## Sobre o projeto

A interface simula o uso de uma plataforma chamada **Entre Nós**. É possível explorar as principais telas e estados do fluxo, como cadastro, calendário pessoal e do grupo, gerenciamento de membros e galerias.

> Este projeto é um protótipo visual. Os formulários e ações levam a telas predefinidas; não há backend, autenticação real, persistência de dados ou envio efetivo de arquivos.

## Funcionalidades demonstradas

- Login e cadastro com estados de validação, e-mail em uso, senha incorreta e sessão expirada.
- Calendário pessoal com exemplos de dias livres e ocupados.
- Criação e participação em grupos, saída de grupo e transferência de administração.
- Calendário do grupo para planejar saídas, visualizar conflitos e sugerir horários.
- Galeria pessoal e galerias dos grupos, com pastas de fotos e estados de envio simulados.
- Telas de membros, guia de estilos e roteiro de avaliação.

## Como abrir

Não é necessário instalar dependências ou configurar um servidor. Abra `index.html` diretamente em um navegador. Para explorar um fluxo específico, use os links da tela inicial ou abra `views/roteiro.html`, que reúne atalhos para os cenários disponíveis.

## Estrutura do projeto

```text
.
├── index.html              # Tela inicial e login
├── assets/                 # Ilustrações dos personagens
├── styles/
│   ├── site.css            # Estilos gerais
│   └── estados.css         # Estados e variações das telas
└── views/                  # Telas do protótipo e cenários
```

## Tecnologias

- HTML5
- CSS3
- Imagens PNG locais

## Dados de demonstração

A tela de login já apresenta dados fictícios preenchidos. Eles servem apenas para demonstrar a navegação do protótipo e não representam uma conta real.