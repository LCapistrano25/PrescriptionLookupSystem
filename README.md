# NaTampa

Interface web para consultar receitas culinárias, salvar favoritas e montar o cardápio da semana. Consome a [RecipeAPI](https://github.com/LCapistrano25/RecipeAPI), feita em Django.

## O que faz

- Login de usuário com token
- Lista de receitas
- Página de detalhes, com ingredientes e modo de preparo
- Receitas favoritas
- Receitas da semana
- Sugestão de receita aleatória

## Tecnologias

HTML · CSS · JavaScript, sem framework

## Estrutura

| Pasta | Conteúdo |
|---|---|
| `html/` | Páginas |
| `css/` | Estilos de cada página |
| `javascript/` | Lógica de cada página e chamadas à API |

## Como rodar

```bash
git clone https://github.com/LCapistrano25/PrescriptionLookupSystem.git
cd PrescriptionLookupSystem
python -m http.server 5500
```

Abra `http://127.0.0.1:5500/html/login.html`. Para entrar, é preciso ter um usuário cadastrado na RecipeAPI.
