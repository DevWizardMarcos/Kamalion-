<p align="center">
  <img src="capa.jpg" alt="Kamalion: um sistema, três peles. A mesma plataforma, adaptada a quem cria, a quem edita e a quem vende." width="100%">
</p>

# Kamalion

Plataforma web que reúne criadores de conteúdo, editores de vídeo e lojistas no mesmo fluxo de trabalho, da ideia do vídeo ao pedido enviado.

Sou **Marcos Simões**, sócio-fundador e desenvolvedor. Conduzo o front-end e trabalho em parceria no back-end.

<a href="https://www.linkedin.com/in/marcos-simoes-ms/"><img src="https://cdn.simpleicons.org/linkedin/ffffff" alt="LinkedIn" height="22"></a> <a href="https://portifolinodev.vercel.app"><img src="imagens/1798677065565_image.png" alt="" height="22"> Portfólio</a> <a href="https://github.com/DevWizardMarcos"><img src="https://cdn.simpleicons.org/github/ffffff" alt="GitHub" height="22"></a>

> O código é privado, porque o Kamalion é um produto comercial. Esta página mostra o problema, as decisões e o meu papel. Em entrevista, posso explicar qualquer parte com mais detalhe.

## Por que um camaleão

O camaleão muda de cor e continua sendo o mesmo animal. O Kamalion segue essa ideia: cada pessoa entra em um painel feito para o trabalho dela, e todos usam os mesmos dados e as mesmas regras.

<p align="center">
  <img src="imagens/perfis.jpg" alt="Três perfis: quem cria vai da ideia ao vídeo publicado, quem edita vai do pedido à entrega aprovada e quem vende vai da vitrine ao pedido enviado." width="100%">
</p>

| Perfil | O que resolve na plataforma |
| --- | --- |
| **Criador** | Monta roteiros com apoio de IA, planeja o calendário e divulga produtos de lojas parceiras |
| **Editor** | Publica portfólio e preços, recebe pedidos, controla prazos e entrega os vídeos |
| **Lojista** | Monta a loja, encontra criadores e acompanha pedidos, envios e devoluções |

Um painel administrativo acompanha a operação inteira.

## O que eu fiz

- **Front-end:** mais de 30 telas responsivas, com navegação própria para cada perfil. A maior parte do código de interface é minha.
- **Design system:** cores, espaçamentos, componentes e estados compartilhados, para que três painéis diferentes pareçam um produto só.
- **Back-end, em parceria:** regras de negócio, APIs REST, modelagem em PostgreSQL e integrações com pagamento, IA e plataformas de venda.
- **Qualidade:** testes automatizados junto com as funcionalidades. O projeto, em equipe, passa de 6 mil testes.

## Três problemas que resolvi

### 1. Uma tela que piorava conforme a loja crescia

**Problema:** abrir a edição de uma loja com 163 produtos levava de 3 a 5 segundos, porque cada produto novo acrescentava consultas ao banco.

**Solução:** passei a carregar os dados em conjunto e criei um teste que falha se o número de consultas voltar a crescer com o catálogo.

**Resultado:** a abertura caiu para cerca de 1 segundo.

<p align="center">
  <img src="imagens/resultado.png" alt="Consultas ao banco para abrir a edição da loja: 509 antes, cerca de 10 depois." width="100%">
</p>

### 2. Uma identidade visual pesada demais para o celular

**Problema:** as ilustrações do camaleão são parte da marca, mas uma única tela chegava a baixar de 5 a 13 MB em imagens.

**Solução:** versões em WebP, em vários tamanhos, escolhidas conforme a tela. O tamanho de cada arte foi medido no navegador, perfil por perfil.

**Resultado:** o celular recebe versões leves, e as ilustrações continuam na interface.

### 3. Três públicos sem três sistemas

**Problema:** criador, editor e lojista precisam de telas diferentes, mas participam do mesmo pedido. Separar tudo duplicaria dados e regras.

**Solução:** uma base única, com permissões decididas no servidor e uma interface para cada perfil.

**Resultado:** o que uma pessoa atualiza aparece para as outras sem cópia nem sincronização.

## Como as peças se encaixam

```mermaid
flowchart LR
    C[Criador] --> I[Interface por perfil]
    E[Editor] --> I
    L[Lojista] --> I
    I --> R[Permissões e regras de negócio]
    R --> D[(PostgreSQL)]
    R --> F[Tarefas em segundo plano]
    F --> X[Pagamentos, IA e lojas externas]
```

| Área | Tecnologias |
| --- | --- |
| Interface | Hotwire (Turbo e Stimulus), JavaScript, HTML, CSS |
| Servidor | Ruby on Rails 8, APIs REST, tarefas em segundo plano |
| Dados | PostgreSQL |
| Infraestrutura | AWS (EC2 e S3), Nginx, GitHub Actions |
| Qualidade | Minitest, análise estática de segurança e auditoria de dependências |

## O que este projeto diz sobre mim

- **Penso no produto antes da tela.** Como sócio, participo da decisão sobre o que construir, além de construir.
- **Aprendo a ferramenta que o problema pede.** Minha base é React, TypeScript e Python. No Kamalion, trabalho com Rails e Hotwire.
- **Meço antes de otimizar** e deixo um teste para o problema não voltar.
- **Uso IA com critério:** dentro do produto e como apoio no desenvolvimento, com revisão e testes.

Para ver código meu aberto, com React 19, TypeScript e FastAPI, visite o [projeto de autenticação do hackathon](https://github.com/DevWizardMarcos/HACKTHON), feito em equipe.

## Vamos conversar

Se você procura alguém que transita entre interface, regra de negócio e produto, [fale comigo no LinkedIn](https://www.linkedin.com/in/marcos-simoes-ms/).

<sub>Kamalion, sua marca e suas ilustrações são de uso reservado.</sub>
