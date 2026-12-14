<p align="center">
<img src="./screenshots/HabitFlow-Capa.png" alt="Capa do HabitFlow" width="100%">
<p>

# HabitFlow — Organize sua rotina no seu ritmo

**Protótipo acadêmico desenvolvido com HTML5 e CSS3.**

## O que é o HabitFlow?

O **HabitFlow** é um protótipo de site para organização de hábitos e visualização de metas. Sua proposta é ajudar as pessoas a planejar atividades do dia a dia de forma simples, com uma interface clara e adaptável a diferentes rotinas.

## Vídeo de apresentação

https://github.com/user-attachments/assets/5905b6c8-92d3-4bc7-a0f8-9482615072d0

## Qual problema o projeto pretende resolver?

Nem todos os dias temos a mesma quantidade de tempo ou energia. Manter exatamente a mesma rotina pode dificultar a constância. Por isso, o HabitFlow apresenta o conceito de **Modo Adaptativo**: a pessoa pode visualizar uma rotina **Leve**, **Normal** ou **Intensa**, conforme seu ritmo do dia.

## Como funciona?

O site oferece cinco páginas interligadas:

1. **Início:** apresenta o projeto, os benefícios e as principais seções.
2. **Dashboard (Hábitos):** mostra cartões e indicadores fictícios de acompanhamento.
3. **Meu Dia:** permite selecionar visualmente os modos Leve, Normal e Intenso; a lista exibida muda com CSS.
4. **Calendário:** apresenta um mês ilustrativo com diferentes estados e um histórico fictício do dia 13.
5. **Metas:** exibe objetivos de exemplo e barras de progresso.

A navegação funciona por links HTML. As mudanças visuais são feitas com CSS. **Nesta versão, os registros não são salvos e os indicadores não são atualizados automaticamente**, pois o trabalho foi desenvolvido apenas com HTML e CSS.

## Capturas reais do site

