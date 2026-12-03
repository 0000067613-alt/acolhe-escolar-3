# AcolheEscolar (protótipo)

Protótipo de sistema para cadastro, acolhimento e acompanhamento psicossocial de estudantes no ambiente escolar.

> **Atenção:** é uma demonstração. Todos os dados são fictícios, o login é apenas simulado e as informações ficam salvas só no navegador de quem usa (localStorage). Não use dados reais.

## Funcionalidades
- Três perfis de acesso: Psicologia, Serviço Social e Gestão
- Painel com indicadores agregados
- Cadastro de estudantes em 3 etapas, com campos condicionais
- Prontuário com fluxo de atendimento em 9 etapas e histórico de intervenções
- Protocolo de situação urgente
- Sigilo entre áreas profissionais e histórico de alterações
- Interface responsiva, tema claro e escuro, animações (respeitam "reduzir movimento")

## Tecnologias
HTML5, CSS3 e JavaScript puro (sem dependências nem etapa de build).

## Estrutura
```
index.html
css/style.css
js/app.js
.nojekyll
```

## Rodar localmente
Abra o `index.html` no navegador.

## Publicar no GitHub Pages
1. Crie um repositório no GitHub e envie estes arquivos para a raiz.
2. Vá em **Settings > Pages**.
3. Em **Build and deployment**, escolha **Deploy from a branch**, branch `main` e pasta `/ (root)`.
4. Salve e aguarde cerca de 1 minuto. O site ficará em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.
