# PokéVault — Pokémon TCG

> Aplicação web responsiva para explorar Pokémon e cartas, organizar uma coleção e montar baralhos em uma interface inspirada em consoles portáteis clássicos.

<div align="center">

**HTML5 · CSS3 · JavaScript · PokéAPI · Pokémon TCG API**

</div>

## Visão geral

O PokéVault é um projeto independente de frontend que reúne recursos de consulta e organização relacionados ao universo Pokémon. A aplicação utiliza APIs públicas para carregar informações de Pokémon e cartas, enquanto os dados pessoais de coleção, baralhos e perfil ficam armazenados localmente no navegador.

## Funcionalidades

- Dashboard com indicadores e atalhos.
- Pokédex conectada à PokéAPI, com paginação, busca e filtro por tipo.
- Catálogo de cartas Pokémon TCG com busca, filtros e paginação.
- Visualização detalhada de Pokémon e cartas.
- Coleção local com quantidades e favoritos.
- Pesquisa, exportação e importação de backup em JSON.
- Construtor de baralhos com inclusão e remoção de cartas.
- Arena com batalhas simplificadas contra IA.
- Perfil local do treinador.
- Marketplace demonstrativo para criação, pesquisa, ordenação e exclusão de anúncios.
- Tema claro/escuro e layout responsivo.

## Tecnologias e APIs

| Tecnologia | Utilização |
|---|---|
| HTML5 | Estrutura da aplicação |
| CSS3 | Estilização e responsividade |
| JavaScript (ES Modules) | Lógica e integração |
| PokéAPI | Dados da Pokédex |
| Pokémon TCG API | Catálogo de cartas |

APIs utilizadas:
- https://pokeapi.co/
- https://pokemontcg.io/

A disponibilidade e os limites de requisição dependem dos serviços externos.

## Como executar localmente

1. Clone ou baixe o repositório.
2. Abra a pasta do projeto no VS Code.
3. Inicie um servidor estático, como a extensão Live Server.
4. Acesse o endereço local fornecido pelo servidor.

> Não abra o arquivo diretamente com `file://`: os módulos ES podem ser bloqueados pelo navegador.

## Estrutura do projeto

```text
pokevault/
├── index.html
├── README.md
├── css/
│   ├── style.css
│   └── responsive.css
└── js/
    ├── api.js
    ├── main.js
    └── storage.js
```

## Arena Pokémon

O modo contra IA permite batalhas locais simplificadas com até três Pokémon selecionados do baralho, ataques, dano baseado nos dados das cartas, HP e condição de vitória.

A arena é uma adaptação simplificada para fins de entretenimento e estudo. Não implementa integralmente as regras oficiais do Pokémon TCG.

## Estado atual e limitações

Esta versão funciona como aplicação frontend individual, não como plataforma multiusuário.

- Perfil, coleção, baralhos e anúncios são armazenados no navegador atual.
- A interface Online está preparada visualmente, mas ainda não cria salas nem sincroniza partidas.
- Marketplace, chat, avaliações, pagamentos e administração não são serviços reais nesta versão.
- Login seguro e sincronização entre dispositivos exigem backend.

Uma possível evolução é integrar Supabase Auth, PostgreSQL, Storage e Realtime, com políticas de segurança RLS e validações no servidor.

Não coloque chaves privadas no JavaScript do navegador.

## Próximas melhorias

- Sincronização da coleção entre dispositivos.
- Autenticação e perfis persistentes.
- Multiplayer com salas e partidas em tempo real.
- Testes automatizados e melhorias de acessibilidade.

## Créditos e propriedade intelectual

PokéVault é um projeto independente e não é afiliado à Nintendo, Creatures ou The Pokémon Company. Pokémon e suas marcas pertencem aos respectivos titulares.

---

Desenvolvido por **João Pedro** · Projeto independente de estudo.