As imagens abaixo foram capturadas diretamente da versão publicada no [GitHub Pages](https://jhontropinha.github.io/HabitFlow/) usando Chromium. O projeto contém cinco telas principais, além da adaptação para celular.

### Página inicial

<img src="screenshots/inicio.png" alt="Página inicial do HabitFlow no computador" width="800">

### Dashboard — hábitos

<img src="screenshots/dashboard.png" alt="Dashboard do HabitFlow com cartões de hábitos" width="800">

### Meu Dia — Modo Adaptativo

<img src="screenshots/meu-dia.png" alt="Página Meu Dia do HabitFlow com opções de rotina" width="800">

### Calendário

<img src="screenshots/calendario.png" alt="Calendário ilustrativo do HabitFlow" width="800">

### Metas

<img src="screenshots/metas.png" alt="Página de metas do HabitFlow com barras de progresso" width="800">

### Versão para celular

<img src="screenshots/inicio-celular.png" alt="Página inicial do HabitFlow no celular" width="260">
<img src="screenshots/meu-dia-celular.png" alt="Página Meu Dia do HabitFlow no celular" width="260">

## Tecnologias utilizadas

- **HTML5:** estrutura semântica, navegação, cabeçalhos, listas, cartões, botões de opção (`radio`), caixas de seleção e elementos nativos como `details` e `progress`.
- **CSS3:** identidade visual, layout, responsividade, estados visuais e troca das rotinas por seletores `:checked`.
- **Sem JavaScript, bibliotecas externas, frameworks, backend ou banco de dados** nesta entrega.

> **Importante:** o HabitFlow é um **protótipo navegável com dados fictícios**, não um gerenciador funcional. As caixas de seleção alteram apenas a aparência; indicadores, calendário e metas são exemplos estáticos. Não há salvamento, importação de backups nem cálculo automático de resultados.

## Como executar

1. Faça o download do repositório pelo botão **Code → Download ZIP** do GitHub ou use `git clone https://github.com/Jhontropinha/HabitFlow.git`.
2. Abra a pasta do projeto no VS Code.
3. Abra o arquivo **`index.html` na raiz** com o navegador ou a extensão **Live Server**. Ele redireciona para `html/index.html`.
4. Navegue pelas cinco páginas pelo menu. Não é necessário instalar pacotes ou dependências.

## Estrutura

```text
HabitFlow/
├── index.html
├── README.md
├── css/
│   ├── inicio.css
│   ├── dashboard.css
│   └── apresentacao.css
└── html/
    ├── index.html
    ├── dashboard.html
    ├── meu-dia.html
    ├── calendario.html
    └── metas.html
```

| Página | O que demonstra |
| --- | --- |
| Início | Apresentação do HabitFlow, recursos e perguntas frequentes |
| Dashboard | Quatro hábitos e estatísticas ilustrativas |
| Meu Dia | Modos Leve, Normal e Intenso com alternância visual em HTML/CSS |
| Calendário | Novembro de 2026, com 30 dias e histórico fictício acessível pelo dia 13 |
| Metas | Quatro exemplos de metas e barras de progresso nativas |

## Revisão técnica final — 16/11/2026

A inspeção do código da branch `main` verificou:
- Links relativos e âncoras das cinco páginas: **nenhum destino interno quebrado identificado**.
- IDs HTML: **nenhuma duplicação identificada**.
- Associação de `label for` e `aria-labelledby`: **nenhum destino ausente identificado**.
- Modos Leve, Normal e Intenso: **controles HTML e seletores CSS correspondentes presentes**.
- Calendário: **dias 1 a 30 de novembro**, com o dia 13 apontando para um histórico ilustrativo.
- Metas: quatro elementos `progress` com valores de exemplo.
- Responsividade: existem regras em `@media` para diferentes larguras, inclusive celulares de até 390 px.
- Os arquivos HTML **não possuem tags `script`**.

Estas são **verificações estruturais do código**. Conferir alinhamento, legibilidade e comportamento real no navegador e no celular continua sendo uma etapa manual obrigatória antes da entrega.

## Checklist de verificação visual

- [ ] Início: menu, tabela e cartões legíveis no computador.
- [ ] Dashboard: quatro cartões sem cortes e caixas de seleção com mudança visual.
- [ ] Meu Dia: os três modos alternam suas listas ao clicar.
- [ ] Calendário: 30 datas visíveis; clicar no **dia 13** leva ao histórico de exemplo.
- [ ] Metas: quatro cartões e barras de progresso legíveis.
- [ ] Celular: testar aproximadamente **390 px** de largura; sem rolagem horizontal inesperada.
- [ ] Conferir todos os links no endereço publicado, se a publicação for exigida.

## Publicar no GitHub Pages

O repositório é público, mas o GitHub Pages precisa estar habilitado nas configurações:

1. Abra **Settings → Pages** no repositório.
2. Em **Build and deployment**, escolha **Deploy from a branch**.
3. Selecione **main** e a pasta **/(root)**; clique em **Save**.
4. Verifique o endereço mostrado pelo GitHub quando a publicação estiver concluída.
5. Abra o endereço em janela anônima e teste os links das cinco páginas.

**Não declare um endereço público como válido sem testar a publicação.**

## Roteiro de apresentação — 17/11/2026

**Abertura:** “O HabitFlow nasceu da ideia de facilitar a organização de hábitos sem impor a mesma intensidade de rotina todos os dias.”

**Página inicial:** apresente o problema, os benefícios e a navegação entre as telas.

**Dashboard:** explique os cartões de hábitos e os indicadores, destacando que os valores são demonstrativos.

**Meu Dia:** selecione **Leve**, **Normal** e **Intenso** e mostre a mudança das listas usando apenas HTML e CSS. Explique que a intensidade do dia é o diferencial do conceito.

**Calendário e Metas:** mostre o histórico ilustrativo do dia 13 e os exemplos de progresso.

**Encerramento:** “Nesta etapa entregamos a interface responsiva em HTML e CSS. Em uma evolução futura, a aplicação poderia usar JavaScript e armazenamento para cadastrar hábitos e calcular o progresso real.”

**Entrega do projeto:** 16/11/2026 à noite. **Apresentação:** 17/11/2026.

## Quem desenvolveu?

O HabitFlow é um **projeto acadêmico desenvolvido em equipe**.

- **Repositório do projeto:** [@Jhontropinha](https://github.com/Jhontropinha), proprietário do repositório [Jhontropinha/HabitFlow](https://github.com/Jhontropinha/HabitFlow).
- **Contribuições registradas no GitHub:** [@LuizBraga321](https://github.com/LuizBraga321).
- **Integrantes da equipe:** _preencher com os nomes completos de todos os participantes antes da entrega_.

> Os perfis e commits do GitHub não são suficientes para identificar com segurança todos os integrantes do trabalho acadêmico.

## Repositório

https://github.com/Jhontropinha/HabitFlow
